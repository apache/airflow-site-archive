<a id="howto-operator-llm"></a>

# Single prompts: `LLMOperator` and `@task.llm`

Use [`LLMOperator`](../_api/airflow/providers/common/ai/operators/llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator) for
general-purpose LLM calls: summarization, extraction, classification,
structured output, or any prompt-based task.

The operator sends a prompt to an LLM via
[`PydanticAIHook`](../_api/airflow/providers/common/ai/hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook) and
returns the output as XCom.

> **See also:**
> 
> [Connection configuration](../connections/pydantic_ai.html.md#howto-connection-pydanticai)

## Basic usage

Provide a `prompt` and the operator returns the LLM's response as a string:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py):

```python
@dag(tags=["example"])
def example_llm_operator():
    LLMOperator(
        task_id="summarize",
        prompt="Summarize the key findings from the Q4 earnings report.",
        llm_conn_id="pydanticai_default",
        system_prompt="You are a financial analyst. Be concise.",
    )


```

## Structured output

Set `output_type` to a Pydantic `BaseModel` subclass and the model instance is pushed to
XCom unchanged, so downstream tasks can type-hint the class and use attribute access.
Inside a list of types (`[MyModel, int]`) the model is pushed as a `dict` instead.
[Structured output and XCom](../structured_output.html.md) explains the XCom deserialization rules, the cross-Dag gap and
`serialize_output`.

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py):

```python
# Pydantic output classes must be defined at module scope so they survive
# XCom serialization (their qualname is used to re-import them downstream).
class Entities(BaseModel):
    """Named entities extracted from a text."""

    names: list[str]
    locations: list[str]


```

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py):

```python
@dag(tags=["example"])
def example_llm_operator_structured():
    LLMOperator(
        task_id="extract_entities",
        prompt="Extract all named entities from the article.",
        llm_conn_id="pydanticai_default",
        system_prompt="Extract named entities.",
        output_type=Entities,
    )


```

## Model settings and output retries

Set `model_settings` to pass Pydantic AI
[ModelSettings](https://ai.pydantic.dev/api/settings/) to the model call, such as
`temperature` or `max_tokens`. Set `output_retries` to choose how many times the
model is asked again when its output fails validation against `output_type`.

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py):

```python
@dag(tags=["example"])
def example_llm_operator_model_settings():
    LLMOperator(
        task_id="creative_writing",
        prompt="Write a haiku about data pipelines.",
        llm_conn_id="pydanticai_default",
        system_prompt="You are a creative writer.",
        model_settings={"temperature": 0.9},
        output_retries=3,
    )


```

No tool runs in the task: `LLMOperator` accepts no function tools, toolsets or
capabilities, so `model_settings` cannot register one. A provider-hosted tool that a
provider's own setting turns on, such as `openai_native_tools` for OpenAI's web search,
runs on the provider's side. For a model that calls your tools, use
[AgentOperator](agent.html.md#howto-operator-agent).

### Moving from `agent_params`

Common AI 1.0 removes `agent_params` from `LLMOperator`, the operators built on it and
their `@task.llm*` decorators. Passing it fails when the Dag is parsed. Move each key:

- `agent_params={"model_settings": {...}}` becomes `model_settings={...}`.
- `agent_params={"retries": n}` becomes `output_retries=n`.
- `tools`, `toolsets`, `capabilities` or `spec_file` in `agent_params`: use
  `AgentOperator` or `@task.agent`, which keep `agent_params`.

<a id="howto-operator-llm-usage-limits"></a>

## Usage limits

Set `usage_limits` to a
[pydantic-ai UsageLimits](https://ai.pydantic.dev/api/usage/#pydantic_ai.usage.UsageLimits)
to fail the task when the run exceeds a configured budget: request count,
input/output tokens, or tool calls. The check happens inside pydantic-ai's
run loop, so the limit applies even when `output_retries` asks the model again
within a single attempt.

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py):

```python
@dag(tags=["example"])
def example_llm_operator_usage_limits():
    LLMOperator(
        task_id="capped_summary",
        prompt="Summarize the attached design doc in three bullet points.",
        llm_conn_id="pydanticai_default",
        system_prompt="You are a concise technical reviewer.",
        # Fail the task if the run exceeds 5 model requests, 4_000 input
        # tokens, or 1_000 output tokens.  Useful for guardrails on shared
        # connections or untrusted prompts.
        usage_limits=UsageLimits(
            request_limit=5,
            input_tokens_limit=4_000,
            output_tokens_limit=1_000,
            # Fail the task if the run's estimated USD cost exceeds $0.50.
            # See docs/operators/llm.rst for caveats (not a hard guarantee;
            # not enforced for models pydantic-ai can't price, which log a
            # warning instead of failing the run).
            cost_limit=Decimal("0.50"),
        ),
    )


```

A plain `dict` can be passed instead of a `UsageLimits` instance, which lets
Jinja template individual fields -- e.g. a per-run cost cap driven by an Airflow
Variable so the budget can change per environment without editing the Dag:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py):

```python
@dag(tags=["example"])
def example_llm_operator_templated_usage_limits():
    LLMOperator(
        task_id="capped_summary",
        prompt="Summarize the trade-offs of a message queue vs. direct HTTP calls in three bullet points.",
        llm_conn_id="pydanticai_default",
        system_prompt="You are a concise technical reviewer.",
        # A plain dict lets every UsageLimits field be templated -- e.g. driven by
        # an Airflow Variable so the budget can change per environment without
        # editing the Dag. This caps a single task run, not a day's total spend --
        # each run gets the full budget again. Use var.value.get() with a default
        # so the example doesn't fail outright if the Variable isn't set.
        usage_limits={
            "cost_limit": "{{ var.value.get('llm_cost_cap_per_task', '0.50') }}",
            "request_limit": 5,
        },
    )


```

Each dict value is rendered by Jinja like any other `template_fields` entry,
then coerced to that field's type (`Decimal`, `int`, or `bool`). A value
that doesn't parse -- a Variable that exists but is empty renders to `""`, a
typo renders to a non-numeric string -- fails the task with a `ValueError`
naming the field and the rendered value, instead of silently disabling the
limit. A `UsageLimits` instance passed directly is used as-is and is not
templated or validated.

Common knobs on `UsageLimits`:

- `request_limit`: max model requests per run (caps retry/tool-loop blow-ups).
  pydantic-ai applies a default of `50` when `UsageLimits()` is constructed
  without an explicit value, so passing `UsageLimits(input_tokens_limit=4_000)`
  (or the dict form `{"input_tokens_limit": 4_000}`) silently inherits that
  50-request cap. Set `request_limit=None` explicitly when you only want a
  token cap. On Airflow >= 3.3 with `usage_limits` set, the `LLM*` operators and
  `AgentOperator` count this (including the `50` default) across the whole task
  instance; otherwise each attempt (run) counts on its own -- see below.
- `input_tokens_limit` / `output_tokens_limit`: token caps. On Airflow >= 3.3
  with `usage_limits` set, the `LLM*` operators and `AgentOperator` count them
  across the whole task instance; otherwise each attempt (run) counts on its own --
  see below.
- `total_tokens_limit`: combined input + output cap, scoped like the limits above.
- `tool_calls_limit`: max tool invocations (`AgentOperator` only).
- `cost_limit`: a `Decimal` cap on the run's estimated USD cost. This is **not** a
  hard guarantee against overspend: the response that crosses the limit has already been
  produced and billed: pydantic-ai checks the accumulated cost *after* each response and
  then fails the run with `UsageLimitExceeded`. It protects you from further spend, not
  from the request that broke the budget; even a single-request run fails as soon as that
  request's cost pushes the total over the limit. Pricing is looked up by model
  name, not by endpoint: a self-hosted deployment serving a model pydantic-ai
  recognizes is still priced, at that model's public list rates rather than at what
  the deployment actually costs you. That covers vLLM, whose only working prefix is
  `openai:<model>` (see [Self-hosted models](../self_hosted_models.html.md)).
  A model pydantic-ai cannot price (`ollama:llama3.2`, a private fine-tune)
  reports no cost at all, so `cost_limit` is not enforced there -- a
  `CostNotFoundWarning` is emitted instead of failing the run. And like the other
  knobs above, setting `cost_limit`
  alone still inherits the `request_limit=50` default; see the `request_limit` note
  above. Note that `cost_limit` only caps the operator's own LLM calls --
  the meta-agent that `LLMRetryPolicy` runs to classify a failed task is a separate,
  uncapped LLM call; see [Retry policies](../retry_policies.html.md). It counts model spend only, so
  compute billed by a `SandboxToolset` backend is outside it; see
  [Clean up and control cost](../sandbox/configuration.html.md#sandbox-cost).

When the limit is hit pydantic-ai raises `UsageLimitExceeded`, which
propagates to Airflow as a task failure, so Airflow's standard retry policy
applies on top.

On Airflow >= 3.3, setting `usage_limits` makes every limit bound the whole
task instance, for the `LLM*` family (`LLMOperator`, `LLMBranchOperator`,
`LLMSQLQueryOperator`, `LLMSchemaCompareOperator`, `LLMFileAnalysisOperator` and
the matching `@task.*` decorators) the same way it does for `AgentOperator`:
the initial run and every retry add to one running total, including the implicit
`request_limit=50`. A pause for approval, and a retry after a reviewer rejects the
output, share the same total. The total is cleared only once the task succeeds -- a
reviewer approval, or a rejection with `fail_on_reject=False`, counts as success -- and a
cleared task instance starts a fresh one. A `cost_limit` of `Decimal("0.50")`
therefore bounds what the task spends across every attempt combined (best-effort,
like the rest of `cost_limit` above -- a SIGKILL loses the spend of the attempt
it kills, and this is not a hard guarantee). To keep the old per-attempt headroom,
scale each limit by `retries + 1` or set `usage_limits=None`. See
[the cross-attempt usage budget](agent.html.md#agent-usage-budget) for how that budget is
persisted and how to reset it.
A retry after a request, token or cost limit trips fails before its first model request;
[Do not retry a spent usage budget](../retry_policies.html.md#retry-policy-spent-usage-budget) shows how to fail the task without those retries.

Clearing and rerunning a *finished* (failed or succeeded) task instance gets a
fresh budget automatically; clearing a *running* task instance does not bump
`max_tries`, so the restarted attempt still sees the prior spend.

On Airflow < 3.3, and whenever `usage_limits` is `None`, each Airflow task
retry re-renders `usage_limits` and starts a fresh count, so a limit bounds a
single agent *run*, not the task. `LLMBatchOperator` has no `usage_limits`.

## TaskFlow decorator

The `@task.llm` decorator wraps `LLMOperator`. The function returns the
prompt string; all other parameters are passed to the operator:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py):

```python
@dag(tags=["example"])
def example_llm_decorator():
    @task.llm(llm_conn_id="pydanticai_default", system_prompt="Summarize concisely.")
    def summarize(text: str):
        return "Summarize this article: {{ text }}"

    summarize("Apache Airflow is a platform for programmatically authoring...")


```

With structured output:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py):

```python
@dag(tags=["example"])
def example_llm_decorator_structured():
    @task.llm(
        llm_conn_id="pydanticai_default",
        system_prompt="Extract named entities.",
        output_type=Entities,
    )
    def extract(text: str):
        return "Extract entities from: {{ text }}"

    extract("Alice visited Paris and met Bob in London.")


```

The returned prompt is rendered as a Jinja template, like the operator's `prompt`
argument, so `{{ ds }}` and other template variables work in it. Text you insert into
the returned string yourself, for example with an f-string, is rendered as part of the
template too. To include text that comes from a function argument, such as a document or
an upstream task's output, reference the argument by name in the template instead of
formatting it into the string, as the examples above do with `{{ text }}`. Every argument
the task is called with, positionally or by keyword, is available when the prompt is
rendered, and its value is inserted as it is. A parameter left at its default value is not
available; pass it explicitly to reference it:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_analysis_pipeline.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_analysis_pipeline.py):

```python
    def analyze_ticket(ticket: str):
        # The returned prompt is rendered as a Jinja template. Reference the argument by name so
        # the ticket text is inserted as it is, rather than formatting it into the template.
        return "Analyze this support ticket:\n\n{{ ticket }}"

```

### Multimodal prompts

`@task.llm` accepts the same prompt shape as `@task.agent` -- the callable
may return either a `str` or a non-empty `Sequence[UserContent]` (e.g.,
`["Describe this:", ImageUrl(url="...")]`) for vision, audio, or document
inputs. See [@task.agent multimodal prompts](agent.html.md#howto-operator-agent-multimodal) for
the full example. With `require_approval=True`, the review shows the
prompt's text and a placeholder such as `[image/png, 2048 bytes]` for each
non-text part.

### Classification with `Literal`

Set `output_type` to a `Literal` to constrain the LLM to a fixed set of
labels, useful for classification tasks:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_classification.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_classification.py):

```python
@dag(tags=["example"])
def example_llm_classification():
    @task.llm(
        llm_conn_id="pydanticai_default",
        system_prompt=(
            "Classify the severity of the given pipeline incident. "
            "Use 'critical' for data loss or complete pipeline failure, "
            "'high' for significant delays or partial failures, "
            "'medium' for degraded performance, "
            "'low' for cosmetic issues or minor warnings."
        ),
        output_type=Literal["critical", "high", "medium", "low"],
    )
    def classify_incident(description: str):
        # Pre-process the description before sending to the LLM
        return f"Classify this incident:\n{description.strip()}"

    classify_incident(
        "Scheduler heartbeat lost for 15 minutes. "
        "Multiple DAG runs stuck in queued state. "
        "No new tasks being scheduled across all DAGs."
    )


```

### Multi-task pipeline with dynamic mapping

Combine `@task.llm` with upstream and downstream tasks. Use `.expand()`
to process a list of items in parallel:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_analysis_pipeline.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_analysis_pipeline.py):

```python
# Pydantic output classes must be defined at module scope so they can be
# imported by name when downstream tasks deserialize the XCom payload.
class TicketAnalysis(BaseModel):
    """Structured analysis of a single support ticket."""

    priority: str
    category: str
    summary: str
    suggested_action: str


@dag(tags=["example"])
def example_llm_analysis_pipeline():
    """Triage a queue of support tickets: one model call per ticket, typed results, ready for a schedule."""

    @task
    def get_support_tickets():
        """Fetch unprocessed support tickets."""
        return [
            (
                "Our nightly ETL pipeline has been failing for the past 3 days. "
                "The error shows a connection timeout to the Postgres source database. "
                "This is blocking our daily financial reports."
            ),
            (
                "We'd like to add a new connection type for our internal ML model registry. "
                "Is there documentation on creating custom hooks?"
            ),
            (
                "After upgrading to the latest version, the Grid view takes over "
                "30 seconds to load for DAGs with more than 500 tasks. "
                "Previously it loaded in under 5 seconds."
            ),
        ]

    @task.llm(
        llm_conn_id="pydanticai_default",
        system_prompt=(
            "Analyze the support ticket and extract: "
            "priority (critical/high/medium/low), "
            "category (bug/feature_request/question/performance), "
            "a one-sentence summary, and a suggested next action."
        ),
        output_type=TicketAnalysis,
    )
    def analyze_ticket(ticket: str):
        # The returned prompt is rendered as a Jinja template. Reference the argument by name so
        # the ticket text is inserted as it is, rather than formatting it into the template.
        return "Analyze this support ticket:\n\n{{ ticket }}"

    @task
    def store_results(analyses: list[TicketAnalysis]):
        """Store ticket analyses. In production, this would write to a database or ticketing system."""
        for analysis in analyses:
            print(f"[{analysis.priority.upper()}] {analysis.category}: {analysis.summary}")

    tickets = get_support_tickets()
    analyses = analyze_ticket.expand(ticket=tickets)
    store_results(analyses)


```

> **See also:**
> 
> [Dynamic System Prompt](agent.html.md#howto-operator-agent-dynamic-system-prompt) --
> `system_prompt` is templated identically on `@task.llm`, so the same
> upstream-XCom pattern applies here.

## Human-in-the-loop approval

Set `require_approval=True` to pause the task after the model answers and wait for a human
reviewer. The full guide, including timeouts, notifiers and assigned reviewers, is
[Approval gates for LLM operators](../approval_gates.html.md).

## Reviewing uncertain output

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../stability.html.md#howto-stability).

A `decision_policy` with a confidence bar sends output the model is unsure about to the
same review flow. See [Approval gates for LLM operators](../approval_gates.html.md).

## Parameters

- `prompt`: The prompt to send to the LLM (operator) or the return value of the
  decorated function (decorator).
- `llm_conn_id`: Airflow connection ID for the LLM provider.
- `fallback_conn_ids`: Connection IDs to fail over to, in order, when the primary
  provider is unavailable. Overrides the list in the connection's extra; an explicit
  `[]` disables a chain configured there. See [Provider fallback](../provider_fallback.html.md).
- `model_id`: Model identifier (e.g. `"openai:gpt-6.1-sol"`). Overrides the connection's extra field.
- `system_prompt`: System-level instructions for the agent. Supports Jinja templating.
- `output_type`: Expected output type (default: `str`). Set to a Pydantic `BaseModel`
  for structured output.
- `decision_policy`: A `DecisionPolicy(min_confidence=..., on_uncertain=...)`.
  `min_confidence` is the confidence the least confident reporting field needs for
  the operator to return the output without a person, from 0 to 1; no reported
  confidence counts as uncertain. `on_uncertain` is `"review"` (default) or
  `"fail"`. Default `None`: no gate.
- `model_settings`: Pydantic AI `ModelSettings` for the model call, such as
  `temperature` or `max_tokens`. Supports Jinja templating.
- `output_retries`: How many times the model is asked again when its output fails
  validation. Default `None` (Pydantic AI's default).
- `usage_limits`: Optional pydantic-ai `UsageLimits` enforced on the run, or a
  `dict` of the same fields (templated via Jinja, then coerced per field type).
  Fails the task when token / request / tool-call budgets are exceeded, or when a
  templated dict value cannot be coerced.  Default `None`.
- `require_approval`: If `True`, the task pauses after generating output and waits
  for human review (`awaiting_input` on Airflow 3.3+, deferred on 3.1 and 3.2).
  Default `False`. Needs Airflow 3.1+.
- `approval_timeout`: Maximum time to wait for a review (`timedelta`).  `None`
  means wait indefinitely.  Default `None`.
- `on_approval_timeout`: Outcome when `approval_timeout` expires without a
  review: `"fail"` (default), `"approve"`, or `"reject"`.  Requires a
  review path (`require_approval=True` or a `decision_policy` that reviews)
  and a positive `approval_timeout`.
- `allow_modifications`: If `True`, the reviewer can edit the output before
  approving.  For a type pydantic can validate, an edit that does not validate
  fails the task with `ReviewedOutputValidationError`; a retry runs the model
  again.  Default `False`.
- `approval_notifiers`: Notifier, or list of notifiers, called once the review
  is open.  Default `None`.
- `approval_assigned_users`: Users allowed to answer the review, as
  `{"id": ..., "name": ...}` dicts where `id` is the auth manager's user id.
  `None` (default) lets any user with the permission respond.  Fixed at first
  run on Airflow 3.1 to 3.3; replaced on clear or retry from 3.4.  Needs Airflow 3.1+.
- `fail_on_reject`: If `False`, a rejected review skips the direct downstream
  tasks except teardowns and the task succeeds, as `ApprovalOperator` does.
  Default `True`: a rejection fails the task.
- `ignore_downstream_trigger_rules`: If `True`, a rejection that does not fail
  the task skips every downstream task except teardowns rather than only the
  direct ones.  Default `False`.

## Logging

After each LLM call, the operator logs a summary with model name, token usage,
and request count at INFO level. At DEBUG level, the LLM output is also logged
(truncated to 500 characters). See [AgentOperator logging](agent.html.md#howto-operator-agent)
for details on the log format.

The same request/token/cost counts are also pushed to XCom under the `usage`
key, the same shape `AgentOperator` uses. Alongside it, the operator pushes a
`run_id` XCom and stamps the task's identity on the run's GenAI spans, the
same way `AgentOperator` does -- see [Observability (OpenTelemetry tracing)](../observability.html.md) for how the join
key and identity attributes work. Both XComs are pushed on a failed run too, so
a downstream `all_done` task or failure callback can read what was spent, and
which run, before it raised.
