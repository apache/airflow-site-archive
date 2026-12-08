# airflow.providers.common.ai.utils.hitl_review

Shared data models, exceptions, and XCom key constants for HITL Review.

Used by both the API-server-side plugin (`plugins.hitl_review`) and the
worker-side operator mixin (`mixins.hitl_review`).  Depends only on
`pydantic` and the standard library.

**Storage**: all session state is persisted as XCom entries on the running
task instance.  See the *XCom key constants* below for the key naming scheme.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.utils.hitl_review.HumanActionType

These xcom keys are reserved for agentic operator with HITL feedback loop.

### airflow.providers.common.ai.utils.hitl_review.XCOM_AGENT_SESSION *= 'airflow_hitl_review_agent_session'*

Session metadata written by the **worker**.

Value: `{"status": "...", "iteration": N, "max_iterations": M,
"prompt": "...", "current_output": "..."}`.

### airflow.providers.common.ai.utils.hitl_review.XCOM_HUMAN_ACTION *= 'airflow_hitl_review_human_action'*

Human action command written by the **plugin**.

Value: `{"action": "approve"|"reject"|"changes_requested",
"feedback": "...", "iteration": N}`.

### airflow.providers.common.ai.utils.hitl_review.XCOM_AGENT_OUTPUT_PREFIX *= 'airflow_hitl_review_agent_output_'*

Per-iteration AI output (append-only, written by worker).

Actual key: `airflow_hitl_review_agent_output_1`, `_2`, ...
Value: `{"text": "...", "dag_id": "..."}` (see [`wrap_review_text()`](#airflow.providers.common.ai.utils.hitl_review.wrap_review_text)).

### airflow.providers.common.ai.utils.hitl_review.XCOM_HUMAN_FEEDBACK_PREFIX *= 'airflow_hitl_review_human_feedback_'*

Per-iteration human feedback (append-only, written by the plugin, and by the worker when it resumes).

Actual key: `airflow_hitl_review_human_feedback_1`, `_2`, ...
Value: `{"text": "...", "dag_id": "..."}` (see [`wrap_review_text()`](#airflow.providers.common.ai.utils.hitl_review.wrap_review_text)).

### airflow.providers.common.ai.utils.hitl_review.HITL_OPTION_APPROVE *= 'Approve'*

### airflow.providers.common.ai.utils.hitl_review.HITL_OPTION_REQUEST_CHANGES *= 'Request changes'*

### airflow.providers.common.ai.utils.hitl_review.HITL_OPTION_REJECT *= 'Reject'*

### airflow.providers.common.ai.utils.hitl_review.HITL_FEEDBACK_PARAM *= 'feedback'*

### airflow.providers.common.ai.utils.hitl_review.wrap_review_text(text, \*, dag_id)

Wrap an agent output or human feedback for its per-iteration XCom.

The plugin reads these XComs through the XCom backend, which may open a string that looks like a
reference to its storage (`XComObjectStorageBackend` does), and the text comes from the model or
the reviewer. Wrapped, the text is never such a string, and naming the Dag keeps the plugin from
showing another Dag's entry that a stored reference resolves to.

### airflow.providers.common.ai.utils.hitl_review.unwrap_review_text(value, \*, dag_id)

Return the text [`wrap_review_text()`](#airflow.providers.common.ai.utils.hitl_review.wrap_review_text) wrapped for `dag_id`, or `None` for any other value.

### *class* airflow.providers.common.ai.utils.hitl_review.SessionStatus

Bases: [`str`](https://docs.python.org/3/builtins/stdtypes.html#str), [`enum.Enum`](https://docs.python.org/3/library/enum.html#enum.Enum)

Lifecycle states of a HITL review session.

#### PENDING_REVIEW *= 'pending_review'*

#### CHANGES_REQUESTED *= 'changes_requested'*

#### APPROVED *= 'approved'*

#### REJECTED *= 'rejected'*

#### MAX_ITERATIONS_EXCEEDED *= 'max_iterations_exceeded'*

#### TIMEOUT_EXCEEDED *= 'timeout_exceeded'*

### *class* airflow.providers.common.ai.utils.hitl_review.ConversationEntry(/, \*\*data)

Bases: `pydantic.BaseModel`

Single turn in the feedback conversation.

#### role *: Literal['assistant', 'human']*

#### content *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### iteration *: [int](https://docs.python.org/3/builtins/functions.html#int)*

#### timestamp *: [datetime.datetime](https://docs.python.org/3/library/datetime.html#datetime.datetime)*

### *class* airflow.providers.common.ai.utils.hitl_review.AgentSessionData(/, \*\*data)

Bases: `pydantic.BaseModel`

Session metadata stored in the `airflow_hitl_review_agent_session` XCom.

Written by the **worker** only.

#### status *: [SessionStatus](#airflow.providers.common.ai.utils.hitl_review.SessionStatus)*

#### iteration *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 1*

#### max_iterations *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 5*

#### prompt *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)* *= ''*

#### current_output *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)* *= ''*

#### parked *: [bool](https://docs.python.org/3/builtins/functions.html#bool)* *= False*

`True` when the task waits for the reviewer in `awaiting_input` rather than polling XCom.

### *class* airflow.providers.common.ai.utils.hitl_review.HumanActionData(/, \*\*data)

Bases: `pydantic.BaseModel`

Human action payload stored in the `airflow_hitl_review_human_action` XCom.

Written by the **plugin** only. Invalid `action` values (e.g. typos like
"approved") fail validation at parse time instead of causing the worker to
loop indefinitely.

#### action *: [HumanActionType](#airflow.providers.common.ai.utils.hitl_review.HumanActionType)*

#### feedback *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)* *= ''*

#### iteration *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 1*

### *class* airflow.providers.common.ai.utils.hitl_review.HumanFeedbackRequest(/, \*\*data)

Bases: `pydantic.BaseModel`

Payload for the `POST .../feedback` endpoint.

#### feedback *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

### *class* airflow.providers.common.ai.utils.hitl_review.HITLReviewResponse(/, \*\*data)

Bases: `pydantic.BaseModel`

API response for a HITL review session (combined from multiple XCom entries).

#### dag_id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### run_id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### task_id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### status *: [SessionStatus](#airflow.providers.common.ai.utils.hitl_review.SessionStatus)*

#### iteration *: [int](https://docs.python.org/3/builtins/functions.html#int)*

#### max_iterations *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 5*

#### prompt *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### current_output *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### conversation *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[ConversationEntry](#airflow.providers.common.ai.utils.hitl_review.ConversationEntry)]* *= []*

#### task_completed *: [bool](https://docs.python.org/3/builtins/functions.html#bool)* *= False*

#### *static* from_xcom(dag_id, run_id, task_id, session, outputs, human_entries, \*, task_completed=False)

Combine a response from separate XCom values.
