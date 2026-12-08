# airflow.providers.common.ai.hooks.mcp

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.hooks.mcp.join_text_blocks(content)

Join the text blocks of an MCP result, one per line, skipping every other kind of block.

### *class* airflow.providers.common.ai.hooks.mcp.MCPHook(mcp_conn_id=default_conn_name, tool_prefix='', \*, token_provider=None, env_provider=None, \*\*kwargs)

Bases: [`airflow.providers.common.compat.sdk.BaseHook`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.BaseHook)

Hook for connecting to MCP (Model Context Protocol) servers.

Manages connection configuration for MCP servers. Supports three
transport types: HTTP (Streamable HTTP), SSE, and stdio.

Connection fields:
: - **host**: Server URL for HTTP/SSE transports (e.g. `http://localhost:3001/mcp`)
  - **password**: Auth token (optional)
  - **Extra.transport**: Transport type - `http` (default), `sse`, or `stdio`
  - **Extra.command**: Command to run for stdio transport (e.g. `uvx`)
  - **Extra.args**: Command arguments for stdio transport (e.g. `["mcp-run-python"]`)
  - **Extra.env**: Environment variables for the stdio subprocess (e.g.
    `{"API_KEY": "..."}`). Ignored for HTTP/SSE.
  - **Extra.timeout**: Connection init timeout in seconds for stdio (default: 10)

For HTTP/SSE transports the `Authorization` header is, by default, a static
`Bearer` token taken from the connection `password`. Endpoints that require
a freshly minted or short-lived token (e.g. a Snowflake managed MCP server
authenticated with a key-pair JWT, OAuth/refresh tokens, Workload Identity
Federation, or GitHub App installation tokens) can pass a `token_provider`
callable instead. Its return value is used as the bearer token, so a fresh token
is minted without storing a long-lived secret in the connection.

For the `stdio` transport, the subprocess environment is, by default, the
static `Extra.env` mapping -- a fine place for a value that genuinely
belongs to this connection. When the credential has no stable static form to
store here at all -- it lives in a different connection (e.g. a Splunk
credential a Splunk connection already manages), or is minted fresh per call
(e.g. a Vault lease) -- pass an `env_provider` callable instead. Its return
value is merged over `Extra.env` (`env_provider` keys win on conflicts).

Both callables run each time the hook builds a transport: once for
[`get_conn()`](#airflow.providers.common.ai.hooks.mcp.MCPHook.get_conn), whose toolset is cached for the hook's lifetime, and again on
every [`get_client()`](#airflow.providers.common.ai.hooks.mcp.MCPHook.get_client) or [`call_tool()`](#airflow.providers.common.ai.hooks.mcp.MCPHook.call_tool) call.

* **Parameters:**
  * **mcp_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Airflow connection ID for the MCP server.
  * **tool_prefix** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Optional prefix prepended to tool names
    (e.g. `"weather"` → `"weather_get_forecast"`). Defaults to `""` (no prefix).
  * **token_provider** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Optional zero-argument callable returning a bearer
    token string. When set, it overrides the connection `password` for the
    `Authorization` header on HTTP/SSE transports. Ignored for the `stdio`
    transport.
  * **env_provider** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]* *]*  *|* *None*) -- Optional zero-argument callable returning a
    `dict[str, str]` of environment variables for the `stdio` subprocess.
    Merged over `Extra.env` (`env_provider` wins on key conflicts). Ignored
    for the `http`/`sse` transports.

#### conn_name_attr *= 'mcp_conn_id'*

#### default_conn_name *= 'mcp_default'*

#### conn_type *= 'mcp'*

#### hook_name *= 'MCP Server'*

#### mcp_conn_id *= 'mcp_default'*

#### tool_prefix *= ''*

#### token_provider *= None*

#### env_provider *= None*

#### *static* get_ui_field_behaviour()

Return custom field behaviour for the Airflow connection form.

#### get_conn()

Return a configured PydanticAI MCP toolset instance.

Builds a `MCPToolset` over the FastMCP transport
matching the transport type in the connection's extra field:

- `http` (default): `fastmcp.client.transports.StreamableHttpTransport`
- `sse`: `fastmcp.client.transports.SSETransport`
- `stdio`: `fastmcp.client.transports.StdioTransport`

When `tool_prefix` is set the toolset is wrapped via
`prefixed()`, so a
prefix of `"weather"` yields tool names like `weather_get_forecast`.

The result is cached for the lifetime of this hook instance.

#### get_client(\*, timeout=None)

Return a new FastMCP `Client` for calling the server directly, without an agent.

> **Note:**
> 
> Experimental: this returns FastMCP's own `Client`, so it can change or be removed
> in a minor release of this provider. See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

Build the client before entering the event loop that uses it, since reading the
connection is a blocking call. Then use it as an async context manager, which connects
on entry and disconnects on exit:

```default
client = MCPHook("weather_mcp").get_client(timeout=30)


async def list_tool_names() -> list[str]:
    async with client:
        return [tool.name for tool in await client.list_tools()]
```

Every call reads the connection again and builds a new client, so `token_provider`
and `env_provider` run again too. A `stdio` server process stops when the client
disconnects. `tool_prefix` does not apply: it only renames tools for an agent.

* **Parameters:**
  **timeout** ([*float*](https://docs.python.org/3/builtins/functions.html#float) *|* *None*) -- Seconds to wait for each response from the server. For HTTP and SSE it
  also bounds the `initialize` handshake; a `stdio` server's startup is bounded by
  the connection's `Extra.timeout` instead. `None` or `0` sets no limit. The handshake
  starts once the transport has connected, and an SSE server that accepts the request
  and never sends its `endpoint` event does not get that far, so put
  `asyncio.timeout()` around `async with client` for an SSE server.
  [`call_tool()`](#airflow.providers.common.ai.hooks.mcp.MCPHook.call_tool) does that itself.

#### call_tool(tool_name, arguments=None, \*, timeout=None)

Call one tool on the server and return FastMCP's `CallToolResult`.

> **Note:**
> 
> Experimental: this returns FastMCP's own `CallToolResult`, so it can change or be
> removed in a minor release of this provider. See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

Opens a session, calls the tool, and closes the session, all on a new event loop.

* **Parameters:**
  * **tool_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- The name of the tool, as the server lists it.
  * **arguments** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]*  *|* *None*) -- The tool's arguments. The server validates them against the
    tool's input schema.
  * **timeout** ([*float*](https://docs.python.org/3/builtins/functions.html#float) *|* *None*) -- Seconds to wait for an HTTP or SSE server to open the session, and then
    for each response from the server. A `stdio` server's startup is bounded by the
    connection's `Extra.timeout` instead. `None` or `0` sets no limit.
* **Raises:**
  * [**MCPToolCallError**](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.MCPToolCallError) -- If the server reports the call as an error (`isError`).
  * [**TimeoutError**](https://docs.python.org/3/builtins/exceptions.html#TimeoutError) -- If an HTTP or SSE server does not open the session within
    `timeout` seconds.

#### test_connection()

Test connection by verifying configuration is valid.

Validates that the connection has the required fields for the
configured transport type. Does NOT connect to the MCP server: for
`stdio` that would run the connection's command on the API server.
