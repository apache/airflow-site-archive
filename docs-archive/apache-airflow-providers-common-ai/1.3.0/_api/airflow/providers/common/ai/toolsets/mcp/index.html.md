# airflow.providers.common.ai.toolsets.mcp

MCP server toolset that resolves configuration from an Airflow connection.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.toolsets.mcp.MCPToolset(mcp_conn_id, \*, tool_prefix='', token_provider=None, env_provider=None)

Bases: [`airflow.providers.common.ai.utils.toolset_base.AirflowToolset`](../../utils/toolset_base/index.html.md#airflow.providers.common.ai.utils.toolset_base.AirflowToolset)

Toolset that connects to an MCP server configured via an Airflow connection.

Reads MCP server transport type, URL, command, and credentials from the
connection via [`MCPHook`](../../hooks/mcp/index.html.md#airflow.providers.common.ai.hooks.mcp.MCPHook) and
builds the matching PydanticAI `MCPToolset`.
All `AbstractToolset` methods delegate to the underlying MCP toolset.

This is the recommended way to use MCP servers in Airflow - it stores
server configuration in Airflow connections (and secret backends) rather
than hard-coding URLs and credentials in DAG code.

If you prefer full PydanticAI control, you can pass a
`MCPToolset` (built over a FastMCP transport)
directly to `AgentOperator(toolsets=[...])`, since it implements
`AbstractToolset`.

For MCP endpoints that need a freshly minted or short-lived token (e.g. a
Snowflake managed MCP server authenticated with a key-pair JWT, or OAuth /
Workload Identity / GitHub App tokens), pass a `token_provider` callable.
It is invoked once, the first time this toolset establishes a connection, and
its return value is used as the bearer token, so a fresh token is minted
rather than storing a long-lived secret in the connection.

For `stdio` servers whose subprocess needs a credential that lives in a
different connection, or one minted fresh per call (e.g. a Splunk/Vault
token), pass an `env_provider` callable instead. It is invoked once, the
first time this toolset establishes a connection, and its return value is
merged over the connection's static `Extra.env` (`env_provider` wins on
key conflicts).

* **Parameters:**
  * **mcp_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Airflow connection ID for the MCP server. Templated when
    the toolset is passed to `AgentOperator` / `@task.agent`.
  * **tool_prefix** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Optional prefix joined to each tool name with an underscore
    (e.g. `"weather"` → `"weather_get_forecast"`). Defaults to `""` (no prefix).
  * **token_provider** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Optional zero-argument callable returning a bearer
    token string, overriding the connection `password` for HTTP/SSE auth.
    Called once, the first time this toolset establishes a connection.
  * **env_provider** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]* *]*  *|* *None*) -- Optional zero-argument callable returning a
    `dict[str, str]` merged over the connection's `Extra.env` (winning on
    key conflicts) for the `stdio` subprocess environment. Called once, the
    first time this toolset establishes a connection.

#### agent_template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('_mcp_conn_id',)*

#### *property* id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

An ID for the toolset that is unique among all toolsets registered with the same agent.

If you're implementing a concrete implementation that users can instantiate more than once, you should let them optionally pass a custom ID to the constructor and return that here.

A toolset needs to have an ID in order to be used in a durable execution environment like Temporal, in which case the ID will be used to identify the toolset's activities within the workflow.

IDs wrapped in angle brackets ('<agent>' for an agent's own function toolset, '<output>' for
its output tools) name a role the framework fills on the user's behalf rather than a registered
toolset. Don't return one from your own toolset.

#### *async* \_\_aenter_\_()

Enter the toolset context.

This is where you can set up network connections in a concrete implementation.

#### *async* \_\_aexit_\_(\*args)

Exit the toolset context.

This is where you can tear down network connections in a concrete implementation.

#### *async* get_tools(ctx)

The tools that are available in this toolset.

#### *async* execute_tool(name, tool_args, \*, ctx, tool)

Run tool `name` with validated `tool_args` and return its result unmasked.

This is the method a subclass implements; `call_tool()` runs it and masks what it
returns. `ctx` and `tool` are keyword-only so that arguments can be added here later
without breaking subclasses.

#### airflow_tools()

Not supported: use the agent framework's own MCP client instead.

An MCP session belongs to the event loop that opened it, and a framework adapter's
`AirflowTools` run outside the Pydantic AI run that manages it, so every call would
reconnect to the server, and a stdio server would restart each time.
