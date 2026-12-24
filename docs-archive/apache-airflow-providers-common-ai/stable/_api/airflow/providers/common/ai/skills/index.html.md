# airflow.providers.common.ai.skills

[Agent Skills](https://agentskills.io) sources for Airflow, and the pydantic-ai capability that offers them.

`resolve_skills` and `GitSkills` do not depend on an agent framework. They resolve skill
*sources* -- a local directory or a `GitSkills` descriptor -- into local `SKILL.md`
directories, cloning Git repositories with a token taken from an Airflow connection. The
output is a list of directory paths, the interchange format every Agent Skills implementation
consumes (pydantic-ai-skills, LangChain DeepAgents, Strands), so the same Airflow credential
handling works across frameworks.

For pydantic-ai use [`AgentSkills`](#airflow.providers.common.ai.skills.AgentSkills), or the deprecated
[`AgentSkillsToolset`](../toolsets/skills/index.html.md#airflow.providers.common.ai.toolsets.skills.AgentSkillsToolset) binding. For other frameworks,
resolve the directories yourself:

```default
from airflow.providers.common.ai.skills import GitSkills, resolve_skills

with resolve_skills(["./skills", GitSkills(repo_url="https://...", conn_id="github")]) as dirs:
    # LangChain DeepAgents
    agent = create_deep_agent(model=..., skills=dirs)
    # ...or Strands, whose own AgentSkills plugin is not the capability above
    agent = Agent(plugins=[AgentSkills(skills=dirs)])
```

Resolution (connection lookup, clone) happens when `resolve_skills` is entered,
so run it inside the task, not at module import / DAG-parse time. The context
manager removes any cloned directories on exit.

## Attributes

## Classes

## Functions

## Module Contents

### *class* airflow.providers.common.ai.skills.GitSkills

Agent Skills cloned from a Git repository when resolved.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../stability.html.md#howto-stability).

* **Parameters:**
  * **repo_url** -- HTTPS or SSH URL of the repository to clone.
  * **conn_id** -- Airflow `git` connection used for credentials, resolved
    through the Git provider's `GitHook` (HTTPS token in the connection
    password, or an SSH key in the connection's extra). **Set this for private
    repositories.** Plain `http://` is rejected when `conn_id` is set so a
    credential is never sent in cleartext, and a `repo_url` with embedded
    credentials is rejected (use `conn_id` instead). When `conn_id` is
    `None` the clone is unauthenticated; as with any `git clone`, the
    worker's own git configuration (credential helpers, SSH agent) may still
    apply, so run workers without ambient git credentials if you need strict
    isolation.
  * **path** -- Sub-path inside the repository that holds the skill directories
    (e.g. `"skills"`). Defaults to the repository root.
  * **branch** -- Branch, tag, or ref to check out. Defaults to the
    repository's default branch.

> **Warning:**
> 
> Skill bundles can contain scripts an agent may run on the worker. Because
> the repository is fetched at run time, anyone who can modify it can
> introduce code that runs in your environment, outside DAG review. Point
> `repo_url` at a trusted repository and set `branch` to a tag, which moves less often than a
> branch but can still be moved by anyone who can push to the repository; a commit SHA cannot be pinned.

#### repo_url *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### conn_id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### path *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)* *= ''*

#### branch *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

### airflow.providers.common.ai.skills.SkillSource

### airflow.providers.common.ai.skills.resolve_skills(sources)

Resolve skill *sources* to local `SKILL.md` directories.

Yields a list of directory paths suitable for any Agent Skills loader
(pydantic-ai-skills, LangChain DeepAgents `skills=`, Strands' own
`AgentSkills(skills=...)` plugin). Cloned repositories are removed on exit, so use
the returned directories inside the `with` block.

### *class* airflow.providers.common.ai.skills.AgentSkills(sources, \*, include=None, exclude=None, exclude_resources=None, resources=True, scripts='worker', inherit_env=(), max_retries=None)

Bases: `pydantic_ai.capabilities.AbstractCapability`[`pydantic_ai.tools.AgentDepsT`]

Offer [Agent Skills](https://agentskills.io) from local directories and Git repositories to an agent.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../stability.html.md#howto-stability).

Builds on pydantic-ai-harness's `Skills` capability. The model sees each skill's name and
description and loads its instructions with `load_capability`, or with `load_skill` when its
`SKILL.md` resolves outside both the skill's directory and the worker's current directory
(harness 0.75+). Airflow adds what the harness does not: sourcing from [`GitSkills`](#airflow.providers.common.ai.skills.GitSkills) with
credentials from an Airflow connection, and two tools, `read_skill_resource` and
`run_skill_script`. Both refuse a skill until it is loaded.

Sources are resolved when a run starts, not when the Dag is parsed, and cloned repositories
are removed when the run ends. `${SKILL_DIR}/` and `${CLAUDE_SKILL_DIR}/` at the start of a
path given to either tool name the skill's own directory.

One instance can serve several runs at once if their run ids differ. Two runs with the same run id
overwrite each other's skill directories.

Inside an Airflow task, each agent run ends by publishing the skills it offered, and the skill tools
the agent called for each, to the skills XCom; see [Seeing which skills a run used](../../../../../../toolsets/skills.html.md#agent-skills-observability).

* **Parameters:**
  * **sources** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*SkillSource*](#airflow.providers.common.ai.skills.SkillSource) *]*) -- Skill library directories and [`GitSkills`](#airflow.providers.common.ai.skills.GitSkills) descriptors. A leading `~`
    in a directory is expanded. Each directory holds one sub-directory per skill. When two sources
    hold a skill of the same name, the one from the later source is used and a warning is emitted,
    unless their `SKILL.md` files are byte-identical: the harness then treats them as one skill
    and says nothing.
  * **include** ([*collections.abc.Collection*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Collection) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Names of the skills to offer; all others are left out. Cannot be combined with
    `exclude`.
  * **exclude** ([*collections.abc.Collection*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Collection) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Names of the skills to leave out. Cannot be combined with `include`.
  * **exclude_resources** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Glob patterns for files the two tools refuse, matched against a
    path relative to the skill or any one component of it, ignoring case. `__pycache__`, `*.pyc`, `*.pyo`,
    `.DS_Store` and `.git` are always excluded.
  * **resources** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Register `read_skill_resource`. Defaults to `True`.
  * **scripts** (*Literal* *[* *'worker'* *]*  *|* *None*) -- `"worker"` registers `run_skill_script`, which runs a script as a subprocess
    of the worker, with the worker's permissions and a 30 second timeout. A script that prints more
    than 50,000 bytes has its output cut off there, and is killed if it is still running. The call
    returns when the script exits; processes it left running in the background get 2 more seconds of
    output, then are killed with the script's process group. `None` registers no script tool. Defaults to `"worker"`.
    The timeout and the kills happen in the task process, so they hold only while it is alive.
    A script runs in its own session, so a signal sent to the task's process group does not
    reach it. On Airflow 3.0.4 or later,
    [`AgentOperator`](../operators/agent/index.html.md#airflow.providers.common.ai.operators.agent.AgentOperator) cancels the agent run
    when it is killed, which kills the running script's process group, provided the run
    unwinds before the grace period after SIGTERM ends. An `Agent` you run yourself in a
    `@task` function is not cancelled, and a task process that is killed with SIGKILL leaves
    a running script, and what it started, running with no parent and no time limit.
  * **inherit_env** ([*collections.abc.Collection*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Collection) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*) -- Names of worker environment variables a script receives besides `PATH`, `HOME`,
    `LANG`, `LC_ALL` and `LC_CTYPE`, which it always gets. The values are read on the worker
    when the script runs and are not stored in the Dag; a name the worker has not set is skipped, and
    its name is logged as a warning when the run starts. The ones a script most often needs are `TZ`,
    `TMPDIR`, `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`, `SSL_CERT_FILE`, `REQUESTS_CA_BUNDLE`,
    `PYTHONPATH` and `VIRTUAL_ENV`. What a script prints goes to the model and, when the agent is
    durable, to the journal, so a variable named here leaves the worker if the script prints it.
  * **max_retries** ([*int*](https://docs.python.org/3/builtins/functions.html#int) *|* *None*) -- Correction attempts the model gets per tool call. Defaults to the agent's.

#### id *= 'agent_skills'*

Optional identifier used to reference this capability within a run.

Must be unique within a run, not per instance: it identifies the capability across the
run - including the fresh instance a [for_run][pydantic_ai.capabilities.AbstractCapability.for_run]
override may return - rather than a specific object.

Required when defer_loading=True. If omitted for an always-on
capability, the run derives a local id from the class name.

#### *classmethod* get_serialization_name()

Return the name used for spec serialization (CamelCase class name by default).

Return None to opt out of spec-based construction.

#### *classmethod* combine(capabilities)

Combine capabilities that resolved to the same id into the one the run will use.

Two capabilities under one id name the same thing, so exactly one of them can be what
that id refers to. The default merges them field by field: a value only one of them
states is kept, and a value both state takes the later one.

That default needs no thought from most capabilities, because it follows from the id.
Declaring a default id *is* the statement that an agent has one of these, so a repeat is
one configuration stated twice and merging is what it meant. A capability that can
legitimately appear several times declares no default id instead -- and then this is
never reached, because the run tells anonymous capabilities apart itself, and an id the
*user* passed to such a capability is a name they chose, so passing it twice is reported as
a collision rather than merged.

Override it when composing takes more than merging fields: NativeOrLocalTool rebuilds its
native tool from the merged configuration, because that tool, not the capability, is what
reaches the provider.

Only reached *within* one layer: a capability supplied for a run overrides its agent-level
namesake outright rather than composing with it.

Args:
: capabilities: The two or more capabilities sharing an id, in application order.
  : All are instances of cls; a shared id across *different* classes is always
    rejected, since no one class can say how it composes.

Returns:
: The single capability the id refers to for this run.

#### get_toolset()

Return a toolset to register with the agent, or None.

#### *async* for_run(ctx)

Return the capability instance to use for this agent run.

Called once per run, before get_\*() re-extraction and before any hooks fire.
Override to return a fresh instance for per-run state isolation.
Under durable execution, worker processes re-derive this instance from the deserialized
run context, so all per-run state must be derivable from ctx.
Default: return self (shared across runs).

Return per-run instances here, but don't acquire resources (connections, processes,
temporary files): this runs before any run hook, so nothing releases them if the run fails
before it starts. Acquire them in before_run or wrap_run, and release them in wrap_run.

#### *async* before_model_request(ctx, request_context)

Keep the run's message list for the skills XCom and forget the loads that are now in it.

The ctx of `wrap_run` holds only an empty snapshot, so the live list is taken from every model
request. A history processor can replace the list, which is why each request overwrites it. The
request itself is left unchanged.

#### *async* after_tool_execute(ctx, \*, call, tool_def, args, result)

Record a successful `load_skill` so the file tools accept the skill before the load is in the messages.

#### *async* wrap_run(ctx, \*, handler)

Wrap the complete agent-run lifecycle.

handler() runs before_run, the run body with on_run_error recovery, and
after_run. Returning without calling handler() skips that lifecycle.

The result handler() returns for a
[compact_history()][pydantic_ai.agent.AbstractAgent.compact_history] run has an output of None,
whatever the agent's output_type: that run ends after its compaction step without a model response.

If handler() raises and this method catches the exception and returns a result instead,
the error is suppressed and the recovery result is used directly without after_run.

Note: if the caller cancels the run (e.g. by breaking out of an
iter() loop, or by raising GeneratorExit or KeyboardInterrupt in its async with block,
as closing a generator that owns the run does), this method receives an asyncio.CancelledError.
Implementations that hold resources should handle cleanup accordingly. Cancellation is
terminal: the hook may observe it and clean up, but cannot recover the run to success.

A realtime session is a run: handler() resolves when the session closes. ContextVars set
before calling it are ambient in instruction resolution, pumps, tool tasks, and the caller's
block. Downward ContextVar propagation is one-way; keep bidirectional per-run state on the
for_run copy's instance attributes. Suppression and result transformation apply at the
session's async with boundary, after the caller may have observed events in real time.
