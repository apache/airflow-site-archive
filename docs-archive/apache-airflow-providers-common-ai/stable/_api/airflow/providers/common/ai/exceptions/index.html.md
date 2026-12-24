# airflow.providers.common.ai.exceptions

## Exceptions

## Module Contents

### *exception* airflow.providers.common.ai.exceptions.HITLMaxIterationsError

Bases: [`airflow.providers.common.compat.sdk.AirflowException`](https://airflow.apache.org/docs/apache-airflow/stable/_api/airflow/exceptions/index.html#airflow.exceptions.AirflowException)

Raised when the HITL review loop exhausts max iterations without approval or rejection.

### *exception* airflow.providers.common.ai.exceptions.ToolRunnerMaxIterationsError

Bases: [`RuntimeError`](https://docs.python.org/3/builtins/exceptions.html#RuntimeError)

Raised when an Anthropic tool runner reaches `max_iterations` while the model is still calling tools.

The runner's last message asks for tools and holds no answer. Airflow's default retry
behaviour retries it like any other exception, and a fresh attempt may finish within
the limit.

### *exception* airflow.providers.common.ai.exceptions.MCPToolsetNotSupportedError

Bases: [`NotImplementedError`](https://docs.python.org/3/builtins/exceptions.html#NotImplementedError)

Raised when `MCPToolset` is handed to a framework adapter's `AirflowTools`.

An MCP session belongs to the event loop that opened it, so the framework connects to the
server with its own MCP client instead. The adapters this provider ships name that client
in the message.

### *exception* airflow.providers.common.ai.exceptions.MCPToolCallError

Bases: [`RuntimeError`](https://docs.python.org/3/builtins/exceptions.html#RuntimeError)

Raised when an MCP server answers a tool call with `isError: true`.

The protocol call itself succeeded: the server ran the tool, or tried to, and reports
that it failed. The message carries the text the server sent back.

### *exception* airflow.providers.common.ai.exceptions.ToolApprovalError

Bases: [`RuntimeError`](https://docs.python.org/3/builtins/exceptions.html#RuntimeError)

Raised when a run paused for tool approval cannot resume safely.

The saved transcript, or the agent's rendered toolset ids, no longer match what the
reviewer saw. A retry runs the agent again and asks the reviewer again; on Airflow 3.3,
where a task instance asks once, the retry fails instead.

### *exception* airflow.providers.common.ai.exceptions.ToolApprovalAlreadyRequestedError

Bases: `airflow.providers.common.compat.sdk.AirflowFailException`

Raised on Airflow 3.3 when a task instance asks for a second tool approval.

Airflow 3.3 keeps one approval request per task instance, across retries and clears, and
a second request would show the reviewer the first one's details. The task fails without
retrying, since a retry would ask again. Airflow 3.4 replaces a repeat request's details,
so there the run pauses again instead.

### *exception* airflow.providers.common.ai.exceptions.UnsupportedToolDeferralError

Bases: `airflow.providers.common.compat.sdk.AirflowFailException`

Raised when an agent defers a tool call that nothing in the task can resolve.

In `AgentOperator`, either the tool hands its work to an external system, or it needs
approval where approval is not available (before Airflow 3.3, or with
`enable_hitl_review`, code mode or a `SandboxToolset`). In `run_durably` for the
OpenAI Agents SDK, a tool call needs approval and the run cannot pause the task for it,
such as before Airflow 3.4 or with a `session`. In `invoke_durably` for Strands Agents,
a tool or hook interrupts the agent. A retry would stop at the same place, so the task fails
without retrying.

### *exception* airflow.providers.common.ai.exceptions.SQLToolsetConnectionError

Bases: [`airflow.providers.common.compat.sdk.AirflowException`](https://airflow.apache.org/docs/apache-airflow/stable/_api/airflow/exceptions/index.html#airflow.exceptions.AirflowException)

Raised when a `SQLToolset` tool cannot reach its database.

The connection is not defined or does not supply a `DbApiHook`, the hook rejects one
of the toolset's `hook_params`, connecting fails, or SQLAlchemy cannot be set up or
loses the connection. No change to the SQL fixes it, so
the attempt fails for Airflow to retry instead of the model getting the error. Match it
in a retry policy to treat an unreachable database differently from other failures.

When the driver's message carries a secret the masker cannot remove from the exception,
the toolset raises a `RuntimeError` with the masked message instead.

### *exception* airflow.providers.common.ai.exceptions.DurableToolMetadataError

Bases: `airflow.providers.common.compat.sdk.AirflowFailException`

Raised when a tool's `airflow` metadata is not `True`, `False` or `None`.

Durable execution checks it when the agent lists its tools, before the first model
request. Every attempt would fail the same way, so the task fails without retrying.

### *exception* airflow.providers.common.ai.exceptions.DurableJournalError

Bases: `airflow.providers.common.compat.sdk.AirflowFailException`

Raised when durable execution cannot record or replay a step.

A step's result is not JSON-serializable, or the journal holds a result this version
cannot replay. Or a task resumed with the answer to an approval, and the run, which
took a different path this time, never came back to the call the answer is for. Or the
Dag changed so that the default turns durable execution off while an earlier attempt's
journal holds steps a live run would repeat. The same step fails the same way on every
attempt, and an answer cannot be matched to a call nobody was asked about, so the task
fails without retrying.

### *exception* airflow.providers.common.ai.exceptions.SkillsConfigurationError

Bases: `airflow.providers.common.compat.sdk.AirflowFailException`

Raised when `AgentSkills` cannot load its skills because of how it is configured.

The harness or GitPython is not installed, a local source does not exist, `include` or
`exclude` names a skill no source holds, a `GitSkills` embeds credentials in its URL, uses
`http://` with `conn_id`, or has a path that is outside the repository or missing from it, or a
second `AgentSkills` that the Dag load did not catch.
Every attempt would fail the same way, so the task fails without retrying. A failed
clone is not one of these: it raises `RuntimeError` and is retried as usual.

### *exception* airflow.providers.common.ai.exceptions.LLMFileAnalysisError

Bases: [`ValueError`](https://docs.python.org/3/builtins/exceptions.html#ValueError)

Base class for file-analysis validation errors.

### *exception* airflow.providers.common.ai.exceptions.LLMFileAnalysisUnsupportedFormatError

Bases: [`LLMFileAnalysisError`](#airflow.providers.common.ai.exceptions.LLMFileAnalysisError)

Raised when a file format is not supported by LLM file analysis.

### *exception* airflow.providers.common.ai.exceptions.LLMFileAnalysisLimitExceededError

Bases: [`LLMFileAnalysisError`](#airflow.providers.common.ai.exceptions.LLMFileAnalysisError)

Raised when file-analysis safety limits are exceeded.

### *exception* airflow.providers.common.ai.exceptions.LLMFileAnalysisMultimodalRequiredError

Bases: [`LLMFileAnalysisUnsupportedFormatError`](#airflow.providers.common.ai.exceptions.LLMFileAnalysisUnsupportedFormatError)

Raised when image/PDF inputs are used without `multi_modal=True`.

### *exception* airflow.providers.common.ai.exceptions.ReviewedOutputValidationError

Bases: [`ValueError`](https://docs.python.org/3/builtins/exceptions.html#ValueError)

Raised when a reviewer-approved output cannot be converted back into the operator's `output_type`.

Typically the reviewer edited the output into something the type rejects, for example free text
for an `int`. The task fails instead of passing a value of the wrong type to downstream tasks.

### *exception* airflow.providers.common.ai.exceptions.LowConfidenceError

Bases: [`ValueError`](https://docs.python.org/3/builtins/exceptions.html#ValueError)

Raised by an LLM operator whose `DecisionPolicy` says `on_uncertain="fail"`.

The model's confidence in its answer was under the policy's bar, or the model reported no
confidence at all. Airflow's default retry behaviour retries it like any other exception;
match it in a retry rule to fail fast instead.

### *exception* airflow.providers.common.ai.exceptions.ManagedAgentInvocationError

Bases: [`RuntimeError`](https://docs.python.org/3/builtins/exceptions.html#RuntimeError)

Raised when a managed agent cannot be reached and retrying will not help.

Reserved for terminal conditions -- bad credentials, a missing agent, a
revoked quota. Transient failures should propagate unchanged so Airflow's
task-level retry handles them, and requests the agent rejected in a way the
calling model could fix by rephrasing should raise
[`ManagedAgentRejected`](#airflow.providers.common.ai.exceptions.ManagedAgentRejected) instead.

### *exception* airflow.providers.common.ai.exceptions.ManagedAgentRejected

Bases: [`Exception`](https://docs.python.org/3/builtins/exceptions.html#Exception)

Raised when a managed agent rejected a request in a way rephrasing could fix.

Vendor hooks raise this instead of pydantic-ai's `ModelRetry` so that the contract
module stays free of pydantic-ai; the managed-agent toolset translates it to
`ModelRetry` at the boundary, and the calling model sees the message and tries again.

### *exception* airflow.providers.common.ai.exceptions.LLMBatchInputError

Bases: [`ValueError`](https://docs.python.org/3/builtins/exceptions.html#ValueError)

Base class for `@task.llm_batch` errors detected before a batch is submitted.

### *exception* airflow.providers.common.ai.exceptions.LLMBatchLimitExceededError

Bases: [`LLMBatchInputError`](#airflow.providers.common.ai.exceptions.LLMBatchInputError)

Raised when a batch exceeds a provider's request-count or payload-size limit.

### *exception* airflow.providers.common.ai.exceptions.LLMBatchModelMismatchError

Bases: [`LLMBatchInputError`](#airflow.providers.common.ai.exceptions.LLMBatchInputError)

Raised when a per-request `model` override resolves to a different adapter than the batch.

### *exception* airflow.providers.common.ai.exceptions.UnsupportedBatchProviderError

Bases: [`LLMBatchInputError`](#airflow.providers.common.ai.exceptions.LLMBatchInputError)

Raised when the connection/model combination has no batch adapter at all.

### *exception* airflow.providers.common.ai.exceptions.BatchProviderNotYetSupportedError

Bases: [`LLMBatchInputError`](#airflow.providers.common.ai.exceptions.LLMBatchInputError)

Raised for a connection type common.ai recognizes but does not yet support for batch.

Distinct from [`UnsupportedBatchProviderError`](#airflow.providers.common.ai.exceptions.UnsupportedBatchProviderError): that one means "this
path does not exist"; this one means "this path is known but not built
yet" (e.g. Azure OpenAI, Bedrock, Vertex).

### *exception* airflow.providers.common.ai.exceptions.LLMBatchStaleStateError

Bases: [`LLMBatchInputError`](#airflow.providers.common.ai.exceptions.LLMBatchInputError)

Raised on retry when the recorded input fingerprint no longer matches and `on_stale_state="fail"`.

### *exception* airflow.providers.common.ai.exceptions.LLMBatchOutputTypeError

Bases: [`LLMBatchInputError`](#airflow.providers.common.ai.exceptions.LLMBatchInputError)

Raised when `output_type` itself cannot produce a JSON Schema (not a per-item validation failure).

### *exception* airflow.providers.common.ai.exceptions.LLMBatchJobError

Bases: [`RuntimeError`](https://docs.python.org/3/builtins/exceptions.html#RuntimeError)

Base class for `@task.llm_batch` errors detected after a batch is submitted.

### *exception* airflow.providers.common.ai.exceptions.LLMBatchTimeoutError

Bases: [`LLMBatchJobError`](#airflow.providers.common.ai.exceptions.LLMBatchJobError)

Raised when the wall-clock defer budget is exhausted before the batch reaches a terminal state.

### *exception* airflow.providers.common.ai.exceptions.LLMBatchOrphanedIntentError

Bases: [`LLMBatchJobError`](#airflow.providers.common.ai.exceptions.LLMBatchJobError)

Raised when an intent record has no matching batch and `on_orphaned_intent="fail"`.

A previous attempt crashed between submitting the batch and recording that it succeeded;
provider-side recovery ([`find_orphaned_batch()`](../batch/base/index.html.md#airflow.providers.common.ai.batch.base.BatchAdapter.find_orphaned_batch))
found nothing. Unlike a stale-fingerprint mismatch, there is no old batch id to cancel as a
loss-limiting step here -- resubmitting risks paying twice if the original request actually
reached the provider and simply could not be recovered.

### *exception* airflow.providers.common.ai.exceptions.LLMBatchPartialFailureError

Bases: [`LLMBatchJobError`](#airflow.providers.common.ai.exceptions.LLMBatchJobError)

Raised when `fail_on_partial_error=True` and any request did not produce a valid result.

Covers provider-side errors, output-validation failures, expired, cancelled and missing
requests alike; the manifest's `counts` says which.

### *exception* airflow.providers.common.ai.exceptions.LLMBatchCancelledError

Bases: [`LLMBatchJobError`](#airflow.providers.common.ai.exceptions.LLMBatchJobError)

Raised when the batch was cancelled (by `cancel_on_kill`/`cancel_on_timeout` or out of band).

Whatever finished before the cancel is fetched and landed first, so the results file is
complete for the requests that did run. The recorded state is deleted, so the next attempt
submits a fresh batch instead of re-attaching to the cancelled one.

### *exception* airflow.providers.common.ai.exceptions.LLMBatchOrphanLookupError

Bases: [`LLMBatchJobError`](#airflow.providers.common.ai.exceptions.LLMBatchJobError)

Raised when checking the provider for an orphaned batch failed.

A previous attempt wrote an intent record but no batch id, and the lookup that would tell
"the submit never reached the provider" apart from "it did, and is billing" raised. Neither
answer is known, so the operator refuses to resubmit; the error is retryable.

### *exception* airflow.providers.common.ai.exceptions.LLMBatchStateReadError

Bases: [`LLMBatchJobError`](#airflow.providers.common.ai.exceptions.LLMBatchJobError)

Raised when the run-stable state file exists but cannot be read or parsed.

Distinct from "no recorded state" (a plain, expected `None` -- see
`batch/state.py`'s `read_state`): an I/O failure or a corrupt/malformed
state file must never be silently treated as "safe to submit a new batch",
since that is exactly the condition that causes a duplicate, billable
submission. This is deliberately retryable (a transient object-storage
blip resolves on its own); a task that fails with this error should be
retried, not have its state file deleted.
