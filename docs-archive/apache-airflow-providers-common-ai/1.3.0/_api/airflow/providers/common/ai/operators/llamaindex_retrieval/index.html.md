# airflow.providers.common.ai.operators.llamaindex_retrieval

Operator for semantic retrieval from a LlamaIndex vector store or persisted index.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.operators.llamaindex_retrieval.LlamaIndexRetrievalOperator(\*, query, index_persist_dir=None, persist_conn_id=None, vector_store=None, embed_model=None, llm_conn_id=None, embed_conn_id=None, embedding_kwargs=None, top_k=5, \*\*kwargs)

Bases: [`airflow.providers.common.compat.sdk.BaseOperator`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.BaseOperator)

Retrieve relevant document chunks from a LlamaIndex vector store or persisted index.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

Searches a LlamaIndex vector store, such as Postgres with pgvector (`vector_store`),
or loads a previously persisted index (from
`LlamaIndexEmbeddingOperator(persist_dir=...)`, `index_persist_dir`), and runs a
similarity search against the provided query. Output is a list of chunks with text,
score, metadata, and node id, ready for downstream synthesis via
[`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).

Passes the embedding model **directly** to the index -- no LlamaIndex
`Settings` mutation, so concurrent tasks in the same worker don't
race on shared state.

* **Parameters:**
  * **query** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- The query string. Supports Jinja templating.
  * **index_persist_dir** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Local path or storage URI (`s3://`,
    `gs://`, ...) pointing at the persisted LlamaIndex index.
    Resolved via [`ObjectStoragePath`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.ObjectStoragePath) when a URI
    scheme is present. Pass this or `vector_store`.
  * **persist_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Airflow connection ID for cloud-storage
    credentials when `index_persist_dir` is a URI.
  * **vector_store** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* *llama_index.core.vector_stores.types.BasePydanticVectorStore* *]*  *|* *None*) -- A function that takes no arguments and returns the LlamaIndex
    vector store to search, such as a `PGVectorStore`: the store
    `LlamaIndexEmbeddingOperator` added the chunks to. The operator calls it when
    the task runs, so a connection read inside it is read then, not when the Dag file
    is parsed. Pass this or `index_persist_dir`.
  * **embed_model** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *llama_index.core.base.embeddings.base.BaseEmbedding* *|* *None*) -- 

    Either:
    * a string model name (e.g. `"text-embedding-3-small"`) -- the
      operator constructs an [`LlamaIndexHook`](../../hooks/llamaindex/index.html.md#airflow.providers.common.ai.hooks.llamaindex.LlamaIndexHook)-backed
      `OpenAIEmbedding` from `llm_conn_id` / `embed_conn_id`, or
    * a pre-built `BaseEmbedding` instance -- bypass the hook for
      non-OpenAI vendors. Must match the embedding model used when
      the index was originally built.

    Templated, so it works with both literal strings and `@task`
    output that builds a custom embedder.
  * **llm_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Airflow connection ID for the embedding API. Falls
    back to `LlamaIndexHook.default_conn_name` when `None`.
    Used only when `embed_model` is a string (or omitted entirely).
  * **embed_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Optional separate Airflow connection ID for the
    embedding provider. Falls back to `llm_conn_id` when `None`.
  * **embedding_kwargs** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]*  *|* *None*) -- Additional keyword arguments passed to the embedding
    model constructor without filtering when `embed_model` is a string or
    omitted. Options that affect vector dimensions must match those used to
    build the index. Nested options supported by the underlying library can
    override hook-provided request values, including credentials, the model,
    and the input. Only pass trusted values.
  * **top_k** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Number of top results to retrieve.

#### template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('query', 'index_persist_dir', 'persist_conn_id', 'embed_model', 'llm_conn_id', 'embed_conn_id',...*

#### query

#### index_persist_dir *= None*

#### persist_conn_id *= None*

#### vector_store *= None*

#### embed_model *= None*

#### llm_conn_id *= None*

#### embed_conn_id *= None*

#### embedding_kwargs

#### top_k *= 5*

#### execute(context)

Derive when creating an operator.

The main method to execute the task. Context is the same dictionary used
as when rendering jinja templates.

Refer to get_template_context for more context.
