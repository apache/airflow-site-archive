# airflow.providers.common.ai.tools

Framework-neutral tools backed by Airflow connections.

An [`AirflowTool`](#airflow.providers.common.ai.tools.AirflowTool) is one operation an agent can call: a name, a
description, a JSON Schema for its arguments, and an async function. Nothing in
it belongs to a particular agent framework, so the same tool can be handed to
Strands Agents, Google ADK, LangChain, the Anthropic SDK's tool runner, the OpenAI Agents SDK,
the Claude Agent SDK or the OpenAI Codex SDK through a small adapter, while the agent itself
stays native to that framework.

The toolsets this provider ships, such as
[`SQLToolset`](../toolsets/sql/index.html.md#airflow.providers.common.ai.toolsets.sql.SQLToolset) and
[`HookToolset`](../toolsets/hook/index.html.md#airflow.providers.common.ai.toolsets.hook.HookToolset), implement
[`ToolProvider`](#airflow.providers.common.ai.tools.ToolProvider) and expose their tools through
[`ToolProvider.airflow_tools()`](#airflow.providers.common.ai.tools.ToolProvider.airflow_tools). Such a toolset wrapped with `.filtered()`,
`.prefixed()` or `.renamed()` is accepted too.

## Submodules

* [airflow.providers.common.ai.tools.adk](adk/index.html.md)
* [airflow.providers.common.ai.tools.anthropic](anthropic/index.html.md)
* [airflow.providers.common.ai.tools.claude_agent_sdk](claude_agent_sdk/index.html.md)
* [airflow.providers.common.ai.tools.openai_agents](openai_agents/index.html.md)
* [airflow.providers.common.ai.tools.openai_codex](openai_codex/index.html.md)
* [airflow.providers.common.ai.tools.strands](strands/index.html.md)
* [airflow.providers.common.ai.tools.tracing](tracing/index.html.md)

## Attributes

## Exceptions

## Classes

## Functions

## Package Contents

### *exception* airflow.providers.common.ai.tools.ToolCallError

Bases: [`Exception`](https://docs.python.org/3/builtins/exceptions.html#Exception)

A tool call failed in a way the model cannot fix by changing its arguments.

The message has already been through Airflow's secret masker. Adapters let it
propagate so the agent run, and with it the task, fails and Airflow's retry
handles it, the same way an unhandled tool error fails an `AgentOperator` run.

### *class* airflow.providers.common.ai.tools.ToolResult

The outcome of one tool call, as the agent framework receives it.

* **Parameters:**
  * **content** -- What the model sees. A string or any JSON-compatible value.
  * **is_error** -- Whether the call failed in a way the model can correct, such as
    a query naming a column that does not exist. Adapters map this to the
    framework's own error status, so a failure is never inferred from the text of
    `content`.

#### content *: pydantic.JsonValue*

#### is_error *: [bool](https://docs.python.org/3/builtins/functions.html#bool)* *= False*

### *class* airflow.providers.common.ai.tools.AirflowTool

One operation an agent can call, independent of any agent framework.

Call it through [`call()`](#airflow.providers.common.ai.tools.AirflowTool.call), never `function` directly: [`call()`](#airflow.providers.common.ai.tools.AirflowTool.call) is the
one path every adapter shares, and it is where Airflow's secret masker runs on
everything returned to the model.

* **Parameters:**
  * **name** -- Tool name shown to the model.
  * **description** -- What the tool does, shown to the model.
  * **parameters** -- JSON Schema (`"type": "object"`) for the tool's arguments.
  * **function** -- Async function that performs the operation. It receives the
    arguments the model supplied and returns a [`ToolResult`](#airflow.providers.common.ai.tools.ToolResult). It returns an
    error result for a failure the model can correct, and raises for anything else.

#### name *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### description *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### parameters *: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), Any]*

#### function *: [collections.abc.Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[[dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), Any]], [collections.abc.Awaitable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Awaitable)[[ToolResult](#airflow.providers.common.ai.tools.ToolResult)]]*

#### *async* call(arguments)

Run the tool and return a result that is safe to hand back to the model.

The content of the result, including error text, passes through Airflow's
secret masker, so a connection password that ends up in a result is replaced
with `***` before it reaches the model, the model provider, or anything the
framework records. The masker only knows secrets Airflow has registered, such
as connection passwords and sensitive connection extras.

* **Raises:**
  [**ToolCallError**](#airflow.providers.common.ai.tools.ToolCallError) -- when `function` raises. The original exception is
  logged to the task log, which masks it; only the masked message travels
  on, because frameworks record a failed call's exception, cause included,
  in their traces.

### *class* airflow.providers.common.ai.tools.ToolProvider

Bases: `Protocol`

A source of [`AirflowTool`](#airflow.providers.common.ai.tools.AirflowTool) objects, such as a toolset bound to one connection.

#### airflow_tools()

Return the tools this provider exposes.

### *type* airflow.providers.common.ai.tools.ToolSource *= [ToolProvider](#airflow.providers.common.ai.tools.ToolProvider) | [AirflowTool](#airflow.providers.common.ai.tools.AirflowTool) | FilteredToolset[Any] | PrefixedToolset[Any] | RenamedToolset[Any]*

What a framework adapter accepts: a tool, or a toolset that `.filtered()`, `.prefixed()` and `.renamed()` may wrap.

### airflow.providers.common.ai.tools.collect_tools(sources)

Flatten toolsets and individual tools, as a framework adapter receives them, into tools.

A toolset wrapped with `.filtered()`, `.prefixed()` or `.renamed()` contributes the
tools the wrappers offer, under the names they give them. The `.filtered()` function runs
once, here, with an inert run context, so a filter that reads per-run state does not
re-evaluate it before each model turn.

* **Raises:**
  * [**TypeError**](https://docs.python.org/3/builtins/exceptions.html#TypeError) -- when a source is another wrapper, such as `.approval_required()`, or
    has no `airflow_tools()` method.
  * [**MCPToolsetNotSupportedError**](../exceptions/index.html.md#airflow.providers.common.ai.exceptions.MCPToolsetNotSupportedError) -- when a source is an `MCPToolset`. Connect the
    framework's own MCP client to the server instead.
  * [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) -- when two tools share a name. Frameworks route a call by name, so one
    of them would silently never run; give the toolsets different `tool_prefix` values,
    where they take one, or wrap them with `.prefixed()`. Also when a `.renamed()` map
    sends an offered name to a name the toolset does not have, such as a map written backwards.
