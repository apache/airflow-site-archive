# airflow.providers.common.ai.hooks.llamaindex

Hook for LlamaIndex integration with Airflow connections.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.hooks.llamaindex.LlamaIndexHook(llm_conn_id=None, embed_conn_id=None, \*args, llm_model=None, embed_model=None, embedding_kwargs=None, \*\*kwargs)

Bases: [`airflow.providers.common.compat.sdk.BaseHook`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.BaseHook)

Bridge an Airflow connection to LlamaIndex chat and embedding models.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

The hook resolves credentials (API key, optional API base URL) from the
Airflow connection and returns native LlamaIndex objects ready to pass
to `VectorStoreIndex(..., embed_model=...)`,
`load_index_from_storage(..., embed_model=...)`, or
`index.as_retriever(..., llm=...)`.

LlamaIndex does not ship a universal `init_chat_model` /
`init_embedding_model` equivalent (each vendor is a separate package
under `llama-index-llms-*` / `llama-index-embeddings-*` with its own
constructor kwargs). The hook therefore covers the OpenAI-compatible
surface that matches LlamaIndex's own `resolve_embed_model("default")`
behaviour. For other vendors (Cohere, Bedrock, Vertex, HuggingFace, ...)
instantiate the LlamaIndex class directly in your `@task` and pass it
to the operator's `embed_model=` / `llm=` parameter -- both
`LlamaIndexEmbeddingOperator` and `LlamaIndexRetrievalOperator` accept a pre-built
`BaseEmbedding` / `LLM` instance and bypass the hook in that case.

> **Note:**
> 
> The hook deliberately does **not** mutate LlamaIndex's global
> `Settings` singleton. Operators pass the resolved model directly
> to LlamaIndex constructors so concurrent tasks in the same worker
> don't race on shared state.

> **Note:**
> 
> `get_llm()` and `get_embedding_model()` return LlamaIndex's
> `OpenAI` / `OpenAIEmbedding` classes, which validate `model=`
> client-side against LlamaIndex's OpenAI-only model-name allowlists
> before any request is sent. Pointing **host** at an Ollama or vLLM
> endpoint does not add support for those backends: their model names
> (e.g. `llama3.2`) are never in the OpenAI allowlist, so the call
> still fails on the model name, not on connectivity.
> `get_embedding_model()` raises immediately at construction;
> `get_llm()` defers the error until the first call that reads
> `.metadata` (`.chat()` / `.complete()`); `test_connection()`
> reads it, so it reports such a model name as a failure.

Connection fields:

* **password**: API key passed as `api_key=`.
* **host**: Optional base URL passed as `api_base=`. Only useful for
  an OpenAI-compatible proxy that accepts OpenAI's exact model names
  (e.g. an internal gateway) -- not Ollama or vLLM, whose model
  catalogs are rejected regardless of `host` (see note above).
* **extra** JSON: `{"embed_model": "text-embedding-3-small",
  "llm_model": "gpt-6.1-sol"}` -- default model identifiers stored on the
  connection.

* **Parameters:**
  * **llm_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Airflow connection ID for the LLM provider. Falls
    back to [`default_conn_name`](#airflow.providers.common.ai.hooks.llamaindex.LlamaIndexHook.default_conn_name) (`"llamaindex_default"`) when
    not provided.
  * **embed_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Optional separate Airflow connection ID for the
    embedding provider. Falls back to `llm_conn_id` when not set.
  * **embed_model** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Embedding model name (e.g.
    `"text-embedding-3-small"`). Overrides `extra["embed_model"]`
    on the connection. Passing it positionally (1.0.0 order: `embed_model, llm_model`) is deprecated.
  * **llm_model** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- LLM model name (e.g. `"gpt-6.1-sol"`). Overrides
    `extra["llm_model"]` on the connection. Required when calling
    [`get_llm()`](#airflow.providers.common.ai.hooks.llamaindex.LlamaIndexHook.get_llm). Passing it positionally (1.0.0 order: `embed_model, llm_model`) is deprecated.
  * **embedding_kwargs** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]*  *|* *None*) -- Additional keyword arguments to pass to the embedding
    model constructor without filtering. Connection `api_key` and `api_base`
    values take precedence at the top level, but nested options supported by the
    underlying library can override hook-provided request values, including
    credentials, the model, and the input. Only pass trusted values.

#### conn_name_attr *= 'llm_conn_id'*

#### default_conn_name *= 'llamaindex_default'*

#### conn_type *= 'llamaindex'*

#### hook_name *= 'LlamaIndex'*

#### llm_conn_id

#### embed_conn_id

#### embed_model

#### embedding_kwargs

#### llm_model

#### *static* get_ui_field_behaviour()

Return custom field behaviour for the Airflow connection form.

#### get_embedding_model()

Return a LlamaIndex embedding model configured from the Airflow connection.

Uses `embed_conn_id` (falls back to `llm_conn_id`) for credentials.
Returns an `OpenAIEmbedding` instance; for other vendors,
instantiate the LlamaIndex class directly and pass it to the
operator's `embed_model=` parameter.

#### get_llm()

Return a LlamaIndex LLM configured from the Airflow connection.

Returns an `OpenAI` LLM instance; for other vendors, instantiate
the LlamaIndex class directly and pass it to the operator's `llm=`
parameter.

#### test_connection()

Test connection by resolving the LLM and reading its metadata.

Reading `.metadata` makes LlamaIndex validate the model name against its
OpenAI-only allowlist, so an Ollama or vLLM model name fails here instead of at the
first `.chat()` call. Does NOT make an LLM API call -- that would be expensive and
fail for reasons unrelated to connectivity (quotas, billing, rate limits), so a
revoked API key or an unreachable **host** still passes.
