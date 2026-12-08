<a id="howto-connection-langchain"></a>

# LangChain connection

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../stability.html.md#howto-stability).

The `langchain` connection type configures access to LLM providers via
[LangChain](https://python.langchain.com/)'s universal
`init_chat_model` / `init_embeddings` entry points. It backs
[`LangChainHook`](../_api/airflow/providers/common/ai/hooks/langchain/index.html.md#airflow.providers.common.ai.hooks.langchain.LangChainHook) (see
[LangChain models: LangChainHook](../hooks/langchain.html.md) for hook usage and installation instructions).

## Default Connection IDs

The `LangChainHook` uses `langchain_default` by default.

## Configuring the Connection

Chat Model (Extra field)
: Chat model identifier in `provider:name` format, dispatched via
  `langchain.chat_models.init_chat_model` (e.g. `openai:gpt-6.1-sol`,
  `anthropic:claude-sonnet-5`). This field appears as a dedicated input
  in the connection form (via `conn-fields`) and stores its value in
  `extra["model"]`.

Embedding Model (Extra field)
: Embedding model identifier in `provider:name` format, dispatched via
  `langchain.embeddings.init_embeddings` (e.g.
  `openai:text-embedding-3-small`). This field appears as a dedicated
  input in the connection form (via `conn-fields`) and stores its value
  in `extra["embed_model"]`.

API Key (Password field)
: The API key for your LLM provider, passed as `api_key=` to
  `init_chat_model` / `init_embeddings`.

Host (optional)
: Optional base URL, passed as `base_url=` (custom OpenAI-compatible
  endpoints, Ollama, vLLM).

The `schema`, `port`, and `login` fields are hidden in the connection
form; they are not used by this connection type.

<a id="langchain-supported-providers"></a>

## Supported providers

The hook forwards two values to LangChain: the connection's password as
`api_key` and its host as `base_url`. Any provider whose LangChain model
class accepts those two keyword arguments works. Providers whose classes
expect their own credential shape (AWS Bedrock, Google Vertex AI and GenAI,
Azure OpenAI, Cohere, HuggingFace) reject these kwargs and are not usable
through this connection type. See [Supported services](../supported_services.html.md) for the
current list of providers this connection type reaches.

## Model resolution order

Both `get_chat_model()` and `get_embedding_model()` resolve the model
identifier from, in order:

1. The `llm_model` / `embed_model` constructor argument on `LangChainHook`.
2. `extra["model"]` / `extra["embed_model"]` on the connection.

If neither is set, the hook raises a `ValueError` when the model is needed.

## Examples

**OpenAI (chat and embeddings)**

```json
{
    "conn_type": "langchain",
    "password": "sk-...",
    "extra": "{\"model\": \"openai:gpt-6.1-sol\", \"embed_model\": \"openai:text-embedding-3-small\"}"
}
```

**Anthropic (chat only)**

```json
{
    "conn_type": "langchain",
    "password": "sk-ant-...",
    "extra": "{\"model\": \"anthropic:claude-sonnet-5\"}"
}
```

**Ollama (local, custom endpoint)**

```json
{
    "conn_type": "langchain",
    "host": "http://localhost:11434/v1",
    "extra": "{\"model\": \"ollama:llama3\"}"
}
```
