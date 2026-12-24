<a id="howto-frameworks-pydantic-ai"></a>

# Pydantic AI

This provider's operators run [Pydantic AI](https://ai.pydantic.dev/) agents, and
[`AgentOperator`](../_api/airflow/providers/common/ai/operators/agent/index.html.md#airflow.providers.common.ai.operators.agent.AgentOperator) builds one for you
from a connection, a prompt and a list of toolsets. If you already have a Pydantic AI
agent, with its own instructions, output types, capabilities or history processing, you
do not have to rebuild it as an `AgentOperator`. Run it in a `@task` and give it what
Airflow has: a model from a connection, and toolsets bound to your connections.

## Run your own agent in a task

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_pydantic_ai_agent.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_pydantic_ai_agent.py):

```python
@dag(tags=["example"])
def example_pydantic_ai_agent():
    """Answer a question across a database and a reports bucket with your own agent."""

    @task
    def run_pydantic_ai_agent(question: str = DEFAULT_QUESTION) -> str:
        from airflow.providers.common.ai.toolsets.sql import SQLToolset

        agent = Agent(
            PydanticAIHook.get_hook(LLM_CONN_ID).get_conn(),
            instructions=(
                "You check reports against the warehouse. Read the report files, query the "
                "orders table, and say whether the numbers agree."
            ),
            toolsets=[
                SQLToolset(db_conn_id=DB_CONN_ID, allowed_tables=["orders"]),
                ObjectStorageToolset(FILES, conn_id=FILES_CONN_ID),
            ],
        )
        return agent.run_sync(question).output

    run_pydantic_ai_agent()


```

`PydanticAIHook.get_hook` returns the hook for the connection's type, and its
[`get_conn()`](../_api/airflow/providers/common/ai/hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.get_conn) returns
the Pydantic AI model the connection describes, with the same vendor prefixes, fallback
connections and self-hosted endpoints as `AgentOperator`; see [Supported model providers](../model_providers.html.md).
Every toolset this provider ships is a Pydantic AI toolset, so it goes into
`toolsets=` as it is, next to any toolsets and tools of your own.

For the OpenTelemetry spans and secret masking `AgentOperator` gets, build the agent
with the hook's
[`create_agent()`](../_api/airflow/providers/common/ai/hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.create_agent)
instead of `Agent(...)`. It takes the same arguments, and under `[common.ai]
otel_export_enabled` it sends the agent's spans through Airflow's tracing, without prompt
text unless `capture_content` is on; see [Observability (OpenTelemetry tracing)](../observability.html.md). Pydantic AI's own
instrumentation records prompt and completion text by default. It also passes what every
tool returns or raises through Airflow's secret masker, whichever toolset or capability
supplied the tool. To get that masking on an agent you build with `Agent(...)`, add
[`MaskingCapability`](../_api/airflow/providers/common/ai/utils/toolset_base/index.html.md#airflow.providers.common.ai.utils.toolset_base.MaskingCapability) last in its
`capabilities`:

```python
from airflow.providers.common.ai.utils.toolset_base import MaskingCapability

agent = Agent(model, toolsets=[my_toolset], capabilities=[MaskingCapability()])
```

Pydantic AI 2.43 and later print a first-run banner to stderr when Airflow was started from
a coding agent such as Claude Code, Cursor or Codex, and a task's stderr lands in its log
as `ERROR` lines. Importing `PydanticAIHook`, as the example above does, turns the
banner off for the task process; for an agent run without the hook, set
`PYDANTIC_AI_NO_BANNER=1` in the worker environment.

## What you get, and what you do not

The SQL, hook, object storage, DataFusion, MCP, sandbox and managed-agent toolsets behave
as they do inside `AgentOperator`: SQL validation, `allowed_tables`, result bounds,
object-storage path checks, and the secret masker on everything a tool returns, including
the text of a failure the model is asked to correct. Their calls are counted in the
`common_ai.tool_calls` metric described in [Observability (OpenTelemetry tracing)](../observability.html.md). The Agent Skills
toolset is the exception: its results are masked only in an agent built with
`create_agent` or given `MaskingCapability`, and its calls are not counted.

`AgentOperator` adds things on top of the agent that a task running your own agent
does not get:

- Durable replay of model and tool steps across task retries, on by default for a task that
  can retry on Airflow 3.3 and later. Your own agent has it only if you attach
  `AirflowDurability` ([Durable execution](../durable_execution.html.md)).
- Human review of the output (`enable_hitl_review`), and a pause for a person to
  approve marked tool calls before they run ([Approve an agent's tool calls](../tool_approval.html.md)).
- Rendering of templated connection IDs in toolsets, such as `SQLToolset("{{ ... }}")`.
  In your own task, pass the connection ID itself.
- Tool call logging, and the task's identity (`airflow.dag_id`, `airflow.task_id`
  and the rest) on the agent's spans.

If you find yourself rebuilding one of these, that is a sign `AgentOperator` fits:
its `agent_params` passes any other argument through to the Pydantic AI `Agent`.
