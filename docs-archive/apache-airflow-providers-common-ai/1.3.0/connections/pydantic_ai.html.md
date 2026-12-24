<a id="howto-connection-pydanticai"></a>

# Pydantic AI connection

The [Pydantic AI](https://ai.pydantic.dev/) connection type configures access
to LLM providers via the pydantic-ai framework. A single connection type works with
any provider that pydantic-ai supports: OpenAI, Anthropic, Google, Bedrock, Groq,
Mistral, Ollama, vLLM, and others.

## Default Connection IDs

The `PydanticAIHook` uses `pydanticai_default` by default.

## Configuring the Connection

Model
: The model identifier in `provider:model` format. This field appears as a
  dedicated input in the connection form (via `conn-fields`) and stores its
  value in `extra["model"]`.
  <br/>
  Without Default Model Provider (below), the `provider:` prefix is required
  here: this generic connection type has no platform of its own (unlike the
  vendor connection types below), so a bare name (e.g. `gpt-6.1-sol` without
  `openai:`) raises `ValueError` naming this connection.
  <br/>
  Examples: `openai:gpt-6.1-sol`, `anthropic:claude-sonnet-5`,
  `bedrock:us.anthropic.claude-opus-4-6-v1:0`, `google:gemini-2.5-flash`
  <br/>
  See [Anthropic's models overview](https://platform.claude.com/docs/en/about-claude/models/overview#latest-models-comparison)
  for the current list of Claude model IDs across the Claude API, Amazon Bedrock, and Google Cloud.
  See [OpenAI's models reference](https://developers.openai.com/api/docs/models/all)
  for the current list of OpenAI model IDs.
  <br/>
  The model can also be overridden at the hook/operator level via the
  `model_id` parameter.

API Key (Password field)
: The API key for your LLM provider. Required for API-key-based providers
  (OpenAI, Anthropic, Groq, Mistral). Leave empty for providers using
  environment-based auth (Bedrock via `AWS_PROFILE`, Vertex via
  `GOOGLE_APPLICATION_CREDENTIALS`).

Host (optional)
: Base URL for the provider's API. Only needed for custom endpoints. For `ollama:`
  models it can instead come from the `OLLAMA_BASE_URL` environment variable;
  `openai:` models, including the Ollama example below that uses
  `openai:llama3`, read `OPENAI_BASE_URL` instead:
  <br/>
  - Ollama: `http://localhost:11434/v1`
  - vLLM: `http://localhost:8000/v1`
  - Azure OpenAI with an `openai:` model:
    `https://<resource>.openai.azure.com/openai/v1`. For an `azure:` model,
    use the dedicated [Pydantic AI (Azure OpenAI) connection](pydantic_ai_azure.html.md) connection instead.
  - Any OpenAI-compatible API: the base URL of that service
  <br/>
  `openai-codex:` and `openai-chatgpt:` models are rejected when Host is set.
  These providers take no credential from the connection: they authenticate with
  the worker's own Codex CLI or ChatGPT sign-in, which would then be sent to the
  host. To send it there on purpose, for example through a proxy you run, set
  `"allow_ambient_oauth_host": true` in Extra.

Extra (JSON, optional)
: A JSON object with additional configuration. Programmatic users can set the
  model directly in extra:
  <br/>
  ```json
  {"model": "openai:gpt-6.1-sol"}
  ```
  <br/>
  When using the UI, the "Model" field above writes to this same location
  automatically.

Default Model Provider
: The pydantic-ai provider to prefix a bare model name with, e.g.
  `openai-chat`. Stored in `extra["model_provider"]`. With it set, `model_id`
  and the Model field can name a model the way the endpoint does (e.g.
  `claude-sonnet-5-5` instead of `openai-chat:claude-sonnet-5-5`). A name
  that already starts with a provider pydantic-ai recognizes is used as is.
  An unknown provider raises `ValueError` when the model is resolved.
  `@task.llm_batch` applies it the same way, and sends `openai-chat` models
  to its OpenAI adapter.
  <br/>
  The form suggests common providers as you type. The suggestions are not a full
  list: any provider the installed pydantic-ai recognizes is accepted, including
  ones a newer pydantic-ai adds.

Fallback Connections
: Other connection IDs to fail over to, in order, while this provider is
  unavailable. Stored in `extra["fallback_conn_ids"]`. Entries may name any
  `pydanticai` connection type, so one chain can span vendors. See
  [Provider fallback](../provider_fallback.html.md).

## Examples

<a id="conn-example-openai"></a>

### OpenAI

```json
{
    "conn_type": "pydanticai",
    "password": "sk-...",
    "extra": "{\"model\": \"openai:gpt-6.1-sol\"}"
}
```

<a id="conn-example-anthropic"></a>

### Anthropic

```json
{
    "conn_type": "pydanticai",
    "password": "sk-ant-...",
    "extra": "{\"model\": \"anthropic:claude-sonnet-5\"}"
}
```

<a id="conn-example-ollama"></a>

### Ollama (local)

```json
{
    "conn_type": "pydanticai",
    "host": "http://localhost:11434/v1",
    "extra": "{\"model\": \"openai:llama3\"}"
}
```

<a id="conn-example-openai-compatible-gateway"></a>

### OpenAI-compatible gateway

A gateway or proxy that speaks the OpenAI API (LiteLLM, vLLM, an in-house
gateway) often serves models from several vendors and implements only Chat
Completions. Set Default Model Provider to `openai-chat` so DAG code can use the
gateway's own model names:

```json
{
    "conn_type": "pydanticai",
    "host": "https://llm-gateway.example.com/v1",
    "password": "gateway-key",
    "extra": "{\"model_provider\": \"openai-chat\"}"
}
```

```python
@task.llm(llm_conn_id="my_gateway", model_id="claude-sonnet-5-5")
def summarize(text: str) -> str:
    return f"Summarize: {text}"
```

`openai:` resolves to OpenAI's Responses API and `openai-chat:` to Chat
Completions, so pick the one the gateway implements.

A `name:tag` model id such as `llama3:70b` gets the default too. The
exception is a name that is itself a pydantic-ai provider: `mistral:7b` goes
to pydantic-ai's own `mistral` provider, so write it as
`openai-chat:mistral:7b` to send it through the gateway.

<a id="conn-example-bedrock"></a>

### AWS Bedrock

Leave password empty and configure `AWS_PROFILE` or IAM role in the environment:

```json
{
    "conn_type": "pydanticai",
    "extra": "{\"model\": \"bedrock:us.anthropic.claude-opus-4-6-v1:0\"}"
}
```

This still works: the `bedrock:` model prefix and the environment-variable
credential chain are unchanged. For AWS-specific fields with dedicated UI
inputs (region, IAM keys, profile, bearer token, timeouts) instead of raw
`extra` JSON, use the [Pydantic AI (AWS Bedrock) connection](pydantic_ai_bedrock.html.md) connection type.

<a id="conn-example-google"></a>

### Google Vertex AI / Gemini API

Leave password empty and configure `GOOGLE_API_KEY` (or `GEMINI_API_KEY`)
in the environment:

```json
{
    "conn_type": "pydanticai",
    "extra": "{\"model\": \"google:gemini-2.5-flash\"}"
}
```

This connects to the Gemini API (Google AI Studio), not Vertex AI: pydantic-ai's
plain `google:` provider only reads an API key
(`GOOGLE_API_KEY`/`GEMINI_API_KEY`); it does not fall back to
`GOOGLE_APPLICATION_CREDENTIALS` or any other Application Default
Credentials source. For project/location-scoped Vertex AI access (service
account or Application Default Credentials), use the
[Pydantic AI (Google Vertex AI) connection](pydantic_ai_vertex.html.md) connection type with a `google-cloud:` model
prefix instead.

<a id="pydanticai-model-resolution"></a>

## Model Resolution Order

The hook reads the model from these sources in priority order:

1. `model_id` parameter on the hook/operator
2. `model` in the connection's extra JSON (set by the "Model" conn-field in the UI)
3. When this connection is used as a fallback and neither of the above is set, the
   *bare* `model_id` forwarded from the primary connection (see [Provider fallback](../provider_fallback.html.md)) --
   a forwarded name that already pins a platform is not applied here, since it names a
   model of the primary's own platform.
4. With `PydanticAIHook.create_agent(spec_file=...)`, the `model` declared in the
   spec file, when neither `model_id` nor the connection's `model` extra is set. A
   connection that declares
   `fallback_conn_ids` but no model raises instead, because a spec-file model cannot
   be wrapped in a fallback chain (see [Using the hook directly: PydanticAIHook](../hooks/pydantic_ai.html.md)).

Whichever of sources 1-3 supplies the name, a name that already pins a recognized platform
(its segment before the first `:` is itself a pydantic-ai provider) is used verbatim; a
bare name is qualified with this connection's platform. This generic connection type takes
its platform from Default Model Provider (`extra["model_provider"]`); without one, a bare name reaching
this step raises. The spec-file model of source 4 goes to pydantic-ai unchanged, so write it
with its provider prefix.
