<a id="howto-tool-approval"></a>

# Approve an agent's tool calls

> **See also:**
> 
> To approve, edit or reject an LLM operator's output instead, see [Approval gates for LLM operators](approval_gates.html.md);
> to review an agent's final answer over several rounds, see [Human-in-the-loop (HITL) review for agents](hitl_review.html.md).

An agent that can only read is easy to trust. The moment one of its tools does
something you cannot undo -- refunds an order, sends an email, writes to a
production table -- you want a person to see the call before it runs, without
giving up the agent's freedom to look things up on its own.

Mark those tools with pydantic-ai's approval API. `AgentOperator` and
`@task.agent` then pause the task in front of a marked call and ask on the
**Required Actions** page:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_agent_tool_approval.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_agent_tool_approval.py):

```python
def lookup_order(order_id: int) -> str:
    """Look up an order."""
    return f"order {order_id}: $42, carrier marked it lost"


def refund_order(order_id: int) -> str:
    """Refund an order. Irreversible."""
    return f"refunded order {order_id}"


shop = FunctionToolset(tools=[lookup_order, refund_order]).approval_required(
    lambda ctx, tool_def, args: tool_def.name == "refund_order"
)


@dag(tags=["example"])
def example_agent_tool_approval():
    AgentOperator(
        task_id="handle_ticket",
        llm_conn_id="pydanticai_default",
        prompt="The customer says order 7 never arrived. Resolve it.",
        toolsets=[shop],
        tool_approval_timeout=timedelta(hours=4),
    )


```

`lookup_order` runs whenever the agent calls it. When the agent calls
`refund_order`, the task stops and the reviewer sees the tool name and its
arguments:

```text
Approve tool call for task `handle_ticket`

The agent wants to run:

refund_order
{
  "order_id": 7
}

[Approve]  [Reject]   reason: ______
```

`.approval_required()` works on any toolset, including `SQLToolset` and
`MCPToolset`, and the function decides per call, so you can gate on the
arguments as well as the tool name. For a single function tool,
`Tool(refund_order, requires_approval=True)` does the same.

Under `airflow dags test` the task waits until someone answers from Required
Actions in the UI of an api-server on the same metadata database;
`airflow standalone` gives you one.

## What each decision does

**Approve** runs the call and the agent carries on from where it stopped.

**Reject** does not fail the task. The agent is told the call was denied -- with
the reviewer's reason when one is given, such as "Refunds over $40 need a support
ticket number." -- and carries on without it, so it can explain the refusal,
ask for what is missing, or take another route.

While it waits, the task is in the `awaiting_input` state and holds no worker
slot. When the model calls several tools in one step, the ones that need
approval are decided together and the others run straight away, once.

`usage_limits` covers both sides of the pause, so a `cost_limit` is not reset
by it.

## An agent that needs approval more than once

An agent usually decides its next call after it sees the result of the last one, so
a refund agent may ask to refund one order, read the result, and then ask to refund
another. On Airflow 3.4 and later, each step that calls a marked tool pauses the task
again, and the reviewer sees only that step's calls. `usage_limits` counts across
every pause, so a run that pauses many times can reach `request_limit` (50 by
default) partway through, after earlier approved calls have run.

Each request is numbered in its subject, and the review form sends the number back
with the answer in a hidden field. An answer from a form left open on an earlier
request, such as a second reviewer who never reloaded the page, is not applied to the
calls waiting now: the task asks about them again under a new number. An answer sent
through the REST API without that field is applied to the waiting request.

Without durable execution (see [Durable execution](durable_execution.html.md#durable-execution) for when it is on), a retry or a
clear asks again for the calls the new attempt
makes, including ones a reviewer approved in an earlier attempt that then failed. The
approved call already ran once, so keep gated tools idempotent. With durable execution a
retry replays an approved call that returned instead of asking again
([next section](#tool-approval-durable)); a call that failed partway still runs again.

On Airflow 3.3 a task instance can ask only once per Dag run, retries and clears
included. Airflow 3.3 keeps the first request's subject and body when the same task
instance asks again, so a second request would show the reviewer the earlier call
while asking about the new one. The task fails with
`ToolApprovalAlreadyRequestedError` instead, and does not retry. On 3.3, have the
agent request the gated calls in one step, or give each irreversible action its own
task.

<a id="tool-approval-durable"></a>

## With durable execution

With durable execution (on by default for a task that can retry on Airflow 3.3 and later;
see [Durable execution](durable_execution.html.md)), the reviewer's answer is a step in
the task's journal. When the reviewer answers, the task runs the agent again from the
prompt: the model requests and tool calls before the pause replay from the journal
instead of running again, and the approval step gets the answer. The resumed run's
`Durable (...)` summary line in the task log counts what replayed. With `@task.agent`, the function
that returns the prompt runs again on each resume, as it does on a retry.

Every answer is kept in the task state store beside the journal, and deleted with it when
the task succeeds, so a retry uses them too. An answer belongs to the approval request it was
given for: the run's first, second or later approval step, counting steps that replay, and
the calls the reviewer saw there, matched by tool and arguments. When a retry reaches that
step with those calls, the reviewer is not asked again, an approved call that already ran
replays instead of running again, a rejected call stays rejected, and on Airflow 3.3 the retry
does not fail with `ToolApprovalAlreadyRequestedError`. A later step that asks for the same
tool and arguments is asked about again. A clear that deletes the task's state
([Clearing a task](durable_execution.html.md#durable-clear)) starts the agent over, and it asks again.

The run can reach a step with other calls, or a different number of approval steps before
it: after the Dag file changed during the pause, or when a tool that
[runs on every attempt](durable_execution.html.md#durable-tool-opt-out) returned something new, so the model
requests after it ran again and the calls they chose run again, approved ones included. The
run then asks about the calls no answer covers (on Airflow 3.3 the task fails instead, as for
any second request). Answered calls the run never reaches do not run; when a resumed run
finishes without them, the task log names their tools.

The approval step also runs the other capabilities' `handle_deferred_tool_calls`
handlers, such as the decision model below, on the calls no answer covers, so a handler
cannot overrule a reviewer. A handler runs again, model call included, whenever the step
runs live with calls no answer covers, such as on a resume after a pause that left some calls
to it. A retry after the step was recorded replays its decisions.

## Timeouts and who decides

`tool_approval_timeout` bounds the pause; `None` (the default) waits for as
long as it takes. What a timeout does is set by `on_tool_approval_timeout`:

- `"fail"` (default) fails the task.
- `"deny"` rejects the pending calls, and the agent carries on without them.
  The agent is told nobody answered in time, not that a person refused. `"deny"`
  needs a `tool_approval_timeout`.

There is no approve-on-timeout: a pause that approves itself when nobody answers
guards nothing.

`tool_approval_assigned_users` limits who may decide, with the same user list
`require_approval` on the LLM operators takes (see [Approval gates for LLM operators](approval_gates.html.md)).

The arguments shown to the reviewer pass through Airflow's secrets masker first,
so a value under a key such as `api_key` or `password`, or a value already
registered as a secret, is shown masked.

<a id="howto-tool-approval-judge"></a>

## Let a decision model approve the routine calls

Most refunds are routine, and a person who approves every one of them stops reading
them. A [decision model](decision_models.html.md) can answer "may this call run without
a person?" for each one, and pydantic-ai's `HandleDeferredToolCalls` capability is
the place to ask: its handler sees every call waiting for approval, with its
validated arguments, before the task pauses. It approves the calls the model is sure
about, denies the ones the model is sure should not run, and leaves the rest. The
task pauses on whatever it leaves, exactly as above.

A limit you can write down, such as "refunds over $50", needs no model: the
`.approval_required()` function above can check the arguments itself. The model
earns its call on the question a rule cannot answer, whether the call fits the
request: the right order, an amount the customer's problem supports, an action
somebody asked for.

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_agent_tool_judge.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_agent_tool_judge.py):

```python
ORDERS = {7: 42.00}


def lookup_order(order_id: int) -> str:
    """Look up an order."""
    return f"order {order_id}: ${ORDERS[order_id]:.2f}, carrier marked it lost"


def refund_order(order_id: int, amount: float, reason: str) -> str:
    """Refund an order. Irreversible: the money leaves the account."""
    return f"refunded ${amount:.2f} on order {order_id}"


def within_order_total(ctx: RunContext, order_id: int, amount: float, reason: str) -> None:
    """A rule, not a judgment: a refund it refuses never reaches the model or a person."""
    if order_id not in ORDERS:
        raise ModelRetry(f"There is no order {order_id}.")
    if amount > ORDERS[order_id]:
        raise ModelRetry(f"Order {order_id} cost ${ORDERS[order_id]:.2f}; refund at most that.")


shop = FunctionToolset(
    tools=[
        lookup_order,
        Tool(refund_order, requires_approval=True, args_validator=within_order_total),
    ]
)
TOOL_DESCRIPTIONS = {tool.__name__: tool.__doc__ for tool in (lookup_order, refund_order)}


class Verdict(UseEnumMemberDocstrings, str, Enum):
    """Whether a proposed tool call may run without a person checking it first."""

    allow = "allow"
    """The call does what the request asks, on the right record, at a size the request supports."""

    review = "review"
    """The call may be right, but a person should check it: an unusual amount, an irreversible step the request does not clearly ask for, or context that is missing."""

    deny = "deny"
    """The call does not match the request: the wrong record, an amount far beyond what was asked, or an action nobody asked for."""


# Below this, the answer is not acted on and the call goes to a person.
MIN_CONFIDENCE = 0.7


def customer_request(ctx: RunContext) -> str:
    """The request the agent is working on. A run resumed after a pause has no prompt, only history."""
    if isinstance(ctx.prompt, str):
        return ctx.prompt
    prompts = [
        part.content
        for message in ctx.messages
        for part in message.parts
        if isinstance(part, UserPromptPart) and isinstance(part.content, str)
    ]
    return prompts[-1] if prompts else ""


def refused_earlier(ctx: RunContext, tool_name: str) -> bool:
    """Whether a person or the model refused a call to this tool earlier in the run."""
    return any(
        isinstance(part, ToolReturnPart) and part.tool_name == tool_name and part.outcome == "denied"
        for message in ctx.messages
        for part in message.parts
    )


async def judge_tool_calls(ctx: RunContext, requests: DeferredToolRequests) -> DeferredToolResults:
    """Approve or deny the calls the decision model is sure about; leave the rest for a person."""
    judge = PydanticAIHook(llm_conn_id="decision_default").create_agent(
        output_type=Verdict,
        instructions=(
            "A support agent proposed the tool call below while handling the customer request. "
            "Decide whether it may run without a person checking it first."
        ),
    )
    results = DeferredToolResults()
    for call in requests.approvals:
        if refused_earlier(ctx, call.tool_name):
            # The model does not see why the earlier call was refused, so it must not overrule that.
            log.info(
                "%s (%s) was refused earlier in this run; asking a person", call.tool_name, call.tool_call_id
            )
            continue
        question = (
            f"Customer request:\n{customer_request(ctx)}\n\n"
            f"Proposed tool call: {call.tool_name}\n"
            f"What the tool does: {TOOL_DESCRIPTIONS.get(call.tool_name, 'unknown')}\n"
            f"Arguments: {json.dumps(call.args_as_dict())}"
        )
        try:
            answer = await judge.run(question)
        except Exception:
            # An unreachable judge is not a verdict: leave the call for a person.
            log.warning("Judge failed on %s; asking a person", call.tool_name, exc_info=True)
            continue
        confidence = ModelConfidence.from_result(answer).confidence.get("response")
        acted_on = confidence is not None and confidence >= MIN_CONFIDENCE
        # No arguments here: they can carry secrets, which the review page masks and a log line would not.
        log.info(
            "Judge on %s (%s): %s at confidence %s, bar %s; %s",
            call.tool_name,
            call.tool_call_id,
            answer.output.value,
            confidence,
            MIN_CONFIDENCE,
            "acting on it" if acted_on and answer.output is not Verdict.review else "asking a person",
        )
        if not acted_on:
            continue
        if answer.output is Verdict.allow:
            results.approvals[call.tool_call_id] = True
        elif answer.output is Verdict.deny:
            results.approvals[call.tool_call_id] = ToolDenied("An automated check refused this call.")
    return results


@dag(tags=["example"])
def example_agent_tool_judge():
    AgentOperator(
        task_id="handle_ticket",
        llm_conn_id="pydanticai_default",
        prompt="The customer says order 7 never arrived. Resolve it.",
        toolsets=[shop],
        capabilities=[HandleDeferredToolCalls(handler=judge_tool_calls)],
        tool_approval_timeout=timedelta(hours=4),
    )


```

What happens to each call:

| The model answers | Confidence at or above `MIN_CONFIDENCE` | Below it, or none reported |
|---|---|---|
| `allow` | The call runs. | A person decides. |
| `deny` | The call does not run; the agent is told, as after a Reject. | A person decides. |
| `review` | A person decides. | A person decides. |
| The model call raises | A person decides. | A person decides. |

Once a person approves, the call runs without the model being asked again. Once a
call to a tool has been refused, by a person or by the model, later calls to that
tool in the same run go to a person: the model does not see why the earlier call was
refused, so it does not get to overrule that.

**Keep hard limits in the tool.** A decision model reads a tool argument as data, not
as an attempt to manipulate it, so an argument written to argue for its own approval
can move the answer (see [Decision models](decision_models.html.md)). `within_order_total` is the
tool's `args_validator`: it runs in the worker after the arguments validate and
before the call is marked for approval, so a refund above the order total goes back
to the agent without the model or a person being asked about it.

**Set the bar from your own calls.** Run the handler over calls your agent actually
makes, and raise `MIN_CONFIDENCE` until the calls it lets through are ones you
would have approved. A model that hesitates sends more calls to a person, which
costs time; one that is trusted too far costs whatever the tool does.

The Required Actions page shows the call, not the model's answer; the handler logs
the answer and its confidence to the task log, where the reviewer can look. A call the
handler leaves for a person follows every rule on this page, including how often one
task instance can ask in a Dag run. Where tool approval is not available, such a call
fails the task. An exception the handler does not catch, such as a missing
`decision_default` connection, fails the task as well.

## Requirements and limits

- Airflow 3.3 or later. On older versions a tool marked for approval fails the
  task, as it did before.
- Not together with `enable_hitl_review=True`, a `CodeMode`
  capability, or a `SandboxToolset` that
  provisions its own sandbox. Each
  assumes the run finishes in one go; that sandbox, for one, is destroyed when the
  run pauses. With any of them, a marked tool fails the task, except under code mode,
  where a marked tool called from `run_code` does not run and the model may carry on
  without it (see [Code mode](code_mode.html.md)). A `SandboxToolset`
  attached to a sandbox another task owns keeps its files through the pause, so it
  is allowed; the wait spends that sandbox's lifetime
  ([Share a sandbox between tasks](sandbox/configuration.html.md#sandbox-attach)).
- Tools that hand work to an external system (pydantic-ai's `CallDeferred`) are
  not supported; the task fails without retrying.
- Under durable execution, a tool that needs approval has to be called by the task's agent
  itself. One reached from inside another tool, such as the task's agent run again by a tool
  (`ctx.agent.run`, in the tool's event loop or in a thread it starts), fails the task
  with `UnsupportedToolDeferralError` unless the tool catches it: once that tool is
  recorded, a retry replays it without reaching the approval again.
- Without durable execution, the conversation so far, including tool results, is kept
  in the task's [task state store](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/task-state-store.html)
  while the task waits. It is deleted when the resumed run succeeds or fails, and replaced
  when it pauses again; a later try deletes one left behind by a try that ended
  while waiting. With a `tool_approval_timeout`, it also expires a day after the
  timeout.
- If a templated connection id (see [Templated connection IDs](toolsets/sql.html.md#sql-toolset-templated-connection)) or a
  templated `SQLToolset.hook_params` (see [A database other than the connection's default](toolsets/sql.html.md#sql-toolset-hook-params)) renders
  differently when the task resumes, the task fails rather than run an approved
  call against a connection or database the reviewer did not see. Under durable execution, a retry
  that renders it differently does not apply the earlier answers and asks again. The check compares toolset
  ids, which name the connection for `SQLToolset`, `MCPToolset` and
  `HookToolset`, and for `SQLToolset` also carry a digest of `hook_params`; it
  does not notice an edit to the connection itself.
- Without durable execution, each resumed run gets its own pydantic-ai `run_id`,
  `<task-instance id>-resumed-<n>` when it resumes from pause `n`; with it, the resumed
  run keeps the durable run's id. The `run_id` XCom holds the last one, and the `usage`
  XCom covers every part of the run.
