<a id="howto-frameworks-adk"></a>

# Google ADK

You have an agent built with the [Agent Development Kit](https://adk.dev/) and you
want it to run as an Airflow task: on a schedule, after an upstream task, or when an
asset updates, reading data through connections your deployment already manages. The
agent, its runner, sessions, callbacks and your own function tools stay plain ADK.
Airflow adds these, each of which you can use without the other:

- [`AirflowTools`](../_api/airflow/providers/common/ai/tools/adk/index.html.md#airflow.providers.common.ai.tools.adk.AirflowTools) gives the agent access to
  your warehouse, object storage and other systems through Airflow connections, limited
  by each toolset, with Airflow's secret masker applied to every result.
- [`agent_framework_tracing()`](../_api/airflow/providers/common/ai/tools/tracing/index.html.md#airflow.providers.common.ai.tools.tracing.agent_framework_tracing) puts the
  task's identity on ADK's OpenTelemetry spans and keeps prompts and tool results out of
  them.

This provider has no durable execution for an ADK agent: a task retry runs the agent
again from the prompt (see [Retries and sessions](#howto-frameworks-adk-retries)). If you are not tied to
ADK, [`AgentOperator`](../_api/airflow/providers/common/ai/operators/agent/index.html.md#airflow.providers.common.ai.operators.agent.AgentOperator) runs a Pydantic
AI agent with the same toolsets, and adds durable execution and a human review step. See
[Agents with tools: AgentOperator and @task.agent](../operators/agent.html.md#howto-operator-agent).

> **Note:**
> 
> `AirflowTools` and `agent_framework_tracing` are experimental: they may change in
> a minor release of this provider. The tool interface they build on,
> [`AirflowTool`](../_api/airflow/providers/common/ai/tools/index.html.md#airflow.providers.common.ai.tools.AirflowTool) and
> [`ToolProvider`](../_api/airflow/providers/common/ai/tools/index.html.md#airflow.providers.common.ai.tools.ToolProvider), is stable. See
> [Stable and experimental features](../stability.html.md#howto-stability).

## Installation

Install the provider with the `sql` extra, which the examples' SQL toolset needs, the
`anthropic` extra for the Claude model the examples use, and ADK. ADK requires
`websockets` below 16, and Airflow's constraints files pin 16 or newer, so on Airflow 3.3
install against a copy of the release's `constraints-no-providers` file with that one pin
changed, which keeps every other pin. The full constraints file does not work, because it
also pins this provider to a release older than 1.2.0:

```bash
AIRFLOW_VERSION=3.3.2
PYTHON_VERSION=3.11
curl -sSL "https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-no-providers-${PYTHON_VERSION}.txt" \
    | sed 's/^websockets==.*/websockets==15.0.1/' > constraints.txt
pip install "apache-airflow==${AIRFLOW_VERSION}" \
    "apache-airflow-providers-common-ai[anthropic,sql]>=1.2.0" "google-adk>=2.9.1" \
    --constraint constraints.txt
```

The constraints files of Airflow 3.0 and 3.2 conflict with ADK on more than `websockets`:
3.0 pins older `fastapi`, `starlette` and OpenTelemetry releases than ADK needs, and
3.2 an older `starlette`. Install without a constraints file there:

```bash
pip install "apache-airflow-providers-common-ai[anthropic,sql]>=1.2.0" "google-adk>=2.9.1"
```

ADK does not install alongside Airflow 3.1, which requires an older `fastapi` than the
0.133 ADK needs.

ADK also caps `opentelemetry-api` and `opentelemetry-sdk`. Releases before 2.14 cap
them below the version in the constraints file of Airflow 3.4, so installing one of those
releases there downgrades OpenTelemetry. Run `pip check` afterwards: it lists any
package left with a requirement the downgrade broke.

## Try the tools from a script

`AirflowTools` needs no Dag, scheduler or metadata database. A Python script that can
see an Airflow connection can give an agent a toolset's tools, so you can try an agent
on your machine before you put it in a task. Define the connection in an environment
variable. This one is SQLite, which needs `apache-airflow-providers-sqlite` installed:

```bash
export AIRFLOW_CONN_CRM='{"conn_type": "sqlite", "host": "/tmp/crm.db"}'
```

Then build the agent as you would without Airflow, with `AirflowTools` in `tools`.
This one names a Gemini model, which ADK calls with `GOOGLE_API_KEY` from the
environment (see [Google Gemini models](https://adk.dev/agents/models/google-gemini/)):

```python
import asyncio

from google.adk.agents import LlmAgent
from google.adk.runners import InMemoryRunner

from airflow.providers.common.ai.tools.adk import AirflowTools
from airflow.providers.common.ai.toolsets.sql import SQLToolset

agent = LlmAgent(
    name="analyst",
    model="gemini-flash-latest",
    instruction="Use list_tables, get_schema and query to answer.",
    tools=[AirflowTools(SQLToolset(db_conn_id="crm"))],
)
runner = InMemoryRunner(agent=agent, app_name="crm")
asyncio.run(runner.run_debug("Which customer has the highest ARR?"))
```

The script expects `/tmp/crm.db` to be a SQLite database the agent can explore, such as
one with a `customers` table. `run_debug` prints the agent's replies as they arrive.
With three customers in the table, a run printed:

```text
analyst > The customer with the highest ARR is **Globex**, with an ARR of 340,000.
```

On Airflow 3, a script reads connections from environment variables and from a
configured secrets backend. It does not see a connection that exists only in the
metadata database, such as one created with `airflow connections add`. A connection
the script cannot find is not something the model can fix by changing a query, so the
first tool call raises [`ToolCallError`](../_api/airflow/providers/common/ai/tools/index.html.md#airflow.providers.common.ai.tools.ToolCallError) out of
the run:

```text
airflow.providers.common.ai.tools.ToolCallError: list_tables failed: SQLToolsetConnectionError: Could not reach the database of connection 'crm_missing': The conn_id `crm_missing` isn't defined
```

Inside a task, every connection your deployment defines is available.

## Run the agent in a task

In a Dag, build the agent inside the `@task` function, so connections are read when
the task runs rather than when the Dag file is parsed. Here the model is Claude through
ADK's `AnthropicLlm`, and its API key comes from an Airflow connection too:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_adk_agent.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_adk_agent.py):

```python
@dag(tags=["example"])
def example_adk_agent():
    """Answer a question about a database with a Google ADK agent."""

    @task
    def run_adk_agent(question: str = DEFAULT_QUESTION) -> str:
        # ADK is an optional dependency, so it is imported when the task runs, not at parse time.
        from anthropic import AsyncAnthropic
        from google.adk.agents import LlmAgent
        from google.adk.models.anthropic_llm import AnthropicLlm
        from google.adk.runners import InMemoryRunner
        from google.genai import types

        from airflow.providers.common.ai.tools.adk import AirflowTools
        from airflow.providers.common.ai.tools.tracing import agent_framework_tracing
        from airflow.providers.common.ai.toolsets.sql import SQLToolset

        llm = BaseHook.get_connection(LLM_CONN_ID)
        agent = LlmAgent(
            name="analyst",
            model=AnthropicLlm(
                model=LLM_MODEL,
                client=AsyncAnthropic(api_key=llm.password, base_url=llm.host or None),
            ),
            instruction=(
                "You are a SQL analyst. Use list_tables and get_schema to explore "
                "the database, then run read-only queries to answer the question."
            ),
            tools=[AirflowTools(SQLToolset(db_conn_id=DB_CONN_ID))],
        )

        async def ask() -> str:
            runner = InMemoryRunner(agent=agent, app_name="airflow")
            session = await runner.session_service.create_session(app_name="airflow", user_id="airflow")
            message = types.Content(role="user", parts=[types.Part(text=question)])
            answer = ""
            async for event in runner.run_async(
                user_id="airflow", session_id=session.id, new_message=message
            ):
                if event.is_final_response() and event.content and event.content.parts:
                    answer = "".join(part.text or "" for part in event.content.parts)
            return answer

        # Spans carry the task's identity and no prompt text; see the tracing section of the guide.
        with agent_framework_tracing():
            return asyncio.run(ask())

    run_adk_agent()


```

The example reads two connections: `anthropic_default`, whose password is an Anthropic
API key, and `sql_default`, a database connection. Set the `LLM_CONN_ID` and
`DB_CONN_ID` environment variables to use others. The model connection's host, if set,
is the base URL of a gateway that speaks the Anthropic API.

`InMemoryRunner` keeps the session in the task's process, so the conversation is gone
when the task ends. The task returns the text of the agent's final response, which
becomes its XCom.

`AirflowTools` is an ADK `BaseToolset`, so your own tools go next to it:
`tools=[AirflowTools(SQLToolset(db_conn_id="crm")), my_function]`.

<a id="howto-frameworks-adk-data-access"></a>

## Give the agent access to your data

An agent in a data pipeline needs the warehouse, the buckets and the internal APIs your
other tasks already reach. Give it those through Airflow toolsets rather than tools you
write yourself. Each toolset logs in through an Airflow connection resolved in the
worker, so the credential is not part of the prompt or the tool schema. If a tool result
echoes it anyway, the secret masker replaces it with `***`, as it does for every secret
Airflow has registered. Each toolset also limits what the agent can do with its
connection.

This agent answers a revenue question from two tables of a warehouse and one prefix of a
bucket:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_adk_data_access.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_adk_data_access.py):

```python
@dag(tags=["example"])
def example_adk_data_access():
    """Answer a revenue question from the warehouse and the finance reports."""

    @task
    def explain_revenue(question: str = DEFAULT_QUESTION) -> str:
        # ADK is an optional dependency, so it is imported when the task runs, not at parse time.
        from anthropic import AsyncAnthropic
        from google.adk.agents import LlmAgent
        from google.adk.models.anthropic_llm import AnthropicLlm
        from google.adk.runners import InMemoryRunner
        from google.genai import types

        from airflow.providers.common.ai.tools.adk import AirflowTools
        from airflow.providers.common.ai.tools.tracing import agent_framework_tracing
        from airflow.providers.common.ai.toolsets import ObjectStorageToolset, SQLToolset

        warehouse = SQLToolset(
            # A role granted SELECT on these two tables only.
            db_conn_id="warehouse_agent_reader",
            allowed_tables=["orders", "customers"],
            max_rows=100,
        )
        reports = ObjectStorageToolset(
            # Every path the model asks for is relative to this prefix.
            "s3://acme-reports/finance/",
            conn_id="aws_reports_reader",
            max_read_bytes=1024 * 1024,
        )

        llm = BaseHook.get_connection(LLM_CONN_ID)
        agent = LlmAgent(
            name="revenue_analyst",
            model=AnthropicLlm(
                model=LLM_MODEL,
                client=AsyncAnthropic(api_key=llm.password, base_url=llm.host or None),
            ),
            instruction=(
                "Answer revenue questions. Query the warehouse for the numbers, and read "
                "the finance reports for context."
            ),
            tools=[AirflowTools(warehouse, reports)],
        )

        async def ask() -> str:
            runner = InMemoryRunner(agent=agent, app_name="airflow")
            session = await runner.session_service.create_session(app_name="airflow", user_id="airflow")
            message = types.Content(role="user", parts=[types.Part(text=question)])
            answer = ""
            async for event in runner.run_async(
                user_id="airflow", session_id=session.id, new_message=message
            ):
                if event.is_final_response() and event.content and event.content.parts:
                    answer = "".join(part.text or "" for part in event.content.parts)
            return answer

        with agent_framework_tracing():
            return asyncio.run(ask())

    explain_revenue()


```

To run it, install `apache-airflow-providers-amazon[s3fs]` for the `s3://` path, and
create three connections: `anthropic_default` for the model, `warehouse_agent_reader`
for a `DbApiHook` database such as Postgres, and `aws_reports_reader` for AWS.

What each toolset gives the agent, and what limits it:

| Toolset | Tools the model gets | What you limit it with |
|---|---|---|
| [`SQLToolset`](../_api/airflow/providers/common/ai/toolsets/sql/index.html.md#airflow.providers.common.ai.toolsets.sql.SQLToolset) | `list_tables`, `get_schema`, `query` and `check_query` against any<br/>database with a `DbApiHook` | `allowed_tables`, `allow_writes` (off by default), `max_rows`,<br/>`max_result_bytes` |
| [`ObjectStorageToolset`](../_api/airflow/providers/common/ai/toolsets/object_storage/index.html.md#airflow.providers.common.ai.toolsets.object_storage.ObjectStorageToolset) | `list_files`, `get_file_info` and `read_file` under one path in S3, GCS,<br/>Azure Blob Storage or any store `ObjectStoragePath` opens. It cannot write. | The root path, `max_files`, `max_read_bytes`, `max_output_bytes` |
| [`HookToolset`](../_api/airflow/providers/common/ai/toolsets/hook/index.html.md#airflow.providers.common.ai.toolsets.hook.HookToolset) | The methods you list from any Airflow hook, one tool per method | `allowed_methods` (required), `pinned_arguments`; see<br/>[Other systems through their hooks](#howto-frameworks-adk-hooks) |

A query that names a table outside `allowed_tables`, or a path outside the storage
root, never reaches the database or the store. The model gets the reason back, and can
try again. `max_rows` and `max_output_bytes` work differently: the query or read
still runs, and the result is cut to fit, with a note to the model that it was. A file
larger than `max_read_bytes` is refused. With the example's two toolsets over a
SQLite database that also holds a `salaries` table, and a local directory with a
`payroll` folder beside `finance`, these calls were refused with these messages:

`query` with `SELECT employee, salary FROM salaries`
: ```text
  {"error": "The query tool failed: Query references tables that are not in the allowed tables list: salaries. Use list_tables to see the allowed tables.\nUse the list_tables and get_schema tools to inspect the database, then fix the query and try again."}
  ```

`read_file` with `../payroll/salaries.csv`
: ```text
  {"error": "'../payroll/salaries.csv' leaves the storage root; '..' is not allowed."}
  ```

The SQL refusal counts against the tool's retry limit, one correction in a row by
default, so a model that sends a second refused query in a row fails the task (see
[What the model sees when a call fails](#howto-frameworks-adk-failures)). The object storage refusal does not count, so
bound repeated refused reads with `RunConfig(max_llm_calls=...)`.

Back each check with the connection's own permissions: a database role granted
`SELECT` on the two tables, and credentials that can read only the reports prefix. The
database and the store enforce those themselves, including for a query or path that a
toolset's check lets through.

`SQLToolset` refuses statements that change data unless you pass `allow_writes=True`,
and `ObjectStorageToolset` cannot write at all. To store what the agent produced,
return it from the task and write it in the next task, so that a failed write retries
without running the agent again.

<a id="howto-frameworks-adk-hooks"></a>

### Other systems through their hooks

For a system no toolset covers, `HookToolset` turns methods of its Airflow hook into
tools. It is only as narrow as the methods you list: a `HookToolset` can do whatever
those methods do, writes and deletes included, and nothing in it is read-only by default.
Pin the arguments that choose the resource with `pinned_arguments`, so the model never
sees them. These tools list and read one bucket through `S3Hook`:

```python
from airflow.providers.amazon.aws.hooks.s3 import S3Hook
from airflow.providers.common.ai.tools.adk import AirflowTools
from airflow.providers.common.ai.toolsets import HookToolset

reports = HookToolset(
    S3Hook(aws_conn_id="aws_reports_reader"),
    allowed_methods=["list_keys", "read_key"],
    tool_prefix="s3",
    pinned_arguments={"bucket_name": "acme-reports"},
)
tools = [AirflowTools(reports)]
```

The model is offered `s3_list_keys` and `s3_read_key`, and `bucket_name` is in
neither schema. Run against an S3 endpoint that also holds an `acme-payroll` bucket, a
`s3_read_key` call that set `bucket_name` to it was refused before it reached S3:

```text
{"error": "bucket_name is fixed for this tool: call it again without it."}
```

A call to a method that is not listed never reaches the toolset: ADK answers it with an
error that names the tools the agent does have.

An exception from the hook is different: it fails the run, and the task with it.
Reading a key that does not exist raised this out of `runner.run_async`:

```text
airflow.providers.common.ai.tools.ToolCallError: s3_read_key failed: ClientError: An error occurred (404) when calling the HeadObject operation: Not Found
```

[Restricting the agent](../toolsets/hook.html.md#hook-toolset-restricted) covers how to choose the methods and the arguments to pin.

To offer the model only some of a toolset's tools, wrap the toolset with `.filtered()`
before you pass it in. These tools are every `SQLToolset` tool except `query`:

```python
tools = [AirflowTools(SQLToolset(db_conn_id="warehouse").filtered(lambda ctx, tool: tool.name != "query"))]
```

`.prefixed()` and `.renamed()` carry over the same way, nested in any order. The filter
runs once, when `AirflowTools` is built, with a placeholder run context whose `deps`
is `None`, so a filter that reads an attribute of `ctx.deps` raises `AttributeError`
from the `AirflowTools(...)` call. An agent given these tools keeps the same set for
every run.

Any other wrapper fails with a `TypeError` that names it. `.approval_required()` is
one: see [Tool confirmation](#howto-frameworks-adk-confirmation). Each toolset's page covers the rest of
its options: [Toolsets](../toolsets/index.html.md#howto-toolsets).

## Tools

Where an agent's tools come from decides how they behave in a task:

| Tool | Result masked | A failure the model can correct | Any other failure |
|---|---|---|---|
| `AirflowTools` | Yes | Returned to the model as `{"error": ...}`; for a toolset's tools, up to a retry<br/>limit | Raises `ToolCallError` out of `runner.run_async` with a masked message, and<br/>the task fails |
| Your own function in `tools` | No | The function's return value, as you wrote it | The function's exception leaves `runner.run_async` as it is, and the task fails |
| ADK's `McpToolset` | No | The server's result, with `isError` set | A server tool that raises is also a result with `isError` set, and the run<br/>carries on |

### Toolsets for `AirflowTools`

`AirflowTools` accepts any toolset that implements
[`ToolProvider`](../_api/airflow/providers/common/ai/tools/index.html.md#airflow.providers.common.ai.tools.ToolProvider), such as
[`SQLToolset`](../_api/airflow/providers/common/ai/toolsets/sql/index.html.md#airflow.providers.common.ai.toolsets.sql.SQLToolset),
[`HookToolset`](../_api/airflow/providers/common/ai/toolsets/hook/index.html.md#airflow.providers.common.ai.toolsets.hook.HookToolset) and
[`ObjectStorageToolset`](../_api/airflow/providers/common/ai/toolsets/object_storage/index.html.md#airflow.providers.common.ai.toolsets.object_storage.ObjectStorageToolset), and
gives the agent one ADK tool per toolset tool. Each tool:

- Keeps the toolset tool's name, description and argument schema.
- Runs through the toolset itself, so connection resolution, SQL validation,
  `allowed_tables`, `allowed_methods` and result bounds behave as each toolset's
  page describes. See [Toolsets](../toolsets/index.html.md#howto-toolsets).
- Passes every result through Airflow's secret masker before it goes back to the
  model.
- Writes a `Tool call: <name>` group to the task log with the call's duration.

A result reaches the model under a `result` key. This is what the model received from
`query` for the customer with the highest ARR:

```text
{"result": "{\"columns\":[\"name\",\"arr\"],\"rows\":[[\"Globex\",340000]],\"row_count\":1}"}
```

A toolset's connection ID is used as written: it is not rendered as a Jinja template,
so pass the value itself.

ADK routes a call by tool name, so two toolsets that define the same name raise
`ValueError` when you build `AirflowTools`:

```text
ValueError: More than one tool is named check_query, get_schema, list_tables, query. Give the toolsets different tool_prefix values, where they take one, or wrap them with .prefixed(), so the model can call each of them.
```

To give the agent a sandbox to run code in, see [With another agent framework](../sandbox/index.html.md#sandbox-other-frameworks).

<a id="howto-frameworks-adk-failures"></a>

### What the model sees when a call fails

A failure the model can correct, such as a query that names a column the table does not
have, reaches it as `{"error": ...}` with the database's message, and the model can
try again. This is what the model received for a query
against a `customers` table that has an `arr` column but no `revenue` column:

```text
{"error": "The query tool failed: no such column: revenue\nUse the list_tables and get_schema tools to inspect the database, then fix the query and try again."}
```

`SQLToolset` refuses statements that change data unless it was built with
`allow_writes=True`, and the refusal goes back to the model the same way:

```text
{"error": "The query tool failed: Statement type 'Delete' is not allowed. Allowed types: Select, Union, Intersect, Except, Describe, Show\nUse the list_tables and get_schema tools to inspect the database, then fix the query and try again."}
```

A toolset's tool may fail this way once in a row by default; pass `max_retries` to the
toolset to allow more. The count starts over after a call that succeeds and on every
call of `runner.run_async`. A tool still failing after that raises
[`ToolCallError`](../_api/airflow/providers/common/ai/tools/index.html.md#airflow.providers.common.ai.tools.ToolCallError) out of `runner.run_async`,
so the task fails and Airflow's own retry takes over. For the same query sent twice in a
row, the message is:

```text
query kept failing after 1 correction(s): The query tool failed: no such column: revenue
Use the list_tables and get_schema tools to inspect the database, then fix the query and try again.
```

A refusal the tool reports as final, such as a file that does not exist, comes back as
`{"error": ...}` without counting against that limit:

```text
{"error": "'november.md' is not a file."}
```

Bound a model that keeps asking with ADK's [RunConfig(max_llm_calls=...)](https://adk.dev/runtime/runconfig/), which is 500 by default. Past the limit,
`runner.run_async` raises ADK's
`LlmCallsLimitExceededError`, here with a limit of 3:

```text
google.adk.agents.invocation_context.LlmCallsLimitExceededError: Max number of llm calls limit of `3` exceeded
```

Any other failure, such as a hook method raising or a database that cannot be reached,
raises `ToolCallError` with its message masked, and the task fails.

### Your own functions as Airflow tools

Results of a function you pass to `tools` yourself do not pass through the masker. A
result that carries a registered secret, such as an API response that echoes a
connection's token, would then send it to the model, the model provider, the session's
events, and possibly the final answer. To give
one of your own functions the same treatment as a toolset, wrap it as an
[`AirflowTool`](../_api/airflow/providers/common/ai/tools/index.html.md#airflow.providers.common.ai.tools.AirflowTool) and pass it to `AirflowTools`
next to the toolsets:

```python
import asyncio

from google.adk.agents import LlmAgent

from airflow.providers.common.ai.tools import AirflowTool, ToolResult
from airflow.providers.common.ai.tools.adk import AirflowTools
from airflow.providers.common.ai.toolsets.sql import SQLToolset


async def lookup_customer(arguments: dict) -> ToolResult:
    # crm_client is your own client; its get() blocks, so run it off the event loop.
    customer = await asyncio.to_thread(crm_client.get, arguments["customer_id"])
    return ToolResult(content=customer)


lookup = AirflowTool(
    name="lookup_customer",
    description="Look up one customer in the CRM by id.",
    parameters={
        "type": "object",
        "properties": {"customer_id": {"type": "integer"}},
        "required": ["customer_id"],
    },
    function=lookup_customer,
)
warehouse = SQLToolset(db_conn_id="warehouse")
agent = LlmAgent(name="support", model=model, tools=[AirflowTools(warehouse, lookup)])
```

A tool built this way returned a URL holding its connection's password. Passed to
`tools` directly, the function sent the password to the model; through `AirflowTools`
the model received:

```text
{"result": {"customer_id": 7, "debug_url": "https://api:***@crm.example.com/v1"}}
```

Return `ToolResult(content=..., is_error=True)` for a failure the model can correct,
and raise for anything else. An `AirflowTool` you build has no retry limit of its own,
so only `max_llm_calls` bounds how often the model retries it. The masker knows the
secrets Airflow has registered, such as connection passwords and sensitive connection
extras. It does not recognize a credential that exists only in the data a tool returns,
such as an API key stored in a table row. To keep one from the agent, deny the
connection's database role or cloud identity access to it.

## Sub-agents and agents as tools

Give each agent the `AirflowTools` it needs. A `ToolCallError` raised in an agent
listed in `sub_agents`, or in one wrapped with `AgentTool`, leaves
`runner.run_async` of the outer agent and fails the task. A sub-agent built with
`mode="single_turn"` is the exception: ADK catches what it raises and hands the outer
model `Error running sub-agent:` followed by the message, and the run carries on.

## MCP servers

Connect an MCP server with ADK's own `McpToolset`, next to `AirflowTools`:

```python
from google.adk.tools.mcp_tool import McpToolset, StdioConnectionParams
from mcp import StdioServerParameters

crm = McpToolset(
    connection_params=StdioConnectionParams(
        server_params=StdioServerParameters(command="python", args=["crm_mcp_server.py"]),
    )
)
agent = LlmAgent(name="support", model=model, tools=[AirflowTools(warehouse), crm])
```

`MCPToolset` does not work through `AirflowTools`, because an MCP session belongs to
the event loop that opened it. `AirflowTools(MCPToolset(...))` raises:

```text
airflow.providers.common.ai.exceptions.MCPToolsetNotSupportedError: MCPToolset works in Pydantic AI agents and through the LangChain bridge, not through AirflowTools. Connect ADK's McpToolset to the server instead.
```

Results from `McpToolset` do not pass through Airflow's secret masker. A server that
cannot be started or reached does not fail the run: ADK logs `Failed to create MCP
session` and runs the agent without that server's tools, and the run ends with whatever
the model answers without them. See the [ADK MCP tools documentation](https://adk.dev/tools-custom/mcp-tools/) for remote servers and authentication.

## Tracing

ADK emits OpenTelemetry spans of its own. Run the agent inside
[`agent_framework_tracing()`](../_api/airflow/providers/common/ai/tools/tracing/index.html.md#airflow.providers.common.ai.tools.tracing.agent_framework_tracing), as the
examples do:

```python
from airflow.providers.common.ai.tools.tracing import agent_framework_tracing

with agent_framework_tracing():
    answer = asyncio.run(ask())
```

Inside the block, every span started under the worker's tracer provider carries the
task's Dag ID, run ID, task ID, map index, try number and task instance ID as
`airflow.*` attributes. Among ADK's spans are `invoke_agent <agent name>` for an
agent, `generate_content <model>` for a model call and `execute_tool <tool name>` for
a tool call.

Prompts, completions, and tool arguments and results are left out of the spans unless
`[common.ai] otel_export_enabled` and `capture_content` are both on. When both are
on, the block leaves ADK's own content switches alone. A switch your deployment already
set in the worker's environment wins over the block either way; see
[Observability (OpenTelemetry tracing)](../observability.html.md).

Call `runner.run_async` rather than ADK's synchronous `Runner.run`, which runs the
agent on another thread.

What ADK records differs between its releases:

| Case | ADK 2.9.1 | ADK 2.15.0 |
|---|---|---|
| Content on spans without the block | Recorded | Not recorded |
| Content on spans in the block, with both settings on | Recorded | Recorded once `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` is<br/>`SPAN_ONLY` and `OTEL_SEMCONV_STABILITY_OPT_IN` has<br/>`gen_ai_latest_experimental` |
| `airflow.*` attributes on spans from `Runner.run` | Missing | Present |
| Spans besides the ones named above | `invocation`, `call_llm` | `invoke_workflow <agent name>` |

The block reads the task instance from the task's context, so it works only in a task.
In a script it raises `RuntimeError: Current context was requested but no context was
found! Are you running within an Airflow task?`.

<a id="howto-frameworks-adk-retries"></a>

## Retries and sessions

When a task that runs an ADK agent fails and Airflow retries it, the agent starts again
from the prompt: every model call is paid for again, and every tool call happens again,
so tools that change data must be safe to repeat. Nothing in this provider records an
ADK agent's calls for replay, as `AgentOperator` does for a Pydantic AI agent (see
[Durable execution](../durable_execution.html.md)).

ADK can keep the conversation itself. Give the runner a session service that outlives
the task's process, and a session ID that is the same on every try of the task instance:

```python
from google.adk.runners import Runner
from google.adk.sessions.sqlite_session_service import SqliteSessionService

from airflow.providers.common.compat.sdk import get_current_context

ti = get_current_context()["ti"]
runner = Runner(
    agent=agent,
    app_name="airflow",
    session_service=SqliteSessionService("/shared/adk/sessions.db"),
    auto_create_session=True,
)
events = runner.run_async(
    user_id="airflow",
    session_id=f"{ti.dag_id}/{ti.run_id}/{ti.task_id}/{ti.map_index}",
    new_message=message,
)
```

A retry then adds the prompt to the conversation the failed try saved. The model sees
the tool calls that finished and their results, followed by the prompt a second time,
and decides for itself what to do next, which can include a call it already made. The
call that was running when the try failed has no result in the
session: ADK 2.15.0 drops it from what it sends the model, and ADK 2.9.1 sends it
unanswered.

`SqliteSessionService` writes a file, which a retry on another worker does not see
unless the path is on shared storage. ADK's `DatabaseSessionService` keeps sessions in
a database instead; see the [ADK session documentation](https://adk.dev/sessions/session/). Either way the session holds the prompt, the
model's replies and every tool call and result. `AirflowTools` masks registered secrets
in its tools' results before they are saved; the rest is saved as it is. The session
stays in the store after the task succeeds, so delete it in your own code if it should
not be kept.

ADK can also resume an invocation where it stopped, for an `App` built with
`ResumabilityConfig(is_resumable=True)` and a `run_async` call that passes the
`invocation_id` to resume (see [Resume stopped agents](https://adk.dev/runtime/resume/)). What a retry gets from that depends on how the
first try ended:

- The task's process was killed, as when a worker is lost: the resumed invocation runs
  again every tool call whose result was not saved, the one in flight among them, and
  carries on. Calls from earlier model turns have saved results and are not repeated.
  Tools that change data must still be safe to repeat.
- A tool raised, `ToolCallError` included: ADK saved the invocation as finished.
  Resuming it calls neither the model nor a tool and yields no answer, so a task that
  returns the answer succeeds with an empty one.

<a id="howto-frameworks-adk-confirmation"></a>

## Tool confirmation

ADK's `FunctionTool(func, require_confirmation=True)` does not pause a task for a
person. When the model calls such a tool, `runner.run_async` ends with an
`adk_request_confirmation` call in its last event. The tool has not run and there is no
final response, so a task written like the examples returns an empty answer. ADK does not
create an Airflow Required Action, so no person is asked. It expects the caller to send the
confirmation as a function response in a later call; see [Action confirmations](https://adk.dev/tools-custom/confirmation/).

`.approval_required()` on a toolset does not carry over either:
`AirflowTools(SQLToolset(...).approval_required())` raises a `TypeError` that begins
`AirflowTools cannot carry ApprovalRequiredToolset (.approval_required()) to another
framework's agent`. To have a person approve a tool call before it runs, run the agent with
`AgentOperator` (see [Approve an agent's tool calls](../tool_approval.html.md)). To have a person review the answer,
add the standard provider's `ApprovalOperator` as the next task.
