# airflow.providers.common.ai.utils.coroutines

Run a coroutine to completion from synchronous code.

## Functions

## Module Contents

### airflow.providers.common.ai.utils.coroutines.run_coroutine_sync(coroutine)

Run `coroutine` to completion from synchronous code.

When no event loop is running in this thread the coroutine is driven with
[`asyncio.run()`](https://docs.python.org/3/library/asyncio-runner.html#asyncio.run). When one is (an async caller), it runs on a worker thread
with its own loop, so the caller's loop is never nested. Either way it sees the
caller's context variables.

### airflow.providers.common.ai.utils.coroutines.run_coroutine_on_thread_loop(coroutine)

Run `coroutine` to completion on this thread's event loop, and leave the loop open.

This is the loop `asyncio.get_event_loop()` returns, the one `Runner.run_sync` in the
OpenAI Agents SDK uses and keeps open between calls. An async client is tied to the loop
it first runs in, so the SDK's shared HTTP client, or one `AsyncOpenAI` given to several
runs, keeps working across calls only on that loop. An `asyncio.run()` between two
calls clears the thread's current loop; the next call puts the kept one back. Tasks the
call started and left unfinished are cancelled before it returns. When a loop is already
running in this thread, the coroutine runs as [`run_coroutine_sync()`](#airflow.providers.common.ai.utils.coroutines.run_coroutine_sync) runs it, on a
new loop each time.
