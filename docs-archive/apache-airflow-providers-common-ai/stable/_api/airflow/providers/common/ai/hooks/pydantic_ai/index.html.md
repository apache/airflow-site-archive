# airflow.providers.common.ai.hooks.pydantic_ai

## Attributes

## Classes

## Module Contents

### airflow.providers.common.ai.hooks.pydantic_ai.OutputT

### airflow.providers.common.ai.hooks.pydantic_ai.P

### airflow.providers.common.ai.hooks.pydantic_ai.R

### *class* airflow.providers.common.ai.hooks.pydantic_ai.ModelReadinessBackend

Bases: `Protocol`

Server-specific half of [`PydanticAIHook.ensure_model_ready()`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.ensure_model_ready).

Any object with this method works; it does not need to subclass this class.

`load` returns once the model is available, waiting at most *timeout* seconds, and raises
`TimeoutError` when it exceeds *timeout*. See [Using your own readiness backend](../../../../../../../self_hosted_models.html.md#self-hosted-models-readiness-backend).

#### load(\*, timeout)

### *class* airflow.providers.common.ai.hooks.pydantic_ai.ModelReadinessBackendFactory

Bases: `Protocol`

Builds the [`ModelReadinessBackend`](#airflow.providers.common.ai.hooks.pydantic_ai.ModelReadinessBackend) for [`PydanticAIHook.ensure_model_ready()`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.ensure_model_ready).

Called with the `model_name` without its provider prefix and the connection host as
`base_url` (`None` when the connection has no host). `OllamaBackend` and
`LMStudioBackend` are ready-made ones.
See [Using your own readiness backend](../../../../../../../self_hosted_models.html.md#self-hosted-models-readiness-backend).

#### \_\_call_\_(\*, model_name, base_url)

### airflow.providers.common.ai.hooks.pydantic_ai.FALLBACK_CONN_IDS_EXTRA_KEY *= 'fallback_conn_ids'*

### airflow.providers.common.ai.hooks.pydantic_ai.MODEL_PROVIDER_EXTRA_KEY *= 'model_provider'*

### *class* airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook(llm_conn_id=None, model_id=None, fallback_conn_ids=None, \*\*kwargs)

Bases: [`airflow.providers.common.compat.sdk.BaseHook`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.BaseHook)

Hook for LLM access via pydantic-ai.

Covers providers that use a standard `api_key` + optional `base_url`
(OpenAI, Anthropic, Groq, Mistral, DeepSeek, Ollama, vLLM, GitHub Copilot, ...).

For cloud providers with non-standard auth use the dedicated subclasses:
[`PydanticAIAzureHook`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIAzureHook), [`PydanticAIBedrockHook`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIBedrockHook),
[`PydanticAIVertexHook`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIVertexHook).

Connection fields:
: - **password**: API key
  - **host**: Base URL (optional, e.g. `https://api.openai.com/v1`)
  - **extra** JSON: `{"model": "openai:gpt-6.1-sol",
    "fallback_conn_ids": ["anthropic_prod", "bedrock_dr"]}`; add
    `"model_provider": "openai-chat"` to resolve bare model names on this connection

* **Parameters:**
  * **llm_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Airflow connection ID for the LLM provider.
  * **model_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Model identifier. A name whose segment before the first `:`
    is itself a pydantic-ai provider (e.g. `"openai:gpt-6.1-sol"`) pins the
    platform and is used verbatim -- a plain `:` alone is not enough, since
    some vendors' native model ids contain one of their own (e.g. Bedrock's
    version-suffixed `"us.anthropic.claude-opus-4-6-v1:0"`, which is still a
    *bare* name here). A bare name is resolved against this connection's own
    platform: vendor subclasses ([`PydanticAIAzureHook`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIAzureHook),
    [`PydanticAIBedrockHook`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIBedrockHook), [`PydanticAIVertexHook`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIVertexHook)) each default
    to their own platform via [`model_provider`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.model_provider); the generic connection
    type uses the `model_provider` in its extra, and without one a bare name there
    raises `ValueError` instead of reaching pydantic-ai's own, less actionable
    `Unknown model` error.
    Overrides the model stored in the connection's extra field. Whichever of
    the two configures the primary's model is forwarded (only while still
    bare) down the fallback chain -- see `_resolve_fallback_models()`.
  * **fallback_conn_ids** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Connection IDs to fail over to, in order, when the
    primary provider is unavailable.  Overrides the `fallback_conn_ids`
    list stored in the connection's extra field; pass an empty list to
    disable a chain configured there.  Blank or whitespace-only entries
    (including a trailing blank line from the Fallback Connections textarea)
    are dropped; a chain left entirely blank is treated the same as passing
    `[]`.  Each entry may point at any `pydanticai*` connection type, so
    the chain can span providers (for example OpenAI, then Bedrock).  See
    [`get_conn()`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.get_conn) for the failover semantics and their cost.

#### conn_name_attr *= 'llm_conn_id'*

#### default_conn_name *= 'pydanticai_default'*

#### conn_type *= 'pydanticai'*

#### hook_name *= 'Pydantic AI'*

#### model_provider *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### llm_conn_id

#### model_id *= None*

#### fallback_conn_ids *= None*

#### *classmethod* get_hook(conn_id, hook_params=None)

Return the hook for `conn_id`, built with `hook_params`.

Airflow 3's `BaseHook.get_hook` already takes `hook_params`; Airflow 2's does
not, so this mirrors the Airflow 3 body.

* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) -- if the connection's type is registered to a hook that is not a
  `PydanticAIHook`.

#### *classmethod* get_hook_for_connection(conn, hook_params=None)

Return the hook for an already-fetched `conn`, built with `hook_params`.

Does what [`get_hook()`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.get_hook) does after its lookup, so a caller that holds the
connection does not fetch it a second time.

* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) -- if the connection's type is registered to a hook that is not a
  `PydanticAIHook`.

#### *classmethod* aget_hook(conn_id, hook_params=None)

* **Async:**

Return the hook for `conn_id`, built with `hook_params`, for use inside an async task.

The async counterpart of [`get_hook()`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.get_hook), with the same connection type check and
the connection already cached on the hook. `get_connection` sends to the supervisor
synchronously, which blocks the event loop while another async call is in flight (from
Airflow 3.3.1 it raises `DeadlockImminentError` instead), but only waits its turn from
any other thread, so the lookup runs on the hook's own worker thread.

* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) -- if the connection's type is registered to a hook that is not a
  `PydanticAIHook`.

#### *static* get_ui_field_behaviour()

Return custom field behaviour for the Airflow connection form.

#### get_conn()

Return a configured pydantic-ai `Model`.

Resolution order for this hook's own connection:

1. **Explicit credentials** - when `_get_provider_kwargs()` returns
   a non-empty dict the provider class is instantiated with those kwargs
   and wrapped in a `provider_factory`.
2. **Default resolution** - delegates to pydantic-ai `infer_model`
   which reads standard env vars (`OPENAI_API_KEY`, `AWS_PROFILE`, ...).

A bare `model_id` (one with no recognized platform prefix) is qualified with
this connection's own platform before either of the above -- see the class
docstring's `model_id` entry for the resolution and fallback-forwarding rules.

When `fallback_conn_ids` is configured (on the hook or in the
connection's extra) the resolved models are wrapped in a pydantic-ai
`FallbackModel`, so a provider outage moves to the next connection
*within the same task attempt* instead of failing the task.

Two costs of that wrapping are worth knowing before configuring a long
chain.  A `timeout` in `ModelSettings` is applied by pydantic-ai to
every model in the chain rather than to the chain as a whole, so the
worst-case wait is the timeout multiplied by the number of connections.
And there is no circuit breaker: every call retries the primary first,
so during an outage each task instance pays the primary's timeout again.
Keep the primary's timeout short to bound both.

The resolved model is cached for the lifetime of this hook instance.

#### get_primary_model(model_id=None)

Return the concrete `Model` for this connection, without the fallback chain.

[`get_conn()`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.get_conn) wraps the primary model in a `FallbackModel` when fallback
connections are configured. A caller that needs the provider's own model class
(for the batch methods on `Model`, which a `FallbackModel` does not have) uses
this instead. Every call builds a new model, so one model is never shared across
event loops.

* **Parameters:**
  **model_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Model to build instead of this hook's own. Resolved the same way
  as the hook's `model_id`: a bare name takes this connection's platform.

#### *async* aget_primary_model(model_id=None)

Return the concrete `Model` for this connection, for use inside an async task.

The async counterpart of [`get_primary_model()`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.get_primary_model); the resolution runs on the hook's
own worker thread for the reason given in [`aget_conn()`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.aget_conn).

#### *async* aget_conn()

Return the configured pydantic-ai `Model`, for use inside an async task.

The same model as [`get_conn()`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.get_conn), fallback chain included. Resolving it reads
connections with `get_connection` and `extra_dejson`, and a subclass's
`_get_provider_kwargs()` may read more (Snowflake's builds a `SnowflakeHook`);
each of those sends to the supervisor synchronously, which blocks the event loop while
another async call is in flight (from Airflow 3.3.1 it raises `DeadlockImminentError`
instead), but only waits its turn from any other thread, so the resolution runs on the
hook's own worker thread.

#### ensure_model_ready(\*, timeout=300.0, backend_factory=None)

Block until this connection's local model is loaded, asking the server to load it if needed.

Opt-in, blocks the worker slot, and loads only this hook's own connection. Details and
limits: [Waiting for an Ollama model to load](../../../../../../../self_hosted_models.html.md#self-hosted-models-ensure-model-ready).

* **Parameters:**
  * **timeout** ([*float*](https://docs.python.org/3/builtins/functions.html#float)) -- Seconds to wait for the load request, passed to the backend as is. A backend
    may spend it over several requests.
  * **backend_factory** ([*ModelReadinessBackendFactory*](#airflow.providers.common.ai.hooks.pydantic_ai.ModelReadinessBackendFactory) *|* *None*) -- Callable that takes the keyword arguments `model_name` (the
    resolved name without its provider prefix) and `base_url` (the connection host, or
    `None`) and returns an object with `load()` (see ModelReadinessBackend). When
    given, the model prefix and connection host checks are skipped; a missing model still
    raises `ValueError`. See [Using your own readiness backend](../../../../../../../self_hosted_models.html.md#self-hosted-models-readiness-backend).
* **Raises:**
  * [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) -- If *timeout* is not a positive finite number or no model is configured;
    also from the default `OllamaBackend` when neither the connection host nor the
    `OLLAMA_BASE_URL` environment variable is set, and from `LMStudioBackend` when the
    connection has no host, the model list has an unexpected shape, or no listed model has a
    `key` equal to the model name.
  * [**NotImplementedError**](https://docs.python.org/3/builtins/exceptions.html#NotImplementedError) -- If *backend_factory* is not given and the model's provider
    prefix has no built-in backend (only `ollama` has one).
  * [**TimeoutError**](https://docs.python.org/3/builtins/exceptions.html#TimeoutError) -- If a request times out.
  * **httpx2.TransportError** -- If a request cannot reach the server.
  * **httpx2.HTTPStatusError** -- If the server answers with an error status. The default
    `OllamaBackend` words the message with the model name and the server's error text.

#### create_agent(output_type: [type](https://docs.python.org/3/builtins/functions.html#type)[[OutputT](#airflow.providers.common.ai.hooks.pydantic_ai.OutputT)], \*, instructions: [str](https://docs.python.org/3/builtins/stdtypes.html#str), \*\*agent_kwargs) → pydantic_ai.Agent[[object](https://docs.python.org/3/builtins/functions.html#object), [OutputT](#airflow.providers.common.ai.hooks.pydantic_ai.OutputT)]

#### create_agent(\*, instructions: [str](https://docs.python.org/3/builtins/stdtypes.html#str), \*\*agent_kwargs) → pydantic_ai.Agent[[object](https://docs.python.org/3/builtins/functions.html#object), [str](https://docs.python.org/3/builtins/stdtypes.html#str)]

#### create_agent(output_type: [type](https://docs.python.org/3/builtins/functions.html#type)[[OutputT](#airflow.providers.common.ai.hooks.pydantic_ai.OutputT)], \*, spec_file: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [pathlib.Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path), instructions: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None) = ..., \*\*agent_kwargs) → pydantic_ai.Agent[[object](https://docs.python.org/3/builtins/functions.html#object), [OutputT](#airflow.providers.common.ai.hooks.pydantic_ai.OutputT)]

#### create_agent(\*, spec_file: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [pathlib.Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path), instructions: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None) = ..., \*\*agent_kwargs) → pydantic_ai.Agent[[object](https://docs.python.org/3/builtins/functions.html#object), [str](https://docs.python.org/3/builtins/stdtypes.html#str)]

Create a pydantic-ai Agent configured with this hook's model.

When `[common.ai] otel_export_enabled` is set and the worker has an
OpenTelemetry exporter configured, the agent is instrumented to emit
GenAI spans through Airflow's tracing pipeline. See
[`airflow.providers.common.ai.observability`](../../observability/index.html.md#module-airflow.providers.common.ai.observability).

What each tool returns or raises while it runs passes through Airflow's secret
masker before the model sees it, whichever toolset or capability supplied the
tool: the agent gets a
[`MaskingCapability`](../../utils/toolset_base/index.html.md#airflow.providers.common.ai.utils.toolset_base.MaskingCapability) after
any `capabilities` passed in.

* **Parameters:**
  * **output_type** -- The expected output type from the agent (default: `str`).
  * **instructions** -- System-level instructions for the agent.
    Required when *spec_file* is not given. When *spec_file* is given,
    this value is merged with the instructions in the file; omit it to
    use only the file value.
  * **spec_file** -- Path to a YAML or JSON `AgentSpec` file.  When supplied,
    delegates to `Agent.from_file`. If `model_id` or the connection's
    `model` extra is set, that model is passed to pydantic-ai; otherwise the
    spec file's `model` is used.  A connection that declares
    `fallback_conn_ids` but no `model` raises `ValueError` instead: a model
    resolved from the spec file cannot be wrapped in a fallback chain, so the
    chain would otherwise be dropped silently.
  * **agent_kwargs** -- Additional keyword arguments passed to the Agent constructor.

#### *async* acreate_agent(output_type: [type](https://docs.python.org/3/builtins/functions.html#type)[[OutputT](#airflow.providers.common.ai.hooks.pydantic_ai.OutputT)], \*, instructions: [str](https://docs.python.org/3/builtins/stdtypes.html#str), \*\*agent_kwargs) → pydantic_ai.Agent[[object](https://docs.python.org/3/builtins/functions.html#object), [OutputT](#airflow.providers.common.ai.hooks.pydantic_ai.OutputT)]

#### *async* acreate_agent(\*, instructions: [str](https://docs.python.org/3/builtins/stdtypes.html#str), \*\*agent_kwargs) → pydantic_ai.Agent[[object](https://docs.python.org/3/builtins/functions.html#object), [str](https://docs.python.org/3/builtins/stdtypes.html#str)]

#### *async* acreate_agent(output_type: [type](https://docs.python.org/3/builtins/functions.html#type)[[OutputT](#airflow.providers.common.ai.hooks.pydantic_ai.OutputT)], \*, spec_file: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [pathlib.Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path), instructions: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None) = ..., \*\*agent_kwargs) → pydantic_ai.Agent[[object](https://docs.python.org/3/builtins/functions.html#object), [OutputT](#airflow.providers.common.ai.hooks.pydantic_ai.OutputT)]

#### *async* acreate_agent(\*, spec_file: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [pathlib.Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path), instructions: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None) = ..., \*\*agent_kwargs) → pydantic_ai.Agent[[object](https://docs.python.org/3/builtins/functions.html#object), [str](https://docs.python.org/3/builtins/stdtypes.html#str)]

Create a pydantic-ai Agent configured with this hook's model, for use inside an async task.

The async counterpart of [`create_agent()`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.create_agent), with the same parameters, built on the
hook's own worker thread for the reason given in [`aget_conn()`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.aget_conn). Run the agent with
`await agent.run(...)`.

#### test_connection()

Test connection by resolving the model.

A provider class that cannot be built from the connection's fields is reported as a failure
naming the provider, the fields passed and the provider's `TypeError` text.

Does NOT make an LLM API call - that would be expensive and fail for
reasons unrelated to connectivity (quotas, billing, rate limits).

Every connection in `fallback_conn_ids` is resolved too, so a
misconfigured fallback is reported here rather than discovered during
the outage it was meant to cover.

### *class* airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIAzureHook(llm_conn_id=None, model_id=None, fallback_conn_ids=None, \*\*kwargs)

Bases: [`PydanticAIHook`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook)

Hook for Azure OpenAI via pydantic-ai.

Connection fields:
: - **password**: Azure API key
  - **host**: Azure endpoint (e.g. `https://<resource>.openai.azure.com/openai/v1`)
  - **extra** JSON:
    ```default
    {"model": "azure:gpt-5"}
    ```
  <br/>
    `api_version` must be omitted when the endpoint path ends in `/v1`
    or the host is `*.models.ai.azure.com`. For other endpoints, set it
    here or with `OPENAI_API_VERSION`.

* **Parameters:**
  * **llm_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Airflow connection ID.
  * **model_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Model identifier, e.g. `"azure:gpt-5"`.

#### conn_type *= 'pydanticai_azure'*

#### default_conn_name *= 'pydanticai_azure_default'*

#### hook_name *= 'Pydantic AI (Azure OpenAI)'*

#### model_provider *= 'azure'*

#### *static* get_ui_field_behaviour()

Return custom field behaviour for the Airflow connection form.

### *class* airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIBedrockHook(llm_conn_id=None, model_id=None, fallback_conn_ids=None, \*\*kwargs)

Bases: [`PydanticAIHook`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook)

Hook for AWS Bedrock via pydantic-ai.

Credentials are resolved in order:

1. Bearer token in `extra` (`api_key`, maps to env `AWS_BEARER_TOKEN_BEDROCK`).
   Takes precedence over IAM keys if both are set.
2. IAM keys from `extra` (`aws_access_key_id` + `aws_secret_access_key`,
   optionally `aws_session_token`).
3. Environment-variable / instance-role chain (`AWS_PROFILE`, IAM role, ...)
   when no explicit keys are provided.

Connection fields:
: - **extra** JSON:
    ```default
    {
      "model": "bedrock:us.anthropic.claude-opus-4-5",
      "region_name": "us-east-1",
      "aws_access_key_id": "AKIA...",
      "aws_secret_access_key": "...",
      "aws_session_token": "...",
      "profile_name": "my-aws-profile",
      "api_key": "bearer-token",
      "base_url": "https://custom-bedrock-endpoint",
      "aws_read_timeout": 60.0,
      "aws_connect_timeout": 10.0
    }
    ```
  <br/>
    Leave `aws_access_key_id` / `aws_secret_access_key` and `api_key`
    empty to use the default AWS credential chain.

* **Parameters:**
  * **llm_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Airflow connection ID.
  * **model_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Model identifier, e.g. `"bedrock:us.anthropic.claude-opus-4-5"`.

#### conn_type *= 'pydanticai_bedrock'*

#### default_conn_name *= 'pydanticai_bedrock_default'*

#### hook_name *= 'Pydantic AI (AWS Bedrock)'*

#### model_provider *= 'bedrock'*

#### *static* get_ui_field_behaviour()

Return custom field behaviour for the Airflow connection form.

### *class* airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIVertexHook(llm_conn_id=None, model_id=None, fallback_conn_ids=None, \*\*kwargs)

Bases: [`PydanticAIHook`](#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook)

Hook for Google Vertex AI (or Generative Language API) via pydantic-ai.

Credentials are resolved in order:

1. `service_account_info` (JSON object) in `extra`
   - loaded into a `google.auth.credentials.Credentials`
   object and passed as `credentials` to `GoogleCloudProvider`.
2. `api_key` in `extra` - for Generative Language API (non-Vertex) or
   Vertex API-key auth.
3. Application Default Credentials (`GOOGLE_APPLICATION_CREDENTIALS`,
   `gcloud auth application-default login`, Workload Identity, ...) when
   no explicit credentials are provided.

Connection fields:
: - **extra** JSON:
    ```default
    {
        "model": "google-cloud:gemini-2.5-flash",
        "project": "my-gcp-project",
        "location": "us-central1",
        "service_account_info": {...},
    }
    ```
  <br/>
  Use `"service_account_info"` to embed the service-account JSON directly
  (as an object, not a string path).
  <br/>
  `"vertexai"` is accepted for backward compatibility but has no effect:
  pydantic-ai now selects Vertex AI vs. the Generative Language API from the
  model prefix (`google-cloud:` vs. `google:`) rather than a
  constructor flag, so there is nothing left for this field to control.

A bare `model_id` (or Extra `model`) always defaults to Vertex AI
(`google-cloud:`) -- this default is **not** inferred from which
credential fields are set. `api_key` in `extra` can mean either the
Generative Language API or Vertex API-key auth (see credential order
above), so its presence alone cannot tell the two platforms apart; guessing
would risk silently authenticating against the wrong endpoint. To use the
Generative Language API, set an explicit `google:`-prefixed model id (on
the hook or the connection's `model` extra). `GoogleProvider` accepts only
`api_key` and `base_url` (without a key it reads `GOOGLE_API_KEY`), so on
this connection type that spelling must not set Vertex-only fields
(`project`, `location`, `service_account_info`): they are rejected
(fail closed).

* **Parameters:**
  * **llm_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Airflow connection ID.
  * **model_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Model identifier, e.g. `"google-cloud:gemini-2.5-flash"`. A
    bare name (e.g. `"gemini-2.5-flash"`) defaults to Vertex AI; prefix with
    `google:` for the Generative Language API.

#### conn_type *= 'pydanticai_vertex'*

#### default_conn_name *= 'pydanticai_vertex_default'*

#### hook_name *= 'Pydantic AI (Google Vertex AI)'*

#### model_provider *= 'google-cloud'*

#### *static* get_ui_field_behaviour()

Return custom field behaviour for the Airflow connection form.
