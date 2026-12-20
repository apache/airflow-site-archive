<a id="howto-operator-llamaindex-retrieval"></a>

# Retrieve context: `LlamaIndexRetrievalOperator`

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../stability.html.md#howto-stability).

Load a persisted LlamaIndex index and run similarity search. Designed to
sit between
[`LlamaIndexEmbeddingOperator`](../_api/airflow/providers/common/ai/operators/llamaindex_embedding/index.html.md#airflow.providers.common.ai.operators.llamaindex_embedding.LlamaIndexEmbeddingOperator)
(which builds the index) and
[`LLMOperator`](../_api/airflow/providers/common/ai/operators/llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator) (which
synthesises an answer from the retrieved chunks).

Passes the embedding model **directly** to
`load_index_from_storage(..., embed_model=...)` -- no LlamaIndex
`Settings` mutation. The embedding model must match the one used when
the index was originally built.

## Basic usage

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llamaindex_hook.py`](https://github.com/apache/airflow/blob/c88d955d0502b15c579e758ea8aeee773e9553f5/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llamaindex_hook.py):

```python
@dag(schedule=None, tags=["example"])
def example_llamaindex_retrieve():
    """Load a persisted index and run similarity search."""

    retrieve = LlamaIndexRetrievalOperator(
        task_id="retrieve",
        query="{{ params.query }}",
        index_persist_dir="/opt/airflow/data/library_index",
        embed_model="text-embedding-3-small",
        llm_conn_id="llamaindex_default",
        top_k=5,
    )

    retrieve


```

`query` is templated, so Dag-run params, XCom, and Variables all flow
through cleanly.

## Cloud-persisted indexes

`index_persist_dir` accepts the same local-path-or-URI shape as
`LlamaIndexEmbeddingOperator.persist_dir`. Pass `persist_conn_id` to point at
the Airflow connection that holds cloud credentials. The operator raises
`FileNotFoundError` with a clear "did you run LlamaIndexEmbeddingOperator first?"
message when the path is missing.

## Bring-your-own embedding model

Same shape as `LlamaIndexEmbeddingOperator`: `embed_model` accepts either a
string model name (OpenAI via the hook) or a pre-built `BaseEmbedding`
instance for non-OpenAI vendors. See the BYO example in
[Embed documents: LlamaIndexEmbeddingOperator](llamaindex_embedding.html.md).

## Parameters

| Parameter | Description |
|---|---|
| `query` | The query string. Templated. |
| `index_persist_dir` | Local path or storage URI pointing at the persisted index.<br/>Templated. |
| `persist_conn_id` | Cloud credentials connection ID for `index_persist_dir` URIs.<br/>Templated. |
| `embed_model` | String model name OR pre-built `BaseEmbedding` instance. Must<br/>match the model used when the index was built. Templated. |
| `llm_conn_id` | Airflow connection ID used when `embed_model` is a string. Falls<br/>back to `LlamaIndexHook.default_conn_name` (`llamaindex_default`)<br/>when `None`. Templated. |
| `embed_conn_id` | Optional separate connection ID for the embedding provider. Falls<br/>back to `llm_conn_id` when `None`. Templated. |
| `embedding_kwargs` | Additional keyword arguments passed to the embedding model constructor<br/>when `embed_model` is a string or omitted. Options such as<br/>`dimensions` must match those used to build the index. Templated, so<br/>binding an upstream task's output resolves to the native dictionary<br/>before execute and preserves typed values such as integer `dimensions`.<br/>Values are forwarded without filtering. Connection credentials take<br/>precedence at the top level, but nested options supported by the underlying<br/>library can override hook-provided request values, including credentials,<br/>the model, and the input. Only pass trusted values. |
| `top_k` | Number of top similarity results to return (default 5). |

> **See also:**
> 
> [llama_index.embeddings.openai.OpenAIEmbedding](https://developers.llamaindex.ai/python/framework-api-reference/embeddings/openai/)
> for valid `embedding_kwargs` keys.

## Output

Returns a dict with:

```default
{
    "query": str,
    "chunks": [
        {
            "text": str,
            "score": float,
            "metadata": dict,
            "node_id": str,
        },
        ...
    ],
}
```
