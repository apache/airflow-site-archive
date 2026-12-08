# airflow.providers.common.ai.tools.anthropic

Give Airflow tools to an agent loop run by the Anthropic SDK's tool runner.

> **Note:**
> 
> Experimental; see [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

## Classes

## Module Contents

### *class* airflow.providers.common.ai.tools.anthropic.AirflowTools(\*sources)

Airflow's tools for the tool runner of a synchronous `Anthropic` client.

Pass toolsets that implement
[`ToolProvider`](../index.html.md#airflow.providers.common.ai.tools.ToolProvider), such as `SQLToolset`
and `HookToolset`, optionally wrapped with `.filtered()`,
`.prefixed()` or `.renamed()` (a `.filtered()` function runs once, when this
is built, with `ctx.deps` set to `None`), or individual
[`AirflowTool`](../index.html.md#airflow.providers.common.ai.tools.AirflowTool) objects. Give [`tools`](#airflow.providers.common.ai.tools.anthropic.AirflowTools.tools)
to `client.beta.messages.tool_runner` and drive the runner with [`run()`](#airflow.providers.common.ai.tools.anthropic.AirflowTools.run):

```python
from anthropic import Anthropic

from airflow.providers.common.ai.tools.anthropic import AirflowTools
from airflow.providers.common.ai.toolsets import SQLToolset

client = Anthropic()
tools = AirflowTools(SQLToolset("warehouse", allowed_tables=["orders"]))
runner = client.beta.messages.tool_runner(
    model="claude-opus-5-5",
    max_tokens=16000,
    tools=tools.tools,
    messages=[...],
)
message = tools.run(runner)
```

Each tool keeps its source's name, description and argument schema, and every
result passes through Airflow's secret masker first. A failure the model can
correct, such as a query naming a missing column, reaches it as a `tool_result`
with `is_error: true`, counted against the tool's retry limit once per model
turn. A tool that is still failing once the limit is used up, or a failure the
model cannot fix, such as a hook raising, makes [`run()`](#airflow.providers.common.ai.tools.anthropic.AirflowTools.run) raise
[`ToolCallError`](../index.html.md#airflow.providers.common.ai.tools.ToolCallError) before the next model
request, so the task fails and Airflow retries it. The runner on its own hands
every exception back to the model, so drive it with [`run()`](#airflow.providers.common.ai.tools.anthropic.AirflowTools.run) rather than
`until_done()`. A runner that reaches its `max_iterations` while the model is still
calling tools makes [`run()`](#airflow.providers.common.ai.tools.anthropic.AirflowTools.run) raise
[`ToolRunnerMaxIterationsError`](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.ToolRunnerMaxIterationsError), since
its last message holds no answer. A runner created with `stream=True` is not
supported.

For an `AsyncAnthropic` client, use [`AsyncAirflowTools`](#airflow.providers.common.ai.tools.anthropic.AsyncAirflowTools).

* **Parameters:**
  **sources** ([*airflow.providers.common.ai.tools.ToolSource*](../index.html.md#airflow.providers.common.ai.tools.ToolSource)) -- Toolsets and tools to add, in order.

#### tools *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[anthropic.lib.tools.BetaFunctionTool[[collections.abc.Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[..., [str](https://docs.python.org/3/builtins/stdtypes.html#str)]]]*

#### run(runner)

Drive `runner` to its final message.

* **Raises:**
  * [**ToolCallError**](../index.html.md#airflow.providers.common.ai.tools.ToolCallError) -- when a tool failed in a way the model cannot fix.
  * [**ToolRunnerMaxIterationsError**](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.ToolRunnerMaxIterationsError) -- when the runner reached `max_iterations`
    while the model was still calling tools.

### *class* airflow.providers.common.ai.tools.anthropic.AsyncAirflowTools(\*sources)

Airflow's tools for the tool runner of an `AsyncAnthropic` client.

The asynchronous counterpart of [`AirflowTools`](#airflow.providers.common.ai.tools.anthropic.AirflowTools), with the same behaviour:

```python
tools = AsyncAirflowTools(SQLToolset("warehouse", allowed_tables=["orders"]))
runner = AsyncAnthropic().beta.messages.tool_runner(
    model="claude-opus-5-5",
    max_tokens=16000,
    tools=tools.tools,
    messages=[...],
)
message = await tools.run(runner)
```

* **Parameters:**
  **sources** ([*airflow.providers.common.ai.tools.ToolSource*](../index.html.md#airflow.providers.common.ai.tools.ToolSource)) -- Toolsets and tools to add, in order.

#### tools *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[anthropic.lib.tools.BetaAsyncFunctionTool[[collections.abc.Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[..., [collections.abc.Coroutine](https://docs.python.org/3/library/collections.abc.html#collections.abc.Coroutine)[Any, Any, [str](https://docs.python.org/3/builtins/stdtypes.html#str)]]]]*

#### *async* run(runner)

Drive `runner` to its final message.

* **Raises:**
  * [**ToolCallError**](../index.html.md#airflow.providers.common.ai.tools.ToolCallError) -- when a tool failed in a way the model cannot fix.
  * [**ToolRunnerMaxIterationsError**](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.ToolRunnerMaxIterationsError) -- when the runner reached `max_iterations`
    while the model was still calling tools.
