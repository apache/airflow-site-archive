# airflow.providers.common.ai.operators.agent

Operator for running pydantic-ai agents with tools and multi-turn reasoning.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.operators.agent.HITLReviewLink

Bases: [`airflow.providers.common.compat.sdk.BaseOperatorLink`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.BaseOperatorLink)

Link that opens the live chat window for a running feedback session.

The URL is constructed directly from the task instance key so that the
link is available immediately - even while the task is still running -
without waiting for an XCom value to be committed.

#### name *= 'HITL Review'*

Name of the link. This will be the button name on the task UI.

#### get_link(operator, \*, ti_key)

Link to external system.

* **Parameters:**
  * **operator** ([*airflow.providers.common.compat.sdk.BaseOperator*](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.BaseOperator)) -- The Airflow operator object this link is associated to.
  * **ti_key** (*airflow.providers.common.compat.sdk.TaskInstanceKey*) -- TaskInstance ID to return link for.
* **Returns:**
  link to external system
* **Return type:**
  [str](https://docs.python.org/3/builtins/stdtypes.html#str)

### *class* airflow.providers.common.ai.operators.agent.AgentOperator(\*, prompt, llm_conn_id, model_id=None, fallback_conn_ids=None, system_prompt='', output_type=str, toolsets=None, capabilities=None, enable_tool_logging=True, agent_params=None, usage_limits=None, durable=None, cache_prompt=True, message_history=None, emit_message_history=None, enable_hitl_review=False, max_hitl_iterations=5, hitl_timeout=None, hitl_poll_interval=10.0, hitl_assigned_users=None, fail_on_reject=True, ignore_downstream_trigger_rules=False, serialize_output=False, tool_approval_timeout=None, on_tool_approval_timeout='fail', tool_approval_assigned_users=None, \*\*kwargs)

Bases: [`airflow.providers.common.ai.mixins.cancellable_run.CancellableAgentRunMixin`](../../mixins/cancellable_run/index.html.md#airflow.providers.common.ai.mixins.cancellable_run.CancellableAgentRunMixin), [`airflow.providers.common.compat.sdk.BaseOperator`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.BaseOperator), [`airflow.providers.common.ai.mixins.hitl_review.HITLReviewMixin`](../../mixins/hitl_review/index.html.md#airflow.providers.common.ai.mixins.hitl_review.HITLReviewMixin), [`airflow.providers.common.ai.mixins.usage_budget.UsageBudgetMixin`](../../mixins/usage_budget/index.html.md#airflow.providers.common.ai.mixins.usage_budget.UsageBudgetMixin), [`airflow.providers.common.compat.sdk.SkipMixin`](https://airflow.apache.org/docs/apache-airflow-providers-standard/stable/_api/airflow/providers/standard/utils/skipmixin/index.html#airflow.providers.standard.utils.skipmixin.SkipMixin)

Run a pydantic-ai Agent with tools and multi-turn reasoning.

Provide `llm_conn_id` and optional `toolsets` to let the operator build
and run the agent. The agent reasons about the prompt, calls tools in a
multi-turn loop, and returns a final answer.

Alongside the returned agent output, the run's `run_id` and token `usage`
are pushed to XCom under the `run_id` and `usage` keys, so a downstream
task can reference the run and its cost. `usage` is this attempt's own
usage, not the cross-attempt cumulative total described under
`usage_limits` below; it is pushed on a failed attempt too, so a
downstream `all_done` task or failure callback can read what the last
attempt spent -- XCom is cleared at the start of every attempt, so only
the most recent attempt's value survives, not each historical attempt's.
The `run_id` also ties the task to its GenAI trace (see the provider's
observability docs). With `enable_hitl_review`, these reflect the
initial model run, not the human-feedback regenerations.

* **Parameters:**
  * **prompt** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- The prompt to send to the agent.
  * **llm_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Connection ID for the LLM provider.
  * **model_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Model identifier (e.g. `"openai:gpt-6.1-sol"`).
    Overrides the model stored in the connection's extra field.
  * **fallback_conn_ids** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Connection IDs to fail over to, in order, when
    the primary provider is unavailable. Overrides the `fallback_conn_ids`
    set in the connection's extra field. `None` (default) reads the
    connection's own extra field; an explicit `[]` disables a chain
    configured there. See
    [`PydanticAIHook`](../../hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook)
    for how blank entries in the list are dropped.
  * **system_prompt** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- System-level instructions for the agent.
  * **output_type** (*pydantic_ai.output.OutputSpec* *[**Any* *]*  *|* [*types.UnionType*](https://docs.python.org/3/library/types.html#types.UnionType)) -- Expected output type. Default `str`. A single type
    (`str`, `int`, `list[str]`, a Pydantic `BaseModel` subclass) or a
    union (`A | B`). A list of types (`[str, int]`) is also accepted and treated
    as alternatives (a union). pydantic-ai output markers (`ToolOutput(...)`,
    `NativeOutput(...)`) and output functions are also accepted.
    For a `BaseModel` subclass, the model instance is
    returned to XCom unchanged so downstream tasks can type-hint it
    directly, except inside a list of types, where it is returned as a `dict`
    because the worker registers only the classes it finds in a single type or a union.
    The class must be defined at module scope -- nested classes
    cannot be deserialized from XCom.
  * **toolsets** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[**pydantic_ai.toolsets.abstract.AbstractToolset* *]*  *|* *None*) -- List of pydantic-ai toolsets the agent can use
    (e.g. `SQLToolset`, `HookToolset`). The connection IDs of
    `SQLToolset`, `MCPToolset` and `HookToolset` (its hook's
    `conn_name_attr`) are templated, e.g.
    `SQLToolset(db_conn_id="warehouse_{{ var.value.environment }}")` per
    environment, or `"tenant_{{ task.op_kwargs.customer }}"` per map index of
    a mapped `@task.agent`, and so is `SandboxToolset.attach_to`, which is
    how `SandboxToolset(attach_to="{{ ti.xcom_pull('provision') }}")`
    receives the sandbox an upstream task created. Each task instance renders
    its own copy and logs the rendered toolset id; the toolset object in the
    Dag file is not modified. `SQLToolset.hook_params` is templated the same
    way and is part of that toolset's id. Derive the connection ID and
    `hook_params` from values the Dag controls rather than `params` or
    `dag_run.conf`, which whoever triggers the Dag controls.
  * **capabilities** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[**pydantic_ai.capabilities.AgentCapability* *[**Any* *]* *]*  *|* *None*) -- pydantic-ai capabilities for the agent, e.g.
    `[Thinking(effort="high"), WebSearch()]`. A capability bundles tools,
    instructions, model settings and lifecycle hooks; pydantic-ai wraps their
    hooks in list order, first outermost, unless a capability declares its
    own position. A `Toolset` capability holding one of the
    toolsets above has its connection IDs templated the same way as
    `toolsets=`. Capabilities passed here are not stored in the serialized
    Dag (the worker builds them from the Dag file), except on a mapped task,
    where they are stored as their repr. Passing `capabilities` inside
    `agent_params` still works, but stores each capability's repr
    in the serialized Dag, and cannot be combined with this argument (the
    task fails when it runs).
  * **enable_tool_logging** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- When `True` (default), the operator appends a
    `ToolLoggingCapability`, whose `get_wrapper_toolset` wraps the agent's
    assembled function toolset so that tool calls are logged
    with timing at INFO level and arguments at DEBUG level. If `capabilities`
    already holds a `ToolLoggingCapability`, the operator adds none and that
    one's `logger` is used. Logging includes
    tools supplied through `toolsets=`, `agent_params["tools"]`, and
    capabilities, but not output tools, provider-native tools that run
    server-side, or tools another capability adds through its own wrapper
    (code mode's `run_code`, ToolSearch's `search_tools`). Set to
    `False` to disable.
  * **agent_params** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]*  *|* *None*) -- Additional keyword arguments passed to the pydantic-ai
    `Agent` constructor (e.g. `retries`, `model_settings`).
  * **usage_limits** (*pydantic_ai.usage.UsageLimits* *|* [*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]*  *|* *None*) -- 

    Optional pydantic-ai
    `UsageLimits` enforced on every agent run
    (initial run, durable replay, and HITL regeneration), or a dict of the
    same fields (e.g.
    `{"cost_limit": "{{ params.budget }}", "request_limit": 5}`). The dict
    form is templated: each value is rendered by Jinja like any other
    `template_fields` entry, then coerced to that field's type (`Decimal`,
    `int`, or `bool`). A value that cannot be coerced -- a Variable
    that exists but is empty renders to `""`, a typo renders to a
    non-numeric string -- fails the task with a `ValueError` naming the
    field and the rendered value, instead of silently disabling the
    limit. A `UsageLimits` instance passed directly is used as-is and
    is not templated or validated. `None` (default) sets no token, cost,
    or tool-call limits, but pydantic-ai still caps each run at its default
    `request_limit` of `50` requests.

    A dict that omits `request_limit` gets the same default of `50`
    requests -- pass `"request_limit": None` explicitly for no request
    cap.

    On Airflow >= 3.3, this counts usage across every attempt combined
    -- initial run, retries, and HITL regenerations all add to one
    running total instead of resetting each attempt. Scale each limit
    by `retries + 1`, or set `usage_limits=None`, to keep the old
    per-attempt headroom. On Airflow < 3.3, or when `usage_limits` is
    `None`, each attempt is checked and counted on its own, unchanged.
    See [Single prompts: LLMOperator and @task.llm](../../../../../../../operators/llm.html.md#howto-operator-llm) for the full caveats, and
    [the cross-attempt usage budget](../../../../../../../operators/agent.html.md#agent-usage-budget) for how
    it is persisted, reset, and how `durable` replay and HITL
    regeneration interact with it.
  * **durable** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool) *|* *None*) -- Whether a retry replays what earlier attempts completed instead of
    running it again. `None` (default) turns it on on Airflow 3.3+ for a task that
    can retry (`retries` above 0, or from Airflow 3.4 a `retry_policy`), and off for
    any other task. It also turns it off, with the reason in the task log, where it cannot
    apply: a `SandboxToolset`, an `MCPToolset` without an `id`, a toolset without an
    `id` inside a combined or wrapper capability or built by a `Toolset` capability, a
    capability pydantic-ai refuses to run durably (`Capability(toolsets=...)` with a
    toolset without an `id` among them), a `ModelFallback` or a capability that selects
    the model for each request (`SelectModel`), or a context with no task state store; and
    it leaves the journal to an `AirflowDurability` capability passed in `capabilities`.
    If the Dag changed between attempts so that the default now turns it off, and an
    earlier attempt started an agent run, the task fails instead of running the agent live,
    since its journal may hold steps, such as tool calls, that a live run would repeat; pass
    `durable=False`, or delete the task instance's task state.
    `True` turns it on wherever the task runs. It refuses the first three when the Dag
    loads; a capability pydantic-ai refuses fails the task when it runs;
    `False` turns it off ([Turn it off](../../../../../../../durable_execution.html.md#durable-opt-out)). When on, the operator attaches
    `AirflowDurability`, which
    records each step the agent completes -- model responses, tool calls from
    any toolset or capability, tool discovery, and other capabilities'
    `@durable_operation` methods -- in a journal kept for the task instance.
    On retry the agent runs again from the start and the steps the previous
    attempt completed are replayed from the journal instead of running again.
    Each step is replayed only if it matches what the previous attempt did at
    the same point: if the prompt, model, settings, tools, tool arguments or
    message history changed, that step and every step after it run live (with
    a warning). A replayed step adds nothing to the usage
    counted against `usage_limits` or reported in the `usage` XCom -- not
    its request, tokens, cost, or tool calls -- so every attempt counts only
    the model and tool calls it actually makes. Clearing a finished task
    instance starts a fresh budget; whether its rerun replays from the journal
    depends on the Airflow version and how the task was cleared
    ([Clearing a task](../../../../../../../durable_execution.html.md#durable-clear)). The agent's `run_id` (and its
    `conversation_id`, when there is no message history) stays the first
    attempt's on every retry.
    On Airflow >= 3.3 the journal is kept in the AIP-103 task state store, so
    no extra configuration is needed. On older Airflow versions it is persisted to
    ObjectStorage and requires `[common.ai] durable_cache_path` to be set.
    A pydantic-ai `MCPToolset` needs a unique `id`, and so do capabilities
    with `@durable_operation` methods. A `FunctionToolset` or a function that
    builds a toolset, passed in `toolsets` or `agent_params["toolsets"]`, needs
    none, and neither does a `FunctionToolset` held directly by a `Toolset`
    capability ([Toolset ids](../../../../../../../durable_execution.html.md#durable-toolset-ids)). A tool with the metadata
    `{"airflow": False}` runs again on every attempt instead of replaying
    ([Run a tool on every attempt](../../../../../../../durable_execution.html.md#durable-tool-opt-out)).
    `durable=True` cannot be combined with a `SandboxToolset` (raises), attached or
    not: a replayed tool result describes a workspace state the replay did
    not reproduce, and the first call that misses the cache runs against
    whatever the sandbox holds now. With a pydantic-ai-harness `CodeMode`
    capability, a retry runs each `run_code` snippet again and replays the
    tool calls it makes; `CodeMode`'s `eager` and `speculate` options are
    off while the run is durable. With `enable_hitl_review`, every review round
    goes into the journal too; see [With durable execution](../../../../../../../hitl_review.html.md#hitl-review-durable).
  * **cache_prompt** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- When `True` (default), asks the provider to cache the
    tool definitions, system prompt and conversation so far, so the next
    request in the run -- and a mapped task's other instances within the
    cache lifetime -- reads them back at a fraction of the input price instead
    of paying for them again. Turns on prompt caching for Anthropic models and
    for Bedrock and OpenRouter models that support it; a no-op for OpenAI and
    Gemini, which cache long prompts on their own. A provider's own cache
    settings in `agent_params["model_settings"]` or a spec file take
    precedence: setting any `anthropic_cache*` key leaves Anthropic caching
    entirely to you, and a `CachePoint` in the prompt or message history
    leaves all of it to you. Set `False` where a cache write is rarely read
    back, such as a single long request that is not mapped. See
    [Prompt caching](../../../../../../../operators/agent.html.md#agent-prompt-caching) for when caching costs more than it saves.
  * **message_history** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[**pydantic_ai.messages.ModelMessage* *]*  *|* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* [*bytes*](https://docs.python.org/3/builtins/stdtypes.html#bytes) *|* *None*) -- Prior conversation to seed the run with, for
    multi-turn sessions that span task runs. Accepts a `list` of
    pydantic-ai `ModelMessage` objects, or their JSON form as `str` /
    `bytes` -- e.g.
    `"{{ ti.xcom_pull(task_ids='ask', key='message_history', default='[]') }}"`
    (pass `default='[]'` so the first run, with no XCom yet, starts a fresh
    session instead of failing to parse the string `"None"`). `None`
    (default) is a single-turn run -- no behavior change. When set (an empty
    `[]` / `""` starts a fresh session), the full transcript after the run
    -- `result.all_messages()` -- is pushed to XCom under the key
    `message_history` so the next run can resume. Persisting that transcript
    under a session key (e.g. in object storage) is the DAG's responsibility.
    The transcript is cumulative and grows each turn; for long sessions use an
    object-storage XCom backend or trim old turns. With `enable_hitl_review`,
    the transcript is pushed once the reviewer approves, and includes each
    feedback turn and the answers to it.
  * **emit_message_history** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool) *|* *None*) -- Push the post-run transcript to XCom under the key
    `message_history`. Defaults to `True` when `message_history` is set and `False`
    otherwise. Set `True` to record a single-turn run without seeding it, or `False`
    to keep a seeded run from pushing it. With `enable_hitl_review`, the transcript
    of the approved output is pushed, and nothing is pushed when the review ends
    without an approval.

**HITL Review parameters** (requires the `hitl_review` plugin):

* **Parameters:**
  * **enable_hitl_review** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- When `True`, the operator enters an
    iterative review loop after the first generation.  A human reviewer
    can approve, reject, or request changes via the plugin's REST API
    at `/hitl-review` or through the **HITL Review** extra link
    on the task instance.  On Airflow 3.3+ the task waits for each
    answer in the `awaiting_input` state, holding no worker slot, and
    each round runs in a new worker process.  Default `False`. Cannot be combined with a
    `SandboxToolset` that provisions its own sandbox (raises):
    regeneration after feedback is a second run, which would start from an
    empty sandbox while its history describes the first run's files. A
    `SandboxToolset` attached to a sandbox another task owns
    (`attach_to`) is fine, since both runs find the same files, as long
    as the reviewer answers inside that sandbox's lifetime: the wait spends
    the provisioning backend's `sandbox_timeout`.
  * **max_hitl_iterations** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Maximum outputs shown to the reviewer (1 =
    initial output). When the reviewer requests changes at
    iteration >= this limit, the task fails with `HITLMaxIterationsError`
    without calling the LLM. E.g. 5 allows changes at iterations 1-4.
    Default `5`.
  * **hitl_timeout** ([*datetime.timedelta*](https://docs.python.org/3/library/datetime.html#datetime.timedelta) *|* *None*) -- Maximum wall-clock time to wait for
    all review rounds combined.  `None` means no wall-clock timeout;
    the review still ends on a terminal action (approve or reject),
    `max_hitl_iterations`, or, on Airflow before 3.3, when polling the
    human action XCom fails too many times in a row.
  * **hitl_poll_interval** ([*float*](https://docs.python.org/3/builtins/functions.html#float)) -- Seconds between XCom polls
    while waiting for a human response on Airflow before 3.3; not used
    on Airflow 3.3+, where the task parks instead.  Default `10`.
  * **hitl_assigned_users** (*airflow.sdk.execution_time.hitl.HITLUser* *|* [*collections.abc.Iterable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Iterable) *[**airflow.sdk.execution_time.hitl.HITLUser* *]*  *|* *None*) -- Users allowed to answer the review, as
    `{"id": ..., "name": ...}` dicts where `id` is the auth manager's
    user id.  `None` (default) lets any user with the permission respond.
    On Airflow 3.3 the list is fixed when the review is first created; on
    3.4+ a cleared or retried task replaces it.  Needs Airflow 3.3+.
  * **fail_on_reject** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- If `False`, a rejected review skips the direct
    downstream tasks except teardowns and the task succeeds, as
    [`ApprovalOperator`](https://airflow.apache.org/docs/apache-airflow-providers-standard/stable/_api/airflow/providers/standard/operators/hitl/index.html#airflow.providers.standard.operators.hitl.ApprovalOperator)
    does.  Only takes effect with `enable_hitl_review`.  Default `True`:
    a rejection fails the task.
  * **ignore_downstream_trigger_rules** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- If `True`, a rejected review that
    does not fail the task skips every downstream task except teardowns
    rather than only the direct ones.  Only takes effect with
    `enable_hitl_review`.  Default `False`.

**Per-tool approval** (Airflow 3.3+):

Mark the tools a human must approve with pydantic-ai's own API --
`toolset.approval_required(...)`, or `requires_approval=True` on a function
tool -- and the task pauses before running them. The pending calls, with their
arguments, appear on the **Required Actions** page; the task waits in the
`awaiting_input` state without holding a worker slot. On **Approve** the calls
run and the agent carries on. On **Reject** the agent is told the call was denied
(with the reviewer's reason, when given) and carries on without it. On Airflow
3.4+, each later step that calls a marked tool pauses again; on Airflow 3.3 a task
instance asks at most once per Dag run, across retries and clears, and a second
request fails the task. `usage_limits` applies to every side of every pause.
With `durable`, the answer is recorded in the journal and the resumed run replays
up to it, so a retry neither asks again nor runs an approved call twice.
Not available together with `enable_hitl_review`, a `CodeMode`
capability, or a `SandboxToolset`
that provisions its own sandbox; there, a tool that requires approval fails
the task as before, except one called from inside `CodeMode`'s `run_code`,
which does not run and is reported back to the model. A `SandboxToolset` attached to a
sandbox another task owns is fine: the sandbox outlives the pause.

* **Parameters:**
  * **tool_approval_timeout** ([*datetime.timedelta*](https://docs.python.org/3/library/datetime.html#datetime.timedelta) *|* *None*) -- How long the pause waits for a decision.
    `None` (default) waits indefinitely. Must be positive.
  * **on_tool_approval_timeout** (*Literal* *[* *'fail'* *,*  *'deny'* *]*) -- What a timed-out pause does: `"fail"`
    (default) fails the task, `"deny"` rejects the pending calls so the agent
    carries on without them, and needs a `tool_approval_timeout`. There is no
    approve-on-timeout.
  * **tool_approval_assigned_users** (*airflow.sdk.execution_time.hitl.HITLUser* *|* [*collections.abc.Iterable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Iterable) *[**airflow.sdk.execution_time.hitl.HITLUser* *]*  *|* *None*) -- Users allowed to decide. `None` (default)
    leaves it to anyone who can act on the task's Required Actions.
  * **serialize_output** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- If `True`, an output that is itself a Pydantic `BaseModel` is
    dumped with `model_dump()` before being pushed to XCom, so `date` and `Decimal`
    fields keep their types. Default `False`: a model whose class the worker registers from
    `output_type` flows through XCom unchanged. Some outputs are pushed as dicts either way;
    see [When a model arrives as a dict](../../../../../../../structured_output.html.md#structured-output-dict-shape).

#### deserialization_allowed_class_fields *: ClassVar[[tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), ...]]* *= ('output_type',)*

#### template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('prompt', 'llm_conn_id', 'model_id', 'fallback_conn_ids', 'system_prompt', 'agent_params',...*

#### operator_extra_links

#### prompt

#### llm_conn_id

#### model_id *= None*

#### fallback_conn_ids *= None*

#### system_prompt *= ''*

#### output_type

#### serialize_output *= False*

#### toolsets *= None*

#### enable_tool_logging *= True*

#### agent_params

#### capabilities *= None*

#### usage_limits *= None*

#### message_history *= None*

#### emit_message_history

#### durable *= None*

#### cache_prompt *= True*

#### enable_hitl_review *= False*

#### max_hitl_iterations *= 5*

#### hitl_timeout *= None*

#### hitl_poll_interval *= 10.0*

#### hitl_assigned_users *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[airflow.sdk.execution_time.hitl.HITLUser]*

#### fail_on_reject *= True*

#### ignore_downstream_trigger_rules *= False*

#### tool_approval_timeout *= None*

#### on_tool_approval_timeout *= 'fail'*

#### tool_approval_assigned_users

#### *property* llm_hook *: [airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook](../../hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook)*

Return PydanticAIHook for the configured LLM connection.

#### build_agent()

Build the pydantic-ai Agent this task runs, from the operator's config.

An eval or test can call this on a task from a Dag (for example
`dag.get_task("triage").build_agent()`) to run the same agent as `execute`, with
the same connection, instructions, toolsets and capabilities. Each call builds a new
agent. A subclass that changes how the agent is built should override
`_build_agent`, which both this and `execute` call.

Template fields are only rendered during a task run, so outside one every template
field (`system_prompt`, `llm_conn_id`, `model_id` and the rest) is used as
written. Only `execute` acts on tool approval, so outside a task, a run that calls a
tool requiring approval ends with a `DeferredToolRequests` as its output instead of
an answer.

#### execute(context)

Derive when creating an operator.

The main method to execute the task. Context is the same dictionary used
as when rendering jinja templates.

Refer to get_template_context for more context.

#### resume_after_tool_approval(context, tool_call_ids, usage, transcript_sha256, toolset_ids, event, attempt_usage=None, pause_number=1)

Continue a run paused by `_pause_for_tool_approval()` with the reviewer's decision.

#### resume_after_durable_tool_approval(context, step, calls, toolset_ids, usage, attempt_usage, event, pause_number)

Continue a durable run that paused for tool approval, with the reviewer's decision.

The answer joins the run's earlier ones in the task state store, for approval step
`step` and the calls in `calls` (tool names and argument fingerprints). The task
then runs again from `execute`, under the task's journal: every step before the pause
replays, and the approval step, which the pause left unrecorded, gets the answer.

#### dump_review_state(message_history)

Save the conversation, and what the task returns if the output under review is approved.

#### load_review_state(context, state)

Restore the conversation and the usage budget before regenerating in the resumed task.

#### complete_hitl_review(context, approved_output, \*, state)

Return the approved output as the agent returned it; `approved_output` is only its display text.

#### resume_hitl_review(context, iteration, deadline, state_sha256, event)

Continue a review parked by `run_hitl_review()` with the reviewer's answer.

Approving returns [`complete_hitl_review()`](#airflow.providers.common.ai.operators.agent.AgentOperator.complete_hitl_review); requesting changes regenerates and parks
the task again for the next round.

* **Raises:**
  * **HITLRejectException** -- When the reviewer rejects the output.
  * [**HITLMaxIterationsError**](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.HITLMaxIterationsError) -- When changes are requested on the last allowed iteration.
  * **HITLTimeoutError** -- When `hitl_timeout` elapsed before the reviewer answered.
  * **HITLTriggerEventError** -- When the resume event reports another error.

#### regenerate_with_feedback(\*, feedback, message_history)

Re-run the agent with *feedback* appended to the conversation history.

Shares the cross-run `RunUsage` with the run that produced the output being
reviewed -- so a `usage_limits` cap bounds the initial run plus every
regeneration combined -- only when `usage_limits` is set. With
`usage_limits=None`, each regeneration starts from a fresh `RunUsage()`,
matching the behaviour before the cross-attempt budget existed: nothing shares
usage. This applies on every Airflow version; only the *cross-attempt*
persistence of a shared, budget-tracked `RunUsage` (via the task state store)
is gated on >= 3.3, in `execute()`.
