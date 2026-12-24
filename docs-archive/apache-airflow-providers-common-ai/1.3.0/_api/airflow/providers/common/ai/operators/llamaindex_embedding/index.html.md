# airflow.providers.common.ai.operators.llamaindex_embedding

Operator for document chunking and embedding via LlamaIndex.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.operators.llamaindex_embedding.LlamaIndexEmbeddingOperator(\*, documents, embed_model=None, llm_conn_id=None, embed_conn_id=None, embedding_kwargs=None, chunk_size=512, chunk_overlap=50, excluded_metadata_keys=\_DEFAULT_EXCLUDED_METADATA_KEYS, persist_dir=None, persist_conn_id=None, vector_store=None, durable=False, durable_batch_size=100, return_vectors=None, \*\*kwargs)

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
embedding vectors ready for downstream storage ingest. With `vector_store`,
the operator also adds the chunks to a LlamaIndex vector store itself.

The operator calls the embedding model **directly** (and passes it to
`VectorStoreIndex(..., embed_model=...)` when persisting) -- it does
not mutate LlamaIndex's global `Settings` singleton, so concurrent
tasks in the same worker don't race on shared state.

* **Parameters:**
  * **documents** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]* *]*) -- List of dicts with `text` and `metadata` keys,
    typically from `DocumentLoaderOperator` or a `@task`. Templated,
    so binding via `my_loader.output` (XCom direct) resolves to the
    native `list[dict]` before `execute` runs. A `document_id` in a
    document's metadata becomes the `ref_doc_id` of each of its chunks, and
    with `vector_store` they replace the chunks the store holds under that ID;
    without one, the `ref_doc_id` is a new random ID on every run.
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
  * **excluded_metadata_keys** ([*collections.abc.Sequence*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*) -- Metadata keys to leave out of the text embedded with
    each chunk. They are also left out of the metadata text an LLM reads from a
    persisted index, so a query engine cannot cite them. Defaults to `content_sha256`,
    `file_size` and `has_text`, which `DocumentLoaderOperator` adds for
    bookkeeping, and `document_id`. A list replaces the default, so name those keys
    too to keep them out; `[]` embeds every key. Every other key is embedded with the
    chunk as a `key: value` line. Left-out keys stay in each chunk's `metadata` in
    the output.
  * **persist_dir** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Optional path to persist the index. Accepts local
    paths and storage URIs (`s3://`, `gs://`, ...) resolved via
    [`ObjectStoragePath`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.ObjectStoragePath). Not with `vector_store`.
  * **persist_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Airflow connection ID for cloud-storage
    credentials when `persist_dir` is a URI.
  * **vector_store** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* *llama_index.core.vector_stores.types.BasePydanticVectorStore* *]*  *|* *None*) -- A function that takes no arguments and returns the LlamaIndex
    vector store to add the chunks to, such as a `PGVectorStore`. The operator
    calls it when the task runs, so a connection read inside it is read then, not
    when the Dag file is parsed. The chunks of a document with a `document_id`
    replace the ones the store holds under that ID: the new chunks are added first,
    then the old ones are deleted, which needs a store that can list and delete
    chunks by ID, as `PGVectorStore` can. Other documents' chunks are added. The
    store must keep each chunk's text. Install the `llama-index-vector-stores-*`
    package for the store. Not with `persist_dir`.
  * **durable** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Whether a retry reuses the batches an earlier attempt already
    embedded instead of embedding them again. Off by default. On Airflow 3.3+ the
    batches are kept in the task state store; before that, in a file under
    `[common.ai] durable_cache_path`. When there is nowhere to keep them, the task
    logs why and embeds without keeping them. The kept batches are deleted once the
    task succeeds.
  * **durable_batch_size** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Number of chunks embedded, and kept, per batch when
    `durable` is on. A retry re-embeds only the batches an earlier attempt did not
    finish. Must be above 0.
  * **return_vectors** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool) *|* *None*) -- Whether each chunk in the output carries its `vector`. By
    default it does unless `vector_store` is given, since the store already holds the
    vectors and they make the output large: over 30 KB of JSON per chunk at 1,536
    dimensions.

#### template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('documents', 'embed_model', 'llm_conn_id', 'embed_conn_id', 'embedding_kwargs', 'persist_dir',...*

#### documents

#### embed_model *= None*

#### llm_conn_id *= None*

#### embed_conn_id *= None*

#### embedding_kwargs

#### chunk_size *= 512*

#### chunk_overlap *= 50*

#### excluded_metadata_keys

#### persist_dir *= None*

#### persist_conn_id *= None*

#### vector_store *= None*

#### durable *= False*

#### durable_batch_size *= 100*

#### return_vectors *= None*

#### execute(context)

Derive when creating an operator.

The main method to execute the task. Context is the same dictionary used
as when rendering jinja templates.

Refer to get_template_context for more context.
