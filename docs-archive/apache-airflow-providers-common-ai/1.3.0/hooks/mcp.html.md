<a id="howto-hook-mcp"></a>

# `MCPHook`

Use [`MCPHook`](../_api/airflow/providers/common/ai/hooks/mcp/index.html.md#airflow.providers.common.ai.hooks.mcp.MCPHook) to connect a Dag
task to an [MCP (Model Context Protocol)](https://modelcontextprotocol.io/)
server. The hook manages the server's connection configuration -- transport
type, URL or subprocess command, and credentials -- and builds the matching
client transport, so a Dag never hard-codes a server URL or an auth token.
Three transport types are supported: HTTP (Streamable HTTP), SSE, and stdio.

> **See also:**
> 
> [MCP server connection](../connections/mcp.html.md#howto-connection-mcp) for connection configuration and JSON examples.

## Role in a Dag: give an agent `MCPToolset`, not the hook

A Dag that lets a model choose among a server's tools should not instantiate
`MCPHook` directly. The entry point for an agent is
[`MCPToolset`](../_api/airflow/providers/common/ai/toolsets/mcp/index.html.md#airflow.providers.common.ai.toolsets.mcp.MCPToolset) (see
[MCP servers: MCPToolset](../toolsets/mcp.html.md)), which resolves the hook lazily from an Airflow connection
and manages the underlying session lifecycle for you. To call a tool the Dag
already knows, with no model, use
[`MCPToolOperator`](../_api/airflow/providers/common/ai/operators/mcp/index.html.md#airflow.providers.common.ai.operators.mcp.MCPToolOperator) (see
[Call one MCP tool: MCPToolOperator](../operators/mcp.html.md)) or the hook's `call_tool` and `get_client` methods
described [below](#howto-hook-mcp-direct).

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_mcp.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_mcp.py):

```python
@dag(tags=["example"])
def example_mcp_toolset():
    """Use an MCP server configured via an Airflow connection."""
    AgentOperator(
        task_id="mcp_agent",
        prompt="What tools are available? Run the hello tool.",
        llm_conn_id="pydanticai_default",
        system_prompt="You are a helpful assistant with access to MCP tools.",
        toolsets=[
            MCPToolset(mcp_conn_id="my_mcp_server"),
        ],
    )


```

Pass one or more `MCPToolset` instances to
[`AgentOperator`](../_api/airflow/providers/common/ai/operators/agent/index.html.md#airflow.providers.common.ai.operators.agent.AgentOperator)'s
`toolsets` parameter and it drives `MCPHook` internally on every call.
Under the hood, `MCPToolset` builds an `MCPHook` from `mcp_conn_id`,
`tool_prefix`, `token_provider`, and `env_provider`, then calls
`hook.get_conn()` the first time it needs the server.

## What `MCPHook` itself does

`MCPHook.get_conn()` reads the connection's transport type from
`Extra.transport` and returns a configured pydantic-ai
[MCPToolset](https://ai.pydantic.dev/mcp/client/) -- an *upstream*
pydantic-ai class, distinct from Airflow's own
[`MCPToolset`](../_api/airflow/providers/common/ai/toolsets/mcp/index.html.md#airflow.providers.common.ai.toolsets.mcp.MCPToolset) described above
-- built over the matching [FastMCP](https://gofastmcp.com/) transport:

- `http` (default): `fastmcp.client.transports.StreamableHttpTransport`
- `sse`: `fastmcp.client.transports.SSETransport`
- `stdio`: `fastmcp.client.transports.StdioTransport`

When `tool_prefix` is set, the returned toolset is wrapped so every tool
name gets that prefix (e.g. `"weather"` yields `weather_get_forecast`).
The result is cached for the lifetime of the hook instance.

`test_connection()` validates that the connection has the fields required
for its configured transport, but does not connect to the server. Connecting
would start a `stdio` server's command on the API server whenever someone
tests the connection.

<a id="howto-hook-mcp-direct"></a>

## Calling a server without an agent

Two methods call the server directly. Both are experimental, like
`MCPToolOperator`: they return FastMCP's own types, so they can change in a
minor release of this provider.

- `call_tool(tool_name, arguments, timeout=...)` opens a session, calls one
  tool, closes the session, and returns FastMCP's `CallToolResult`. It raises
  [`MCPToolCallError`](../_api/airflow/providers/common/ai/exceptions/index.html.md#airflow.providers.common.ai.exceptions.MCPToolCallError) when the
  server answers with `isError: true`, and `TimeoutError` when an HTTP or
  SSE server does not open the session within `timeout` seconds.
  [`MCPToolOperator`](../_api/airflow/providers/common/ai/operators/mcp/index.html.md#airflow.providers.common.ai.operators.mcp.MCPToolOperator) uses it
  (see [Call one MCP tool: MCPToolOperator](../operators/mcp.html.md)).
- `get_client(timeout=...)` returns a new FastMCP `Client` for anything
  else, such as listing tools or several calls in one session. Each call reads
  the connection again and runs `token_provider` or `env_provider` again. A
  `stdio` server stops when the client disconnects, and `tool_prefix` does
  not apply. Its `timeout` does not cover the wait for an SSE server to open
  its event stream, so put `asyncio.timeout()` around `async with client`
  for an SSE server.

`token_provider` and `env_provider` replace a static token or a static
`Extra.env` value with a zero-argument callable. `get_conn()` invokes it
once, the first time the hook builds its toolset, and caches the toolset for the
hook's lifetime. `get_client()` and `call_tool()` invoke it again on every
call. [MCP servers: MCPToolset](../toolsets/mcp.html.md) explains both callables.

## Connection fields

`MCPHook` uses the `mcp` connection type. [MCP server connection](../connections/mcp.html.md#howto-connection-mcp) documents
each field (`host`, `password` and the `transport`, `command`, `args`,
`env` and `timeout` keys in `extra`) with a JSON example per transport.

## Dependencies

Install the `mcp` extra:

```default
pip install "apache-airflow-providers-common-ai[mcp]"
```
