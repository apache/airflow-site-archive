<a id="howto-operator-mcp-tool"></a>

# Call one MCP tool: `MCPToolOperator`

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../stability.html.md#howto-stability).

Use [`MCPToolOperator`](../_api/airflow/providers/common/ai/operators/mcp/index.html.md#airflow.providers.common.ai.operators.mcp.MCPToolOperator) to call one tool on an
[MCP](https://modelcontextprotocol.io/) server when the Dag already knows which tool to call and
with what arguments. No model is involved, so the call costs no tokens and does the same thing on
every run.

To let a model choose among a server's tools, give
[`MCPToolset`](../_api/airflow/providers/common/ai/toolsets/mcp/index.html.md#airflow.providers.common.ai.toolsets.mcp.MCPToolset) to `AgentOperator` instead (see
[MCP servers: MCPToolset](../toolsets/mcp.html.md)).

> **See also:**
> 
> [MCP server connection](../connections/mcp.html.md#howto-connection-mcp) for connection configuration.

## Basic usage

Name the connection, the tool and its arguments. `tool_name`, `arguments` and `mcp_conn_id`
are templated. This task files an issue only when the load fails:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_mcp_tool.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_mcp_tool.py):

```python
@dag(schedule=None, tags=["example"])
def example_mcp_tool_on_failure():
    """File an issue through the tracker's MCP server when the load fails."""

    @task
    def load() -> None:
        print("Loading the warehouse...")

    @task
    def publish() -> None:
        print("Publishing the refreshed tables...")

    loaded = load()
    loaded >> publish()
    loaded >> MCPToolOperator(
        task_id="file_issue",
        mcp_conn_id="tracker_mcp",
        tool_name="create_issue",
        arguments={"team": "DATA", "title": "{{ dag.dag_id }} failed in run {{ run_id }}"},
        trigger_rule="one_failed",
        retries=0,
    )


```

`retries=0` is set because `create_issue` is not idempotent: a retry after a timeout could file
the same issue twice.

`publish` is what keeps a failed load visible. Airflow sets a run's state from its leaf tasks, so
if `file_issue` were the only task after `load`, a run whose load failed and whose issue was
filed would end as `success`. With `publish` downstream of `load` as well, that run has an
`upstream_failed` leaf and ends as `failed`. When a Dag has nothing else to put after the task
that can fail, add an empty task with the default trigger rule.

## What the task pushes to XCom

Without `response_filter`, the task pushes:

- the tool's `structuredContent`, when the server sends it;
- otherwise the text blocks of the result, joined one per line;
- otherwise, when a block is not text (an image, for example), every block as a dict.

A server that publishes an output schema wraps a plain value, so a tool that returns `3` arrives
as `{"result": 3}`. A server that starts to send `structuredContent` changes the XCom value from
a string to a dict. Pass `response_filter` when a downstream task needs one fixed shape. It
receives FastMCP's `CallToolResult`, and any task context values it names as keyword arguments,
such as `run_id` here:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_mcp_tool.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_mcp_tool.py):

```python
def _mint_token() -> str:
    """
    Trade the client credentials on ``warehouse_oauth`` for a short-lived access token.

    The connection's host is the full URL of the token endpoint.
    """
    oauth = BaseHook.get_connection("warehouse_oauth")
    if not (oauth.host and oauth.login and oauth.password):
        raise ValueError("Connection 'warehouse_oauth' needs a host, a login and a password.")
    response = httpx2.post(
        oauth.host,
        data={"grant_type": "client_credentials"},
        auth=(oauth.login, oauth.password),
        timeout=30,
    )
    response.raise_for_status()
    return response.json()["access_token"]


def _extract_upstream_tables(result, run_id) -> dict[str, object]:
    return {"run_id": run_id, "upstream": result.structured_content["upstream"]}


@dag(schedule=None, tags=["example"])
def example_mcp_tool_response_filter():
    """Fetch a table's lineage through MCP, then hand it to the next task."""
    lineage = MCPToolOperator(
        task_id="fetch_lineage",
        mcp_conn_id="warehouse_mcp",
        tool_name="get_table_lineage",
        arguments={"table": "PROD.CORE.ORDERS"},
        token_provider=_mint_token,
        timeout=30,
        response_filter=_extract_upstream_tables,
    )

    @task
    def report(lineage: dict) -> None:
        upstream = lineage["upstream"]
        print(f"In {lineage['run_id']}, ORDERS reads from {len(upstream)} tables: {', '.join(upstream)}")

    report(lineage.output)


```

## Errors, timeouts and credentials

- When the server answers with `isError: true`, the task fails with
  [`MCPToolCallError`](../_api/airflow/providers/common/ai/exceptions/index.html.md#airflow.providers.common.ai.exceptions.MCPToolCallError), which carries the server's
  message. The task's `retries` apply as usual.
- `timeout` bounds each response from the server. For HTTP and SSE it also bounds opening the
  session: a server that accepts the connection and then goes quiet fails the task with a
  `TimeoutError` after `timeout` seconds. A `stdio` server's startup is bounded by the
  connection's `Extra.timeout` instead. `None` or `0` sets no limit.
- `token_provider` and `env_provider` work as they do on `MCPToolset`: they mint a bearer
  token for an HTTP or SSE server, or environment variables for a `stdio` server, once per task
  attempt. See [MCP servers: MCPToolset](../toolsets/mcp.html.md).
- `log_response=True` writes the value pushed to XCom to the task log. It is off by default, since a result can
  be large or hold data that should not reach the log.

Each task opens one session, calls the tool once, and closes the session. A `stdio` server starts
and stops with the task.

## Calling a server from a `@task`

For anything beyond one call, such as listing tools or several calls in one session, use
`MCPHook` in a plain `@task`. `call_tool` makes one call and raises on `isError`.
`get_client` returns a FastMCP `Client` for everything else:

```python
import asyncio

from airflow.providers.common.ai.hooks.mcp import MCPHook
from airflow.sdk import task


@task
def check_forecast_schema() -> None:
    client = MCPHook("weather_mcp").get_client(timeout=30)

    async def required_fields() -> list[str]:
        async with client:
            tools = {tool.name: tool for tool in await client.list_tools()}
            schema = tools["get_forecast"].model_dump(by_alias=True)["inputSchema"]
            return schema.get("required", [])

    if "city" not in asyncio.run(required_fields()):
        raise ValueError("get_forecast no longer requires a city")
```

Build the client before the event loop starts, as above: reading the connection is a blocking call.

Both methods are experimental like the operator, and `get_client`'s `timeout` covers less than
the operator's for an SSE server: see [Calling a server without an agent](../hooks/mcp.html.md#howto-hook-mcp-direct).
