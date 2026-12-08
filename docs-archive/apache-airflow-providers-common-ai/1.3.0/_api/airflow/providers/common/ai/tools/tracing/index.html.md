# airflow.providers.common.ai.tools.tracing

Make the OpenTelemetry spans of an agent framework other than Pydantic AI part of the task.

> **Note:**
> 
> Experimental; see [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

## Functions

## Module Contents

### airflow.providers.common.ai.tools.tracing.agent_framework_tracing()

Make the OpenTelemetry spans of a Strands, Google ADK or OpenAI Agents SDK agent part of the Airflow task.

Build and run the agent inside the block:

```default
with agent_framework_tracing():
    agent = Agent(model=model, plugins=[AirflowTools(warehouse)])
    answer = agent(question)
```

Inside it:

- Prompts, completions, and tool arguments and results are left out of the
  framework's spans unless `[common.ai] otel_export_enabled` and `capture_content`
  are both on, as for `AgentOperator`. A switch the deployment already set in the
  environment wins. Strands reads its switch once, when it creates its tracer, and
  ADK when a `TelemetryConfig` is built, so create both inside the block.
- Every span started under the worker's OpenTelemetry tracer provider carries the
  task's Dag ID, run ID, task ID, map index, try number and task instance ID, the
  attributes `AgentOperator`'s spans carry.
- When no tracer provider made a span for the task, the Dag run's trace context is
  not made the parent of the framework's spans. That context is marked as not
  sampled, and a parent-based sampler, the OpenTelemetry default, would otherwise
  drop every span a tracer provider the framework installs starts. When core tracing
  or auto-instrumentation made the task's span, the Dag run's sampling decision
  holds.

Where the spans go is up to the tracer provider: core tracing's exporter when
`[traces] otel_on` is set, or the provider the framework's own telemetry setup
installs. The OpenAI Agents SDK does not use OpenTelemetry; register
[`AirflowTraceProcessor`](../openai_agents/index.html.md#airflow.providers.common.ai.tools.openai_agents.AirflowTraceProcessor) with it
to turn its traces into spans.
