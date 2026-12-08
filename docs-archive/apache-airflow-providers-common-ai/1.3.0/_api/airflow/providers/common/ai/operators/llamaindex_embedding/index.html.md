# airflow.providers.common.ai.operators.llamaindex_embedding

Operator for document chunking and embedding via LlamaIndex.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.operators.llamaindex_embedding.LlamaIndexEmbeddingOperator(\*, documents, embed_model=None, llm_conn_id=None, embed_conn_id=None, embedding_kwargs=None, chunk_size=512, chunk_overlap=50, persist_dir=None, persist_conn_id=None, \*\*kwargs)

Bases: [`airflow.providers.common.compat.sdk.BaseOperator`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.BaseOperator)

Chunk documents and produce embedding vectors using LlamaIndex.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

Bridges document loading (e.g.
[`DocumentLoaderOperator`](../document_loader/index.html.md#airflow.providers.common.ai.operators.document_loader.DocumentLoaderOperator)
output) and vector storage (pgvector, Pinecone, Weaviate, ...). Input is
`list[dict]` with `text` and `metadata` keys; output includes the
embedding vectors ready for downstream storage ingest.

The operator calls the embedding model **directly** (and passes it to
`VectorStoreIndex(..., embed_model=...)` when persisting) -- it does
not mutate LlamaIndex's global `Settings` singleton, so concurrent
tasks in the same worker don't race on shared state.

* **Parameters:**
  * **documents** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]* *]*) -- List of dicts with `text` and `metadata` keys,
    typically from `DocumentLoaderOperator` or a `@task`. Templated,
    so binding via `my_loader.output` (XCom direct) resolves to the
    native `list[dict]` before `execute` runs.
  * **embed_model** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *llama_index.core.base.embeddings.base.BaseEmbedding* *|* *None*) -- 

    Either:
    * a string model name (e.g. `"text-embedding-3-small"`) -- the
      operator constructs an [`LlamaIndexHook`](../../hooks/llamaindex/index.html.md#airflow.providers.common.ai.hooks.llamaindex.LlamaIndexHook)-backed
      `OpenAIEmbedding` from `llm_conn_id` / `embed_conn_id`, or
    * a pre-built `BaseEmbedding` instance -- bypass the hook
      entirely for non-OpenAI vendors (e.g.
      `CohereEmbedding(...)`, `BedrockEmbedding(...)`).

    Templated, so it works with both literal strings and `@task`
    output that builds a custom embedder.
  * **llm_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Airflow connection ID for the embedding API. Falls
    back to `LlamaIndexHook.default_conn_name` when `None`.
  * **embed_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Optional separate Airflow connection ID for the
    embedding provider. Falls back to `llm_conn_id` when `None`.
  * **embedding_kwargs** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]*  *|* *None*) -- Additional keyword arguments passed to the embedding
    model constructor without filtering when `embed_model` is a string or
    omitted. Nested options supported by the underlying library can override
    hook-provided request values, including credentials, the model, and the
    input. Only pass trusted values.
  * **chunk_size** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Chunk size for the sentence splitter.
  * **chunk_overlap** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Overlap between chunks.
  * **persist_dir** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Optional path to persist the index. Accepts local
    paths and storage URIs (`s3://`, `gs://`, ...) resolved via
    [`ObjectStoragePath`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.ObjectStoragePath).
  * **persist_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Airflow connection ID for cloud-storage
    credentials when `persist_dir` is a URI.

#### template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('documents', 'embed_model', 'llm_conn_id', 'embed_conn_id', 'embedding_kwargs', 'persist_dir',...*

#### documents

#### embed_model *= None*

#### llm_conn_id *= None*

#### embed_conn_id *= None*

#### embedding_kwargs

#### chunk_size *= 512*

#### chunk_overlap *= 50*

#### persist_dir *= None*

#### persist_conn_id *= None*

#### execute(context)

Derive when creating an operator.

The main method to execute the task. Context is the same dictionary used
as when rendering jinja templates.

Refer to get_template_context for more context.
