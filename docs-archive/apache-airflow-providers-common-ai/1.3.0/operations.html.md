<a id="howto-operations"></a>

# Reliability and operations

An AI task fails in more ways than a SQL task, and it costs money each time it runs.

- [Recovering from failures](recovery.html.md) keeps an agent run going through a provider outage, and replays the
  steps it completed when every provider fails or the worker dies.
- [Durable execution](durable_execution.html.md) replays the model and tool calls an agent already completed, so a
  retry pays only for the steps that did not finish.
- [Retry policies](retry_policies.html.md) lets a model classify a failure and decide whether a retry is worth
  it at all, with a plain rule table as the floor.
- [Observability (OpenTelemetry tracing)](observability.html.md) exports model and tool calls as OpenTelemetry traces and metrics.
- [Securing agent tools](agent_security.html.md) is the defense-layer guide for agents that hold tools: what an agent
  can reach, how `allowed_tables` is enforced, and the production checklist.
- [Provider fallback](provider_fallback.html.md) fails over to another vendor inside one task attempt when a
  model provider is down or rate limiting. It is configured on the connection, so it also
  appears under [Supported model providers](model_providers.html.md).
- [Troubleshooting](troubleshooting.html.md) lists the errors a first Dag most often hits, with the fix for each.
