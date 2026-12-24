# Operators and decorators

## By use case

The common-ai provider ships several operators (and matching `@task` decorators). Use this table
to pick the one that fits your use case:

| Need | Operator | Decorator |
|---|---|---|
| Single prompt → text or structured output | [`LLMOperator`](../_api/airflow/providers/common/ai/operators/llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator) | `@task.llm` |
| Many prompts, ~half the cost, up to 24h turnaround (OpenAI, Anthropic and Gemini batch APIs) | [`LLMBatchOperator`](../_api/airflow/providers/common/ai/operators/llm_batch/index.html.md#airflow.providers.common.ai.operators.llm_batch.LLMBatchOperator) | `@task.llm_batch` |
| Analyze files, prefixes, images, or PDFs with one prompt | [`LLMFileAnalysisOperator`](../_api/airflow/providers/common/ai/operators/llm_file_analysis/index.html.md#airflow.providers.common.ai.operators.llm_file_analysis.LLMFileAnalysisOperator) | `@task.llm_file_analysis` |
| LLM picks which downstream task runs | [`LLMBranchOperator`](../_api/airflow/providers/common/ai/operators/llm_branch/index.html.md#airflow.providers.common.ai.operators.llm_branch.LLMBranchOperator) | `@task.llm_branch` |
| Natural-language → SQL generation (no execution) | [`LLMSQLQueryOperator`](../_api/airflow/providers/common/ai/operators/llm_sql/index.html.md#airflow.providers.common.ai.operators.llm_sql.LLMSQLQueryOperator) | `@task.llm_sql` |
| Compare schemas across data sources and detect drift | [`LLMSchemaCompareOperator`](../_api/airflow/providers/common/ai/operators/llm_schema_compare/index.html.md#airflow.providers.common.ai.operators.llm_schema_compare.LLMSchemaCompareOperator) | `@task.llm_schema_compare` |
| Multi-turn reasoning with tools (DB queries, API calls, etc.) | [`AgentOperator`](../_api/airflow/providers/common/ai/operators/agent/index.html.md#airflow.providers.common.ai.operators.agent.AgentOperator) | `@task.agent` |
| Call one known tool on an MCP server, with no model | [`MCPToolOperator`](../_api/airflow/providers/common/ai/operators/mcp/index.html.md#airflow.providers.common.ai.operators.mcp.MCPToolOperator) |  *(no decorator)* |
| Parse files (PDF, DOCX, CSV, etc.) into document dicts for embedding | [`DocumentLoaderOperator`](../_api/airflow/providers/common/ai/operators/document_loader/index.html.md#airflow.providers.common.ai.operators.document_loader.DocumentLoaderOperator) |  *(no decorator)* |
| Chunk documents and produce embedding vectors | [`LlamaIndexEmbeddingOperator`](../_api/airflow/providers/common/ai/operators/llamaindex_embedding/index.html.md#airflow.providers.common.ai.operators.llamaindex_embedding.LlamaIndexEmbeddingOperator) |  *(no decorator)* |
| Retrieve relevant chunks from a vector index | [`LlamaIndexRetrievalOperator`](../_api/airflow/providers/common/ai/operators/llamaindex_retrieval/index.html.md#airflow.providers.common.ai.operators.llamaindex_retrieval.LlamaIndexRetrievalOperator) |  *(no decorator)* |

**LLMOperator / @task.llm**: stateless, single-turn calls. Use this for classification,
summarization, extraction, or any prompt that produces one response. Supports structured output
via an `output_type` Pydantic model.

**LLMBatchOperator / @task.llm_batch**: many prompts submitted as one provider batch job,
at roughly half the per-token cost with up to a 24-hour turnaround. Unlike every other operator
on this page, results are written to object storage, not XCom (see [Batch processing: LLMBatchOperator](llm_batch.html.md)) -- reach
for this when you have too many prompts to run one-at-a-time economically and can tolerate an
asynchronous turnaround.

**LLMFileAnalysisOperator / @task.llm_file_analysis**: stateless, single-turn file analysis.
Use this when the prompt should reason over file contents or multimodal attachments already chosen
by the Dag author. The operator resolves files via `ObjectStoragePath` and keeps the interaction
read-only.

**AgentOperator / @task.agent**: multi-turn tool-calling loop. The model decides which tools to
invoke and when to stop. Use this when the LLM needs to take actions (query databases, call APIs,
read files) to produce its answer. You configure available tools through `toolsets`.

AgentOperator *works* without toolsets, since pydantic-ai supports tool-less agents for multi-turn
reasoning, but if you don't need tools, `LLMOperator` is simpler and more explicit.

**DocumentLoaderOperator**: framework-agnostic file parsing. Use this to convert files
(text, CSV, JSON, PDF, DOCX, HTML) into `list[dict(text, metadata)]` for downstream embedding.
No AI framework dependency.

## What the operators cover

Use this provider when a Dag needs:

* **Generation, classification, summarization, or structured extraction**:
  [LLMOperator and @task.llm](llm.html.md), with Pydantic-typed output pushed to XCom.
* **Many prompts at half the price**: [LLMBatchOperator and @task.llm_batch](llm_batch.html.md)
  submit prompts as one provider batch job (OpenAI, Anthropic or Gemini), poll in deferrable mode for up to 24
  hours, re-attach on retry instead of paying twice, and land results as JSONL on object storage.
* **Branching on a model's decision**: [LLMBranchOperator](llm_branch.html.md).
* **Agents with tools**: [AgentOperator](agent.html.md) runs a multi-turn agent loop
  in the worker, calling Airflow-defined [toolsets](../toolsets/index.html.md) (SQL, hooks, MCP servers,
  a sandboxed shell and filesystem,
  [Agent Skills](../toolsets/skills.html.md#agent-skills)), optionally collapsed into a single sandboxed
  [code mode](../code_mode.html.md#code-mode) call, with optional human-in-the-loop review and durable step
  replay (if the task retries after a failure, completed steps are replayed from cache
  instead of re-executing). Guardrails from the upstream `pydantic-ai-shields` package
  (`InputGuard`, `OutputGuard`, `ToolGuard`, `CostTracking`) plug into the same agent
  loop (see [Agents with tools: AgentOperator and @task.agent](agent.html.md)).
* **Analyzing files or comparing schemas with an LLM**:
  [LLMFileAnalysisOperator](llm_file_analysis.html.md) reads a file (object storage or
  local) into a prompt; [LLMSchemaCompareOperator](llm_schema_compare.html.md) diffs
  schemas across systems and flags drift a plain equality check would miss.
* **Generating SQL from natural language**:
  [LLMSQLQueryOperator](llm_sql.html.md) returns the generated query via XCom for
  `SQLExecuteQueryOperator` or a downstream task to run; it does not execute the query itself.
* **Document pipelines for RAG**:
  [DocumentLoaderOperator](document_loader.html.md) parses files into structured text
  and metadata, [LlamaIndexEmbeddingOperator](llamaindex_embedding.html.md) embeds it,
  and [LlamaIndexRetrievalOperator](llamaindex_retrieval.html.md) retrieves the closest
  chunks for an [LLMOperator](llm.html.md) prompt (see the table above for the
  full set).

## Operator guides

* [Single prompts](llm.html.md)
* [Branch on an answer](llm_branch.html.md)
* [Analyze files and images](llm_file_analysis.html.md)
* [Natural language to SQL](llm_sql.html.md)
* [Detect schema drift](llm_schema_compare.html.md)
* [Batch processing](llm_batch.html.md)
* [Agents with tools](agent.html.md)
* [Call one MCP tool](mcp.html.md)
