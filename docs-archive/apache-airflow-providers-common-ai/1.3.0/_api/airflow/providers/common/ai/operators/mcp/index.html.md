# airflow.providers.common.ai.operators.mcp

Operator that calls one tool on an MCP server, with no model involved.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.operators.mcp.MCPToolOperator(\*, tool_name, arguments=None, mcp_conn_id=MCPHook.default_conn_name, token_provider=None, env_provider=None, timeout=None, response_filter=None, log_response=False, \*\*kwargs)

Bases: [`airflow.providers.common.compat.sdk.BaseOperator`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.BaseOperator)

Call one tool on an MCP server and push its result to XCom.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

Use it when the Dag already knows which tool to call and with what arguments, so no
model needs to choose. To let a model choose among a server's tools, give
[`MCPToolset`](../../toolsets/mcp/index.html.md#airflow.providers.common.ai.toolsets.mcp.MCPToolset) to `AgentOperator` instead.

Each task opens one session, calls the tool once, and closes the session. A `stdio`
server starts and stops with the task. The task fails with
[`MCPToolCallError`](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.MCPToolCallError) when the server answers
with `isError: true`.

Without `response_filter`, the XCom value is the tool's `structuredContent` when the
server sends it; otherwise the result's text when every content block is text; otherwise
every content block as a dict. A server that starts to send `structuredContent` changes
the value from a string to a dict, so pass `response_filter` when a downstream task needs
one fixed shape.

* **Parameters:**
  * **tool_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- The name of the tool, as the server lists it.
  * **arguments** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]*  *|* *None*) -- The tool's arguments. The server validates them against the tool's
    input schema.
  * **mcp_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- The MCP connection to use.
  * **token_provider** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- A callable that returns a bearer token for an HTTP or SSE server,
    in place of the connection password. It runs once per task attempt.
  * **env_provider** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]* *]*  *|* *None*) -- A callable that returns environment variables for a `stdio` server,
    merged over the connection's `Extra.env`. It runs once per task attempt.
  * **timeout** ([*float*](https://docs.python.org/3/builtins/functions.html#float) *|* *None*) -- Seconds to wait for each response from the server. For HTTP and SSE it also
    bounds opening the session, and the task fails with `TimeoutError` when that takes
    longer; a `stdio` server's startup is bounded by the connection's `Extra.timeout`.
    `None` or `0` sets no limit.
  * **response_filter** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *...* *,* *Any* *]*  *|* *None*) -- A callable that takes FastMCP's `CallToolResult`, and the task
    context values it names as keyword arguments, and returns the value to push to XCom.
  * **log_response** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Log the value pushed to XCom. Off by default, since a result can be
    large or hold data that should not reach the task log.

#### template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('mcp_conn_id', 'tool_name', 'arguments')*

#### template_fields_renderers

#### tool_name

#### arguments *= None*

#### mcp_conn_id *= 'mcp_default'*

#### token_provider *= None*

#### env_provider *= None*

#### timeout *= None*

#### response_filter *= None*

#### log_response *= False*

#### *property* hook *: [airflow.providers.common.ai.hooks.mcp.MCPHook](../../hooks/mcp/index.html.md#airflow.providers.common.ai.hooks.mcp.MCPHook)*

#### execute(context)

Derive when creating an operator.

The main method to execute the task. Context is the same dictionary used
as when rendering jinja templates.

Refer to get_template_context for more context.
