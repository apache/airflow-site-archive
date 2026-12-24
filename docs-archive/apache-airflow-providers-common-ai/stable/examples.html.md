<a id="howto-examples"></a>

# Example Dags

Every operator, decorator and integration has a runnable Dag under
[example_dags](https://github.com/apache/airflow/tree/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags),
listed here by operator. Guides embed the Dags they walk through; the rest link to source.

For what to build rather than how, start at [What you can build](use_cases/index.html.md).

## Single-prompt tasks

| Guide | What it shows |
|---|---|
| [Single prompts: LLMOperator and @task.llm](operators/llm.html.md) | Summarize and extract entities, grade incident severity, and<br/>[triage a queue of support tickets](use_cases/triage_support_tickets.html.md) one mapped<br/>task at a time<br/>([example_llm.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm.py),<br/>[example_llm_classification.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_classification.py),<br/>[example_llm_analysis_pipeline.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_analysis_pipeline.py)). |
| [Branch on an answer: LLMBranchOperator and @task.llm_branch](operators/llm_branch.html.md) | Let the model pick which downstream task runs, and<br/>[route a failed task to rerun, page or ignore](use_cases/route_pipeline_failures.html.md)<br/>with a confidence bar. |
| [Analyze files and images: LLMFileAnalysisOperator and @task.llm_file_analysis](operators/llm_file_analysis.html.md) | `@task.llm_file_analysis` reasoning over files, images, and PDFs. |
| [Detect schema drift: LLMSchemaCompareOperator and @task.llm_schema_compare](operators/llm_schema_compare.html.md) | Compare two schemas and<br/>[block a load when they drifted](use_cases/gate_loads_on_schema_drift.html.md). |
| [Natural language to SQL: LLMSQLQueryOperator and @task.llm_sql](operators/llm_sql.html.md) | `@task.llm_sql` generating SQL from a natural-language question. |

## Batch processing

| Guide | What it shows |
|---|---|
| [Batch processing: LLMBatchOperator](operators/llm_batch.html.md) | [Classify thousands of reviews at half the price](use_cases/classify_reviews_in_bulk.html.md)<br/>through one OpenAI, Anthropic or Gemini batch job, with structured output and results landed on<br/>object storage<br/>([example_llm_batch.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_batch.py)). |

## Agents & tools

| Guide | What it shows |
|---|---|
| [Agents with tools: AgentOperator and @task.agent](operators/agent.html.md) | `AgentOperator` / `@task.agent` multi-turn tool use, durable execution, and pydantic-ai<br/>capabilities<br/>([example_agent.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_agent.py),<br/>[example_agent_durable.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_agent_durable.py),<br/>[example_agent_capabilities.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_agent_capabilities.py)). |
| [Toolsets](toolsets/index.html.md#howto-toolsets) | Loading `SKILL.md` Agent Skills<br/>([example_agent_skills.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_agent_skills.py))<br/>and exposing an Airflow toolset to a LangChain agent, the reverse bridge<br/>([example_langchain_toolset_bridge.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_langchain_toolset_bridge.py)). |
| [MCP server connection](connections/mcp.html.md) | Connecting an agent to an MCP server through an Airflow connection. |
| [Human-in-the-loop (HITL) review for agents](hitl_review.html.md) | Adding a human-in-the-loop review gate to agent output. |
| [Approve an agent's tool calls](tool_approval.html.md) | Pausing an agent before a tool call a person must approve<br/>([example_agent_tool_approval.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_agent_tool_approval.py)). |
| [Research agent with human review](use_cases/research_agent_with_review.html.md) | A LangChain ReAct agent that decides its own tool calls, composed with `LLMOperator` for<br/>report formatting and AIP-90 HITL review<br/>([example_langchain_tool_agent.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_langchain_tool_agent.py)). |
| [Refine a draft within a budget](use_cases/refine_a_draft_within_a_budget.html.md) | An agent and a judge in a task loop that stops when the draft passes or a dollar or token<br/>budget is spent<br/>([example_agent_loop_budget.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_agent_loop_budget.py)). |

## Retrieval & document processing

| Guide | What it shows |
|---|---|
| [Load documents: DocumentLoaderOperator](operators/document_loader.html.md) | Parsing PDF, DOCX, CSV, and JSON into `list[dict]` for embedding. |
| [Using the hook directly: PydanticAIHook](hooks/pydantic_ai.html.md) | Calling `PydanticAIHook` and a pydantic-ai `Agent` directly. |
| [LangChain models: LangChainHook](hooks/langchain.html.md) | `LangChainHook` chat-only, embedding-only, and combined patterns. |
| [Using LlamaIndex directly: LlamaIndexHook](hooks/llamaindex.html.md) | `LlamaIndexHook` plus the embedding and retrieval operators. |

## By use case

Dags written around a job. Each has a page under [What you can build](use_cases/index.html.md) with the Dag
embedded and steps to run it.

| Use case | Source |
|---|---|
| [Ask questions over a growing PDF corpus](use_cases/ask_questions_over_pdfs.html.md) | [example_llamaindex_rag.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llamaindex_rag.py): a weekly indexing Dag<br/>plus an on-demand query Dag, with single-Dag and multi-source variants. |
| [Compare companies' 10-K filings](use_cases/compare_10k_filings.html.md) | [example_llamaindex_10k.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llamaindex_10k.py) and<br/>[example_langchain_10k.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_langchain_10k.py): live SEC EDGAR filings,<br/>per-company retrieval fan-out, human review at both ends. One variant per RAG library. |
| [Monthly report from a survey CSV](use_cases/monthly_report_from_a_csv.html.md) | [example_llm_survey_analysis.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_survey_analysis.py): download,<br/>schema check, generated SQL, email; plus an interactive variant with HITL.<br/>[example_llm_survey_agentic.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_survey_agentic.py) fans a<br/>multi-dimensional question out one SQL query per dimension. |
| [Explain a revenue anomaly](use_cases/explain_revenue_anomaly.html.md) | [example_sandbox_toolset.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_sandbox_toolset.py): an agent with a<br/>read-only warehouse toolset and a sandbox for the arithmetic. |
| [Weekly status report with a hallucination check](use_cases/weekly_status_report.html.md) | [example_aip_progress_tracker.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_aip_progress_tracker.py): the same<br/>report built as a deterministic pipeline with a hallucination check and as one<br/>autonomous agent. |
| [Research agent with human review](use_cases/research_agent_with_review.html.md) | [example_langchain_tool_agent.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_langchain_tool_agent.py): a LangChain<br/>ReAct agent between a question-review gate and a report-approval gate. |

## Reliability

| Guide | What it shows |
|---|---|
| [Retry policies](retry_policies.html.md) | Classifying task failures with an LLM into categories you define, then deriving<br/>retry, fail, or delay from the category; and the same on a decision model with a<br/>confidence bar. Source:<br/>[example_llm_retry_policy.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_retry_policy.py). |
| [Provider fallback](provider_fallback.html.md) | Failing over to another vendor inside one task attempt, and drilling the chain<br/>without waiting for an outage. Source:<br/>[example_llm_fallback.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_fallback.py). |
| [Decision models](decision_models.html.md) | Routing a failure with a model that answers typed questions instead of writing<br/>text, and escalating when its confidence is low. Source:<br/>[example_decision_model.py](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_decision_model.py). |
