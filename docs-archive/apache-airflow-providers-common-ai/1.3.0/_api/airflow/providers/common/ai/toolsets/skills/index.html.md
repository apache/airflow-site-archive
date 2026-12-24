# airflow.providers.common.ai.toolsets.skills

A pydantic-ai toolset that loads [Agent Skills](https://agentskills.io).

`AgentSkillsToolset` is a normal pydantic-ai `AbstractToolset`: it can be
passed to [`AgentOperator`](../../operators/agent/index.html.md#airflow.providers.common.ai.operators.agent.AgentOperator)
via `toolsets=` or used directly with a `pydantic_ai.Agent` anywhere the
Airflow connection backend is reachable (i.e. inside a worker/task runtime).

Skill sources are resolved lazily when the agent enters the toolset (run time,
on the worker), never at DAG-parse time, so a Git token resolved from an Airflow
connection is never baked into the serialized DAG. Cloned repositories are
removed when the toolset context exits.

## Attributes

## Classes

## Module Contents

### airflow.providers.common.ai.toolsets.skills.AbstractToolset

### *class* airflow.providers.common.ai.toolsets.skills.AgentSkillsToolset(sources, \*, exclude_tools=None, exclude_resources=None, max_retries=None)

Bases: `pydantic_ai.toolsets.abstract.AbstractToolset`

A pydantic-ai toolset that loads Agent Skills, with Git credentials from Airflow connections.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

> **Deprecated:**
> 
> Deprecated since version \`\`AgentSkillsToolset\`\`: wraps `SkillsToolset`, which `pydantic-ai-skills` 2.0 removed, so it
> needs `pydantic-ai-skills` below 2. Use
> [`AgentSkills`](../../skills/index.html.md#airflow.providers.common.ai.skills.AgentSkills) with
> `AgentOperator(capabilities=[...])` instead. This toolset will be removed in a future
> release, and the `pydantic-ai-skills` package it needs will then leave the `skills` extra.

Sources are local directory paths and/or
[`GitSkills`](../../skills/index.html.md#airflow.providers.common.ai.skills.GitSkills).

* **Parameters:**
  * **sources** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*airflow.providers.common.ai.skills.SkillSource*](../../skills/index.html.md#airflow.providers.common.ai.skills.SkillSource) *]*) -- Skill sources -- local directory paths and/or `GitSkills`.
  * **exclude_tools** ([*set*](https://docs.python.org/3/builtins/stdtypes.html#set) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Optional set of skill tool names to hide from the agent
    (e.g. `{"run_skill_script"}` to disable on-worker script execution).
  * **exclude_resources** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Optional glob patterns to exclude from resource
    discovery, added on top of the built-in defaults (`__pycache__`,
    `*.pyc`, `*.pyo`, `.DS_Store`, `.git`). A skill exposes every
    readable text file it contains as a resource; these patterns keep matched
    files out of the resource list and the `read_skill_resource` tool
    (e.g. `["*.env", "secrets/*"]`). Patterns match the full skill-relative
    path or any single path component. This hides files from resource
    discovery only -- it does not stop a skill's `run_skill_script` from
    reading them off disk, so pair it with `exclude_tools={"run_skill_script"}`
    when the files are genuinely sensitive. Requires `pydantic-ai-skills>=1.2.0`.
  * **max_retries** ([*int*](https://docs.python.org/3/builtins/functions.html#int) *|* *None*) -- How many times the model may correct failed calls to one skills tool,
    such as a resource name that does not exist, before the run fails; a successful call
    to that tool resets the count. `None` (the default) uses the agent's tool retry
    budget, its `retries`, as the provider's other toolsets do.

Requires the `skills` extra: `pip install "apache-airflow-providers-common-ai[skills]"`.

#### *property* id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)*

An ID for the toolset that is unique among all toolsets registered with the same agent.

If you're implementing a concrete implementation that users can instantiate more than once, you should let them optionally pass a custom ID to the constructor and return that here.

A toolset needs to have an ID in order to be used in a durable execution environment like Temporal, in which case the ID will be used to identify the toolset's activities within the workflow.

IDs wrapped in angle brackets ('<agent>' for an agent's own function toolset, '<output>' for
its output tools) name a role the framework fills on the user's behalf rather than a registered
toolset. Don't return one from your own toolset.

#### *async* for_run(ctx)

Return the toolset to use for this agent run.

Called once per run, before \_\_aenter_\_. Override this to return a fresh instance
for per-run state isolation. Default: return self (shared across runs).

#### *async* \_\_aenter_\_()

Enter the toolset context.

This is where you can set up network connections in a concrete implementation.

#### *async* \_\_aexit_\_(\*args)

Exit the toolset context.

This is where you can tear down network connections in a concrete implementation.

#### *async* get_tools(ctx)

The tools that are available in this toolset.

#### *async* call_tool(name, tool_args, ctx, tool)

Call a tool with the given arguments.

Args:
: name: The name of the tool to call.
  tool_args: The arguments to pass to the tool.
  ctx: The run context.
  tool: The tool definition returned by [get_tools][pydantic_ai.toolsets.AbstractToolset.get_tools] that was called.

#### *async* get_instructions(ctx)

Return instructions for how to use this toolset's tools.

Override this method to provide instructions that help the agent understand
how to use the tools in this toolset effectively.

Simple implementations can return a plain str; advanced implementations can return
[InstructionPart][pydantic_ai.messages.InstructionPart] objects to indicate whether
each instruction part is static or dynamic for caching purposes.

This is called before each model request. When the text can change during a
conversation, return an InstructionPart with on_change='append' from a toolset with an
[id][pydantic_ai.toolsets.AbstractToolset.id], so changes are appended to the history
instead of rewriting the cached instruction prefix. See
[appending instruction changes](../agent.md#appending-instruction-changes).
Build the text only from state you control; see [keep untrusted text out of instructions](../agent.md#untrusted-instruction-text).

Args:
: ctx: The run context for this agent run.

Returns:
: Instruction string, InstructionPart, list of either, or None.
  Plain str values are treated as dynamic instructions by default.
