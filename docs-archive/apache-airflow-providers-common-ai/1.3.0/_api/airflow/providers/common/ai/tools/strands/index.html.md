# airflow.providers.common.ai.tools.strands

Give Airflow tools to a [Strands Agents](https://strandsagents.com/) agent.

> **Note:**
> 
> Experimental; see [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

## Classes

## Module Contents

### *class* airflow.providers.common.ai.tools.strands.AirflowTools(\*sources)

Bases: `strands.plugins.Plugin`

A Strands plugin that gives an agent Airflow's tools.

Pass toolsets that implement
[`ToolProvider`](../index.html.md#airflow.providers.common.ai.tools.ToolProvider), such as `SQLToolset`
and `HookToolset`, optionally wrapped with `.filtered()`,
`.prefixed()` or `.renamed()` (a `.filtered()` function runs once, when this
is built, with `ctx.deps` set to `None`), or individual
[`AirflowTool`](../index.html.md#airflow.providers.common.ai.tools.AirflowTool) objects. The agent, its
model and its loop stay plain Strands.

```python
from strands import Agent

from airflow.providers.common.ai.tools.strands import AirflowTools
from airflow.providers.common.ai.toolsets import SQLToolset

warehouse = SQLToolset("warehouse", allowed_tables=["orders"])
agent = Agent(model=model, plugins=[AirflowTools(warehouse)])
```

Pass it in `plugins=`, not `tools=`: Strands ignores a plugin given as a tool, and
handing over only its `tools` leaves out the hook that ends the run on a failure.

Each tool keeps its source's name, description and argument schema, and every
result passes through Airflow's secret masker first. A failure the model can
correct, such as a query naming a missing column, reaches it as a Strands result
with `status="error"`, counted against the tool's retry limit once per model turn
and afresh each time the agent is given a new prompt; resuming from a checkpoint
keeps the count. A tool that is still failing once the limit is
used up, or a failure the model cannot fix, such as a hook raising, fails the agent
run, so the task fails and Airflow retries it. Strands on its own would hand that
failure to the model and carry on. Tools a toolset marks sequential, such as the
sandbox's, run one at a time in the order the model called them.

* **Parameters:**
  **sources** ([*airflow.providers.common.ai.tools.ToolSource*](../index.html.md#airflow.providers.common.ai.tools.ToolSource)) -- Toolsets and tools to add, in order.

#### *property* name *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### *property* tools *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[strands.types.tools.AgentTool]*
