# airflow.providers.common.ai.hooks.langchain

Hook for LangChain integration with Airflow connections.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.hooks.langchain.LangChainHook(llm_conn_id=None, embed_conn_id=None, \*args, llm_model=None, embed_model=None, embedding_kwargs=None, \*\*kwargs)

Bases: [`airflow.providers.common.compat.sdk.BaseHook`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.BaseHook)

Bridge an Airflow connection to LangChain chat and embedding models.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

The hook resolves credentials (API key, optional base URL) from the Airflow
connection and returns LangChain model objects via two universal entry-point
functions:

* `langchain.chat_models.init_chat_model()` dispatches to the right
  chat-model vendor based on the model identifier.
* `langchain.embeddings.init_embeddings()` dispatches to the right
  embedding-model vendor based on the model identifier.

Both identifiers use the `provider:name` format
(e.g. `"openai:gpt-6.1-sol"`, `"openai:text-embedding-3-small"`). The hook
forwards the connection's password as `api_key` and its host as
`base_url`, so any provider whose LangChain class accepts those two
keyword arguments works (OpenAI, Anthropic, Groq, Mistral AI, Ollama,
DeepSeek, ...). Providers with bespoke auth (AWS Bedrock, Google Vertex AI /
GenAI, Azure OpenAI, Cohere, HuggingFace) reject these kwargs.

Connection fields:

* **password**: API key passed as `api_key=` to the model constructor.
* **host**: Optional base URL passed as `base_url=` (custom endpoints, Ollama, vLLM).
* **extra** JSON: `{"model": "openai:gpt-6.1-sol", "embed_model": "openai:text-embedding-3-small"}`
  -- default chat and embedding model identifiers.

* **Parameters:**
  * **llm_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Airflow connection ID for the LLM provider. Falls back
    to [`default_conn_name`](#airflow.providers.common.ai.hooks.langchain.LangChainHook.default_conn_name) (`"langchain_default"`) if not provided.
  * **embed_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Optional separate Airflow connection ID for the
    embedding provider. Falls back to `llm_conn_id` when not provided --
    the common case of one provider for both chat and embeddings stays a
    single hook instance.
  * **llm_model** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Chat model identifier in `provider:name` format
    (e.g. `"openai:gpt-6.1-sol"`, `"anthropic:claude-sonnet-5"`).
    Overrides `extra["model"]` on the connection. Passing it positionally
    (1.0.0 order: `llm_model, embed_model`) is deprecated.
  * **embed_model** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Embedding model identifier in `provider:name` format
    (e.g. `"openai:text-embedding-3-small"`). Overrides
    `extra["embed_model"]` on the connection. When `embedding_kwargs`
    supplies `provider` explicitly, use a model name without the provider
    prefix. Passing it positionally (1.0.0 order: `llm_model, embed_model`) is deprecated.
  * **embedding_kwargs** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]*  *|* *None*) -- Additional keyword arguments to pass to the embedding
    model constructor without filtering. Values can override hook-provided
    settings, including the endpoint and credentials. In particular,
    `provider` takes precedence over the provider inferred from
    `embed_model`. When `provider` is set, LangChain treats the entire
    `embed_model` value as the model name rather than parsing a
    `provider:name` identifier. The hook logs a warning when both forms are
    supplied. Connection `api_key` and `base_url` values take precedence
    over the same top-level keys, but the underlying integration may accept
    alternative or nested options that take precedence. Only pass trusted
    values.

#### conn_name_attr *= 'llm_conn_id'*

#### default_conn_name *= 'langchain_default'*

#### conn_type *= 'langchain'*

#### hook_name *= 'LangChain'*

#### llm_conn_id

#### embed_conn_id

#### llm_model

#### embed_model

#### embedding_kwargs

#### *static* get_ui_field_behaviour()

Return custom field behaviour for the Airflow connection form.

#### get_chat_model()

Return a LangChain chat model configured from the Airflow connection.

Dispatch is delegated to `init_chat_model`, which picks the right
vendor class based on the `provider:name` prefix in the model id.

#### get_embedding_model()

Return a LangChain embedding model configured from the Airflow connection.

Dispatch is delegated to `init_embeddings`, which picks the right
vendor class based on the `provider:name` prefix in the model id.
Uses `embed_conn_id` if set (falls back to `llm_conn_id`).

#### test_connection()

Test connection by resolving the chat model.

Validates that the model identifier is valid and the provider can be
instantiated with the supplied credentials. Does NOT make an LLM API
call -- that would be expensive and fail for reasons unrelated to
connectivity (quotas, billing, rate limits).
