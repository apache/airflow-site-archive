# airflow.providers.common.ai.triggers.llm_batch

Trigger that polls a `@task.llm_batch` batch until it reaches a terminal state.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.triggers.llm_batch.LLMBatchTrigger(\*, llm_conn_id, adapter, batch_id, poll_interval, end_time, cancel_on_kill, cancel_on_timeout, timeout=0, model_id=None, batch_handle=None)

Bases: [`airflow.triggers.base.BaseTrigger`](https://airflow.apache.org/docs/apache-airflow/stable/_api/airflow/triggers/base/index.html#airflow.triggers.base.BaseTrigger)

Poll a batch adapter until the batch reaches a terminal state.

Deliberately thin: this trigger only polls and, on kill or timeout,
cancels. It never downloads or validates results; that is
[`execute_complete()`](../../operators/llm_batch/index.html.md#airflow.providers.common.ai.operators.llm_batch.LLMBatchOperator.execute_complete)'s
job, back on the worker, so a 100k-row download never runs inside the
triggerer (a shared process serving many tasks).

* **Parameters:**
  * **llm_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Airflow connection ID, re-resolved into a live
    adapter via [`build_adapter()`](../../batch/dispatch/index.html.md#airflow.providers.common.ai.batch.dispatch.build_adapter)
    (adapters are not serializable, so only the connection id travels).
  * **adapter** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- The already-resolved adapter name (`"openai"` /
    `"anthropic"`), not the adapter class or instance.
  * **batch_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- The provider batch id to poll.
  * **poll_interval** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Seconds to sleep between polls.
  * **end_time** ([*float*](https://docs.python.org/3/builtins/functions.html#float)) -- Wall-clock deadline (`time.time()` epoch seconds).
    Wall-clock, not `time.monotonic()`, because this trigger is
    serialized to the metadata DB and may resume in a different
    triggerer process after a restart.
  * **timeout** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- The configured budget in seconds, used only to build the
    timeout message.
  * **model_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- The batch's `"<provider>:<model>"` id, which a pydantic-ai adapter needs
    to rebuild its model. `None` on a trigger serialized by an older version.
  * **batch_handle** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- The adapter's serialized state for the batch, recorded at submit time.
    `None` on a trigger serialized by an older version, and for adapters that need only
    `batch_id`.
  * **cancel_on_kill** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Cancel the batch from `on_kill` when the
    deferred task is killed. Only takes effect on Airflow 3.3+, which is
    the first version whose triggerer calls a trigger's `on_kill`.
  * **cancel_on_timeout** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Cancel the batch when `end_time` passes
    without the batch reaching a terminal state. When `False`, the
    task still fails with a `timeout` event, but the batch is left
    running (and billing) and a later retry re-attaches to it.

#### llm_conn_id

#### adapter

#### batch_id

#### poll_interval

#### end_time

#### timeout *= 0*

#### cancel_on_kill

#### cancel_on_timeout

#### model_id *= None*

#### batch_handle *= None*

#### serialize()

Serialize trigger arguments and class path.

#### *async* on_kill()

Cancel the batch when a user kills the deferred task.

Runs in the triggerer event loop on Airflow 3.3+ only; older versions
never call a trigger's `on_kill`, so a killed deferred task's batch
is not cancelled automatically there. Both the connection lookup and
the cancel call are blocking I/O, so both run off the event loop.

#### *async* run()

Poll the batch status and yield exactly one terminal event.
