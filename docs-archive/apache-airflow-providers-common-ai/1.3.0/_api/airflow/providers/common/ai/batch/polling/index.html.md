# airflow.providers.common.ai.batch.polling

The poll-until-terminal decision logic shared by the trigger and the operator's sync path.

Both loops do the same thing with different I/O primitives (`await
asyncio.to_thread(...)` vs a direct call, `asyncio.sleep` vs `time.sleep`).
The decision of *what to do* with each poll result lives here, once, so the
two cannot drift: the caller feeds in either a [`BatchState`](../base/index.html.md#airflow.providers.common.ai.batch.base.BatchState)
or the exception a poll raised, and gets back "keep polling" or a finished
event dict, plus whether the batch should be cancelled first.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.batch.polling.MAX_CONSECUTIVE_POLL_FAILURES *= 5*

### *class* airflow.providers.common.ai.batch.polling.PollOutcome

What the poll loop should do after one status check.

`event` is `None` while the batch is still running. Otherwise it is the
dict the trigger yields as its `TriggerEvent` payload (and the operator's
sync loop returns), with `status` in `success`/`failed`/`expired`/
`cancelled`/`timeout`/`error`. `cancel` says the caller should
cancel the batch before emitting the event (our own deadline passed with
`cancel_on_timeout=True`); the caller then reports the result of that
cancel through [`BatchPoller.finish_timeout()`](#airflow.providers.common.ai.batch.polling.BatchPoller.finish_timeout).

#### event *: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), Any] | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### cancel *: [bool](https://docs.python.org/3/builtins/functions.html#bool)* *= False*

### *class* airflow.providers.common.ai.batch.polling.BatchPoller(\*, batch_id, end_time, timeout, cancel_on_timeout)

Tracks consecutive failures and the wall-clock deadline across polls.

* **Parameters:**
  * **batch_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- The provider batch id, echoed into every event.
  * **end_time** ([*float*](https://docs.python.org/3/builtins/functions.html#float)) -- Wall-clock deadline in epoch seconds.
  * **timeout** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- The configured budget in seconds, for the timeout message.
  * **cancel_on_timeout** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Whether the deadline should cancel the batch.

#### batch_id

#### end_time

#### timeout

#### cancel_on_timeout

#### consecutive_failures *= 0*

#### *property* deadline_iso *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### on_state(state, \*, now)

Decide after a successful status check.

#### on_error(exc, \*, now)

Decide after a status check raised.

Persistent failures past the deadline are a real timeout and honor
`cancel_on_timeout`. Persistent failures inside the deadline give up
with `"error"` and leave the batch alone: its health is unknown, so
cancelling it would be presumptuous.

#### finish_timeout(\*, cancelled, cancel_error=None)

Build the final `timeout` event once the caller has (not) cancelled the batch.

The message names the budget, the deadline, and what happened to the
batch, so an on-call reader can tell "cancelled, a retry lands what finished"
from "still running and billing, a retry re-attaches".

### airflow.providers.common.ai.batch.polling.terminal_event(batch_id, state)

Reshape a terminal [`BatchState`](../base/index.html.md#airflow.providers.common.ai.batch.base.BatchState) into the shared event dict.
