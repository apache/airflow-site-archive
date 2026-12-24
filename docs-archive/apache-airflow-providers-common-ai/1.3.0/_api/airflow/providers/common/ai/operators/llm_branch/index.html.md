# airflow.providers.common.ai.operators.llm_branch

LLM-driven branching operator.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.operators.llm_branch.LLMBranchOperator(\*, branches=None, allow_multiple_branches=False, fail_on_reject=False, \*\*kwargs)

Bases: [`airflow.providers.common.ai.operators.llm.LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator), [`airflow.providers.standard.operators.branch.BranchMixIn`](https://airflow.apache.org/docs/apache-airflow-providers-standard/stable/_api/airflow/providers/standard/operators/branch/index.html#airflow.providers.standard.operators.branch.BranchMixIn)

Ask an LLM to choose which downstream task(s) to execute.

Downstream task IDs are discovered automatically from the DAG topology
and presented to the LLM as a constrained enum via pydantic-ai structured
output. No text parsing or manual validation is needed.

* **Parameters:**
  * **prompt** -- The prompt to send to the LLM.
  * **llm_conn_id** -- Connection ID for the LLM provider.
  * **model_id** -- Model identifier (e.g. `"openai:gpt-6.1-sol"`).
    Overrides the model stored in the connection's extra field.
  * **fallback_conn_ids** -- Connection IDs to fail over to, in order, when
    the primary provider is unavailable. Overrides the `fallback_conn_ids`
    set in the connection's extra field. `None` (default) reads the
    connection's own extra field; an explicit `[]` disables a chain
    configured there. See
    [`PydanticAIHook`](../../hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook)
    for how blank entries in the list are dropped.
  * **system_prompt** -- System-level instructions for the LLM agent.
  * **branches** ([*collections.abc.Mapping*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Mapping) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* [*airflow.providers.common.ai.policies.decision.BranchOption*](../../policies/decision/index.html.md#airflow.providers.common.ai.policies.decision.BranchOption) *|* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Optional mapping of downstream task ID to a `BranchOption`, or
    to a string as shorthand for its description. The description travels in the
    output schema next to the option, so the model reads "here is an option, here is
    what it means" rather than guessing from the task ID; `min_confidence` on an
    option, which is experimental, is a bar for that branch alone. A downstream task
    without an entry is presented by its ID alone and takes the policy's bar; some
    decision-model servers refuse an option without a description, so describe every
    branch when the connection is a decision model. A key that is not a downstream task
    ID fails the task before the model is called. Descriptions support Jinja templating.
  * **allow_multiple_branches** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- When `False` (default) the LLM returns a
    single task ID. When `True` the LLM may return one or more task IDs.
  * **decision_policy** -- Experimental. A
    [`DecisionPolicy`](../../policies/decision/index.html.md#airflow.providers.common.ai.policies.decision.DecisionPolicy):
    the confidence a pick needs for the operator to branch on it without a person
    (`min_confidence`) and what happens under it (`on_uncertain`: `"review"` or
    `"fail"`). Confidence comes from models that report one, such as a decision model;
    a text model reports none, which counts as uncertain, so swapping the connection does
    not silently switch off a control the author set.
    A branch's own `min_confidence` overrides the policy's for that pick; with
    `allow_multiple_branches` the strictest bar among the picked branches applies.
    `require_approval=True` still sends every pick to a person regardless.
    Default `None`: no gate.
  * **fail_on_reject** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- If `True`, a rejected review fails the task
    instead of skipping the downstream tasks. Generally discouraged,
    as for [`ApprovalOperator`](https://airflow.apache.org/docs/apache-airflow-providers-standard/stable/_api/airflow/providers/standard/operators/hitl/index.html#airflow.providers.standard.operators.hitl.ApprovalOperator).
    Only takes effect when a review is opened. Default `False`, unlike
    [`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).
  * **model_settings** -- Pydantic AI `ModelSettings` for the model call, such as
    `temperature` or `max_tokens`. See [`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).
  * **output_retries** -- How many times the model is asked again when its output
    fails validation. See [`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).

`usage_limits` is inherited from
[`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).

Human-in-the-Loop approval parameters are inherited from
[`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator)
(`require_approval`, `approval_timeout`, `on_approval_timeout`,
`allow_modifications`, `approval_notifiers`, `approval_assigned_users`,
`ignore_downstream_trigger_rules`).
The task pauses after the LLM chooses the branch(es) and only skips the
unselected downstream tasks once a reviewer approves. Rejecting the
review skips the direct downstream tasks except teardowns, matching
[`ApprovalOperator`](https://airflow.apache.org/docs/apache-airflow-providers-standard/stable/_api/airflow/providers/standard/operators/hitl/index.html#airflow.providers.standard.operators.hitl.ApprovalOperator);
set `fail_on_reject=True` to fail the task instead, or
`ignore_downstream_trigger_rules=True` to skip every downstream task
rather than only the direct ones. The review form
lists the valid downstream task IDs; with `allow_modifications=True`
the editable choice is rendered as a dropdown of those IDs (single-branch
mode) or a multi-select of them (`allow_multiple_branches=True`), and
the reviewed branch(es) are validated against the downstream task IDs
before branching.

#### inherits_from_skipmixin *= True*

Used to determine if an Operator is inherited from SkipMixin or its subclasses (e.g., BranchMixin).

#### template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('prompt', 'llm_conn_id', 'model_id', 'fallback_conn_ids', 'system_prompt', 'model_settings',...*

#### branches *= None*

#### allow_multiple_branches *= False*

#### build_agent()

Build the agent this task runs, whose output type is one of the downstream task IDs.

#### execute(context)

Derive when creating an operator.

The main method to execute the task. Context is the same dictionary used
as when rendering jinja templates.

Refer to get_template_context for more context.

#### execute_complete(context, generated_output, event, decision=None)

Resume after human review, validating the reviewed choice before branching.
