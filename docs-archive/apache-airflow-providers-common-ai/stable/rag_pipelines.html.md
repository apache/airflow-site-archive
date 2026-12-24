<a id="howto-rag-pipelines"></a>

# Document and RAG pipelines

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](stability.html.md#howto-stability).

A retrieval pipeline in this provider is three ordinary tasks. [Load documents: DocumentLoaderOperator](operators/document_loader.html.md)
parses files (text, CSV, JSON, PDF, DOCX, HTML) into a list of `{"text", "metadata"}` dicts with
no AI framework involved. [Embed documents: LlamaIndexEmbeddingOperator](operators/llamaindex_embedding.html.md) chunks those documents and
produces embedding vectors. [Retrieve context: LlamaIndexRetrievalOperator](operators/llamaindex_retrieval.html.md) pulls the closest chunks back
out for a question, ready to drop into an [LLMOperator](operators/llm.html.md) prompt. Each step
is a task, so indexing can run on a schedule while querying runs on demand.

The LlamaIndex operators read their embedding and language models from a `llamaindex`
connection. [Using LlamaIndex directly: LlamaIndexHook](hooks/llamaindex.html.md) returns those LlamaIndex objects for use in a plain
`@task` when the operators do not fit.

[Ask questions over a growing PDF corpus](use_cases/ask_questions_over_pdfs.html.md) and [Compare companies' 10-K filings](use_cases/compare_10k_filings.html.md) show the
whole shape end to end.
