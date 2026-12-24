# airflow.providers.common.ai.durable.openai_agents

Replay an OpenAI Agents SDK agent's completed model and tool calls when Airflow retries its task.

> **Note:**
> 
> Experimental; see [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

## Functions

## Module Contents

### *async* airflow.providers.common.ai.durable.openai_agents.run_durably(starting_agent, input, \*, run_config=None, tool_approval_timeout=None, on_tool_approval_timeout='fail', tool_approval_assigned_users=None, \*\*kwargs)

Run an agent like `Runner.run`, so that a retry of the task replays what already completed.

Each model call and each function tool call the run makes is recorded in the task's
durable journal as it completes. When the task fails and Airflow retries it, the agent
runs again from the start, and every call that asks what the previous attempt asked,
in the same order, returns the recorded result instead of calling the model or the tool
again. From the first call that differs, such as a model answer that changed, that call
and every call after it run live. Once the run succeeds what was recorded is deleted, so
clearing the task later starts the agent over.

```python
from agents import Agent

from airflow.providers.common.ai.durable.openai_agents import run_durably_sync
from airflow.providers.common.ai.tools.openai_agents import AirflowTools
from airflow.sdk import task


@task(retries=3)
def research(question: str) -> str:
    agent = Agent(name="analyst", model=model, tools=AirflowTools(warehouse))
    return run_durably_sync(agent, question).final_output
```

Recorded are the calls of every model given by name or in `run_config`, the model and
function tools of the starting agent and of the agents in its `handoffs` list, and an
agent used through `as_tool`, as one call. These run live on every attempt: tools
other than function tools (hosted tools such as web search, the tools of
`mcp_servers`, shell and computer tools), a function tool whose `needs_approval` is
a function, since the SDK checks its arguments only through its own invoker, the
function tools of an agent reached through `handoff()`, and its model too unless the
agent's `model` is a model name or not set, and streamed runs. A tool call that fails,
including one whose exception `failure_error_function` turns into text for the model,
is not recorded either, so a retry runs it again. Once a call has failed the run on two
attempts in a row, the next retry asks the model again from the request that chose it. A
failure the model could correct, which an `AirflowTools` tool answers with
`{"error": ...}`, is recorded, and still counts against the tool's retry limit when it
replays; a run that used that limit up asks the model again from its last request on a
retry. A replayed model call reports no usage, since it costs nothing.

A `session` makes every retry run live: the SDK adds the failed try's prompt to it
before the first model call, so that call no longer asks what it asked then.

A tool call that needs approval (`needs_approval`) is asked with the standard
provider's `request_input()`, which pauses the task in Required Actions. The answer
resumes the task, the run replays up to the call, and the call is approved, or rejected
with the reviewer's reason as its result. Steps are deleted only once a run ends without
a pending approval.

Outside a task there is no journal, and this is `Runner.run`.

* **Parameters:**
  * **starting_agent** (*agents.Agent* *[**Any* *]*) -- The agent to run.
  * **input** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* [*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[**agents.items.TResponseInputItem* *]*) -- The prompt, as for `Runner.run`.
  * **run_config** (*agents.RunConfig* *|* *None*) -- As for `Runner.run`.
  * **tool_approval_timeout** ([*datetime.timedelta*](https://docs.python.org/3/library/datetime.html#datetime.timedelta) *|* *None*) -- How long each approval request waits for a decision.
    `None` (default) waits indefinitely. Must be positive.
  * **on_tool_approval_timeout** (*Literal* *[* *'fail'* *,*  *'deny'* *]*) -- What a timed-out request does: `"fail"` (default)
    fails the task, `"deny"` rejects the call so the agent carries on without it, and
    needs a `tool_approval_timeout`. There is no approve-on-timeout.
  * **tool_approval_assigned_users** (*airflow.sdk.execution_time.hitl.HITLUser* *|* [*collections.abc.Iterable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Iterable) *[**airflow.sdk.execution_time.hitl.HITLUser* *]*  *|* *None*) -- Users allowed to decide, as `{"id": ..., "name": ...}`
    dicts. `None` (default) leaves it to anyone who can act on the task's Required Actions.
  * **kwargs** (*Any*) -- Passed to `Runner.run`, such as `max_turns` or `context`.
* **Raises:**
  * [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) -- When `previous_response_id`, `conversation_id` or
    `auto_previous_response_id` is passed: a replayed call never reaches the
    conversation OpenAI keeps for them. Also when `on_tool_approval_timeout` is
    unknown, or `"deny"` without a positive `tool_approval_timeout`.
  * [**TypeError**](https://docs.python.org/3/builtins/exceptions.html#TypeError) -- When `tool_approval_assigned_users` is not a user dict or an
    iterable of them.
  * [**UnsupportedToolDeferralError**](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.UnsupportedToolDeferralError) -- When the run stops for a tool call that needs
    approval and cannot pause for it: before Airflow 3.4 or without a standard provider
    that has `request_input()`, with a `session`, or for a call by an agent whose
    model is not recorded. The task fails without retrying.

### airflow.providers.common.ai.durable.openai_agents.run_durably_sync(starting_agent, input, \*, run_config=None, \*\*kwargs)

Run [`run_durably()`](#airflow.providers.common.ai.durable.openai_agents.run_durably) from synchronous code, such as a plain `@task`.

Like `Runner.run_sync`, it runs on the thread's event loop and leaves it open, so several
calls in one task can share a client: the SDK's own shared HTTP client, or one `AsyncOpenAI`.
That holds for calls from synchronous code; in async code, `await run_durably(...)`.
