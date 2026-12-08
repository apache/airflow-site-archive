# airflow.providers.common.ai.operators.llm_batch

Operator for `@task.llm_batch`.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.operators.llm_batch.LLMBatchOperator(\*, requests, result_path, llm_conn_id, model_id=None, system_prompt='', output_type=str, max_tokens=1024, request_params=None, poll_interval=60, timeout=86400, deferrable=conf.getboolean('operators', 'default_deferrable', fallback=False), cancel_on_kill=True, cancel_on_timeout=True, fail_on_partial_error=False, on_stale_state='cancel_and_resubmit', on_orphaned_intent='resubmit', completion_window=\_DEFAULT_COMPLETION_WINDOW, \*\*kwargs)

Bases: [`airflow.providers.common.compat.sdk.BaseOperator`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.BaseOperator)

Submit prompts as a provider batch job and land results on object storage.

Routes to the OpenAI, Anthropic or Gemini batch API based on `model_id`'s
`"<provider>:<model>"` prefix (see
[`dispatch`](../../batch/dispatch/index.html.md#module-airflow.providers.common.ai.batch.dispatch)). Unlike
[`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator), results
never go to XCom: they are written as JSONL to `result_path`, and the
XCom value is a small manifest describing where to find them and how many
requests landed in each outcome bucket. See the operator guide for the
manifest and row schemas.

A retry (or a manual clear) computes the same identity key as the attempt
before it and re-attaches to that attempt's batch instead of submitting a
new one, as long as the input still matches. The recorded state is kept
after a successful landing too, so clearing a finished task re-lands the
same results at no cost. Only two outcomes clear the state so that the
next attempt submits fresh: a provider-side `failed` (input validation
failed, nothing was billed) and a cancellation that lost requests.

* **Parameters:**
  * **requests** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*airflow.providers.common.ai.batch.base.BatchRequest*](../../batch/base/index.html.md#airflow.providers.common.ai.batch.base.BatchRequest) *]*) -- The batch's inputs: a list of prompt strings, or a list
    of dicts with a `"prompt"` key and optional `model`,
    `system_prompt`, `max_tokens` and `params` overrides.
  * **result_path** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Directory URI (not a file path) where the JSONL
    results and internal state are written, e.g. `s3://bucket/prefix`.
    Templated, but must render to the same value on every attempt of a
    task instance; a retry looks for its recorded state there.
  * **llm_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Connection ID for the LLM provider. Must be a
    `pydanticai` connection today.
  * **model_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Model identifier as `"<provider>:<model>"` (e.g.
    `"openai:gpt-6.1-sol"`). Falls back to the connection's Model field, as
    `LLMOperator` does. A bare name takes the connection's Default
    Provider, and `openai-chat:` selects the OpenAI adapter, which runs the
    batch on the Responses API.
  * **system_prompt** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- System-level instructions applied to every request
    that does not set its own `system_prompt` override.
  * **output_type** ([*type*](https://docs.python.org/3/builtins/functions.html#type)) -- Expected output type. Default `str`. Set to a
    Pydantic `BaseModel` subclass (or another type `TypeAdapter`
    supports) for structured output; every result row is plain JSON.
  * **max_tokens** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Output token cap for requests that do not set their
    own. Sent as `max_tokens` to Anthropic and as
    `max_output_tokens` to OpenAI.
  * **request_params** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]*  *|* *None*) -- Extra parameters for every request
    (e.g. `{"temperature": 0.2}`); a request's own `params` wins on
    conflicting keys. The keys the operator manages (`model`, the
    messages, the token cap and the structured-output directive) cannot
    be overridden from here. OpenAI and Anthropic take sampling and provider-prefixed
    (`openai_*`, `anthropic_*`) keys as typed settings and merge every other
    key into the request body. Gemini accepts typed settings only.
    Templated: every string inside the dict is rendered, and Jinja hands back
    a string, so a numeric parameter written as a template needs
    `render_template_as_native_obj=True` on the Dag.
  * **poll_interval** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Seconds between status checks. Minimum 30.
  * **timeout** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Seconds to wait for the batch to reach a terminal state,
    measured from submission. Default 24 hours. When a retry re-attaches
    to a batch whose budget has already elapsed (`cancel_on_timeout=False`),
    it gets a fresh `timeout` measured from the retry. If
    `execution_timeout` is set below `timeout + poll_interval + 60`,
    Airflow's hard timeout preempts this graceful path and
    `cancel_on_timeout` never runs.
  * **deferrable** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Run in deferrable mode. Defaults to
    `[operators] default_deferrable`.
  * **cancel_on_kill** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Cancel the batch when the task is killed. In
    deferrable mode this runs from the trigger's `on_kill`, which only
    Airflow 3.3+ calls; there, clearing or marking a deferred task from
    the UI counts as a kill.
  * **cancel_on_timeout** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Cancel the batch when `timeout` is reached
    without a terminal state. When `False`, the task still fails, but
    the batch keeps running (and billing) and a later retry re-attaches
    to it.
  * **fail_on_partial_error** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Fail the task when any request errored on
    the provider side, failed output validation, expired, was cancelled,
    or is missing from the results. Default `False`: the task succeeds
    and the manifest's `counts` records each bucket. A batch in which
    every request failed still counts as partial.
  * **on_stale_state** (*Literal* *[* *'cancel_and_resubmit'* *,*  *'fail'* *]*) -- What to do when a recorded batch for this task
    instance no longer matches the current input (prompts, model,
    `output_type` schema, ...): `"cancel_and_resubmit"` (default)
    best-effort cancels the stale batch and submits a new one;
    `"fail"` raises instead.
  * **on_orphaned_intent** (*Literal* *[* *'resubmit'* *,*  *'fail'* *]*) -- What to do when a previous attempt recorded
    its intent to submit but no batch id, and the provider-side lookup
    finds no matching batch: `"resubmit"` (default) submits a new
    batch; `"fail"` raises instead. The built-in adapters offer no such
    lookup, so `"resubmit"` may pay twice if the original request did
    reach the provider.
  * **completion_window** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Completion window for an adapter that lets the caller choose
    one. Only `"24h"` is offered by the providers today, and the built-in adapters
    ignore it, warning when it is set to anything else.

#### template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('requests', 'result_path', 'system_prompt', 'model_id', 'llm_conn_id', 'request_params')*

#### requests

#### result_path

#### llm_conn_id

#### model_id *= None*

#### system_prompt *= ''*

#### output_type

#### max_tokens *= 1024*

#### request_params *= None*

#### poll_interval *= 60*

#### timeout *= 86400*

#### deferrable

#### cancel_on_kill *= True*

#### cancel_on_timeout *= True*

#### fail_on_partial_error *= False*

#### on_stale_state *= 'cancel_and_resubmit'*

#### on_orphaned_intent *= 'resubmit'*

#### completion_window *= '24h'*

#### batch_id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### batch_handle *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### execute(context)

Derive when creating an operator.

The main method to execute the task. Context is the same dictionary used
as when rendering jinja templates.

Refer to get_template_context for more context.

#### execute_complete(context, event)

Resume after the trigger fires.

This is a fresh operator instance (the deferred one released its
worker slot), so `batch_id` comes from `event`, not `self`.

#### on_kill()

Cancel the batch if the (non-deferred) task is killed.

Only fires while the worker process is alive. A killed *deferred*
task is cancelled by the trigger's own `on_kill` instead, which only
Airflow 3.3+ calls.
