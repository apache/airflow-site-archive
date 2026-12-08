# Configuration Reference

This page contains the list of all available Airflow configurations for the
`apache-airflow-providers-common-ai` provider that can be set in the `airflow.cfg` file or using environment variables.

> **Note:**
> 
> For more information see [Setting Configuration Options](https://airflow.apache.org/docs/apache-airflow/stable/howto/set-config.html).

> ##### Sections:
> 
> * [[common.ai]](#common-ai)

<a id="config-common-ai"></a>

## [common.ai]

Options for the `apache-airflow-providers-common-ai` provider.

<a id="config-common-ai-capture-content"></a>

### capture_content

> > **Versionadded:**
> > 
> > Added in version 0.4.0.

Capture prompt, completion, and tool-call content on the emitted
GenAI spans (`gen_ai.input.messages` / `gen_ai.output.messages`).

Off by default: only token counts, model id, latency, tool names, and
finish reason are recorded, never message text. Turning this on exports
model inputs and outputs to your tracing backend without redaction. Airflow's
secret masking applies to logs and rendered template fields, not to
OpenTelemetry span attributes. The exception is what a function tool
returns or raises while it runs in an agent this provider builds, which
is masked before the span records it. Enable it only for debugging in
a trusted environment. Has no effect unless `otel_export_enabled` is
`True`.

* **Type:**
  boolean
* **Default:**
  `False`
* **Environment Variable:**
  `AIRFLOW__COMMON_AI__CAPTURE_CONTENT`
* **Example:**
  `False`

<a id="config-common-ai-durable-cache-path"></a>

### durable_cache_path

> > **Versionadded:**
> > 
> > Added in version 0.1.0.

ObjectStorage URI used to persist per-step caches for durable execution
on Airflow **< 3.3**. Each task execution writes a single JSON file under this
path containing its cached model responses and tool results, so that
on retry the agent can replay completed steps instead of re-issuing
LLM calls and tool invocations. The file is deleted on successful task
completion.

Required for durable execution only on Airflow < 3.3. On Airflow >= 3.3
the cache is stored in the AIP-103 task state store and this option is
ignored. Any scheme supported by `airflow.sdk.ObjectStoragePath` is
accepted (`file://`, `s3://`, `gs://`, `azure://`, ...).

* **Type:**
  string
* **Default:**
  `''`
* **Environment Variable:**
  `AIRFLOW__COMMON_AI__DURABLE_CACHE_PATH`
* **Example:**
  `file:///tmp/airflow_durable_cache`

<a id="config-common-ai-otel-export-enabled"></a>

### otel_export_enabled

> > **Versionadded:**
> > 
> > Added in version 0.4.0.

Attach pydantic-ai OpenTelemetry instrumentation to agents created by
this provider and emit GenAI spans (agent run, model call, tool call,
token usage) for `AgentOperator` / `@task.agent` / `@task.llm`
and the other LLM operators.

Spans are emitted through Airflow's existing OpenTelemetry exporter,
configured under `[traces]` / the standard `OTEL_EXPORTER_OTLP_*`
environment variables, and nest under the task span so they are
attributable to the originating DAG run and task instance. The
provider does not configure an exporter of its own: if core tracing
(`[traces] otel_on`) is not enabled in the worker process, no spans
are emitted. Off by default so installing the provider never starts
shipping spans without opt-in.

* **Type:**
  boolean
* **Default:**
  `False`
* **Environment Variable:**
  `AIRFLOW__COMMON_AI__OTEL_EXPORT_ENABLED`
* **Example:**
  `True`
