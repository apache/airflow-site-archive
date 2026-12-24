# airflow.providers.common.ai.example_dags.example_langchain_10k

SEC 10-K financial analysis -- LangChain RAG with live SEC EDGAR data.

Two production-shaped Dags that demonstrate a multi-company financial
research pipeline using real SEC 10-K filings fetched from the EDGAR
public API: one fetches and indexes filings on a schedule, the other
decomposes a comparison question at runtime and fans out retrieval via
Dynamic Task Mapping.

Filings are fetched from the SEC EDGAR public API (free, no auth
required) using stock ticker symbols.  Any US publicly-traded company
is supported -- configure via the `tickers` Dag parameter.

This is the LangChain counterpart to `example_llamaindex_10k.py`.
Both share the same DAG shape (decompose -> fan-out retrieval -> collect
-> synthesize -> approve) and the same live SEC EDGAR data source,
demonstrating that the framework choice is a swappable implementation
detail while Airflow provides the orchestration.

`example_langchain_10k_index` (weekly schedule):

```text
download_filings (@task, each company's latest 10-K from SEC EDGAR, saved as a file)
    -> load_filings  (DocumentLoaderOperator, mapped x N filings)
    -> check_filings (@task, checked against the 10-K spec, cut into its items)
    -> build_index   (@task, mapped x N companies)
        Uses LangChainHook + RecursiveCharacterTextSplitter + FAISS
```

`example_langchain_10k_analysis` (manual trigger):

```text
analyst_input     (HITLEntryOperator; Airflow 3.1+)
    -> get_question        (@task)
    -> get_tickers         (@task)
    -> decompose_question  (@task.llm, structured output)
    -> extract_sub_questions (@task)
    -> build_retrieval_kwargs (@task)
    -> retrieve             (@task, mapped x N sub-questions)
    -> collect_results      (@task)
    -> synthesize_report    (LLMOperator, UsageLimits + structured output)
    -> format_report        (@task, readable text for reviewer)
    -> review_report        (ApprovalOperator; Airflow 3.1+)
```

**What this makes visible that a notebook hides:**

* The LLM decides how many sub-questions to create -- N is unknown at
  parse time, determined at runtime via Dynamic Task Mapping.
* Each retrieval is an independent task instance: if one company's index
  is unavailable, only that instance retries.
* The synthesis step's token budget (`UsageLimits`) and output schema
  (`AnalysisReport`) are auditable in XCom.
* On Airflow 3.1+, an analyst enters the question and reviews the report
  before it reaches the investment committee. Before 3.1, the question and
  tickers come from the Dag params and the report is left in XCom.
* Each filing is saved under the `filings_path` Dag param and parsed by
  `DocumentLoaderOperator`. A filing already saved is not downloaded again,
  and one that cannot be parsed is skipped and listed in the loader's
  `skipped_files` XCom.
* Each filing is checked against `filings_10k.spec.yaml` before it is
  embedded. A filing without the required metadata or items is held back,
  with the reasons in the task log and in `check_filings`' `held_back`
  XCom, and its company keeps its last good index, instead of having the
  filing's cover pages indexed.

**LangChain-specific components used:**

* `LangChainHook` -- vendor-agnostic model dispatch via `init_embeddings`
* `RecursiveCharacterTextSplitter` -- character-based chunking
* `FAISS` -- in-process vector store (no external server)

**Pattern difference from the LlamaIndex counterpart:**

The LlamaIndex example uses `LlamaIndexEmbeddingOperator` and
`LlamaIndexRetrievalOperator` (dedicated operators).  Here, indexing
and retrieval are plain `@task` functions that call LangChain's FAISS
and RecursiveCharacterTextSplitter directly via `LangChainHook`,
because LangChain does not yet have dedicated Airflow operators.  The
DAG shape is identical; the operator-vs-task distinction is the only
structural difference.

Before running:

1. Install LangChain packages:
   ```default
   pip install langchain langchain-openai langchain-text-splitters \
               langchain-community faiss-cpu
   ```
2. Create an LLM connection `pydanticai_default` for synthesis and
   decomposition, and `langchain_default` for embedding and retrieval.
3. Set the `EDGAR_USER_AGENT` environment variable to your name and email, or
   replace its default below (SEC requires a descriptive User-Agent header on all
   EDGAR API requests).
4. Run `example_langchain_10k_index` once to fetch filings and build
   the sample indexes.
5. Trigger `example_langchain_10k_analysis` to run the query pipeline.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_langchain_10k.LLM_CONN_ID *= 'pydanticai_default'*

### airflow.providers.common.ai.example_dags.example_langchain_10k.LANGCHAIN_CONN_ID *= 'langchain_default'*

### airflow.providers.common.ai.example_dags.example_langchain_10k.EMBEDDING_MODEL *= 'openai:text-embedding-3-small'*

### airflow.providers.common.ai.example_dags.example_langchain_10k.INDEX_BASE_DIR *= '/opt/airflow/data/indexes/10k_langchain'*

### airflow.providers.common.ai.example_dags.example_langchain_10k.FILINGS_PATH *= '/opt/airflow/data/filings/10k'*

### airflow.providers.common.ai.example_dags.example_langchain_10k.DEFAULT_TICKERS *= 'AAPL,MSFT,UBER,LYFT,AMZN'*

### airflow.providers.common.ai.example_dags.example_langchain_10k.SPEC

### airflow.providers.common.ai.example_dags.example_langchain_10k.EDGAR_USER_AGENT

### *class* airflow.providers.common.ai.example_dags.example_langchain_10k.SubQuestion(/, \*\*data)

Bases: `pydantic.BaseModel`

One sub-question targeting a specific company.

#### sub_question *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### ticker *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

### *class* airflow.providers.common.ai.example_dags.example_langchain_10k.DecomposedQuestion(/, \*\*data)

Bases: `pydantic.BaseModel`

LLM-produced decomposition of the analyst's question.

#### sub_questions *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[SubQuestion](#airflow.providers.common.ai.example_dags.example_langchain_10k.SubQuestion)]*

### *class* airflow.providers.common.ai.example_dags.example_langchain_10k.AnalysisReport(/, \*\*data)

Bases: `pydantic.BaseModel`

Structured financial comparison report.

#### executive_summary *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### company_findings *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[dict](https://docs.python.org/3/builtins/stdtypes.html#dict)]*

#### key_risks *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

#### recommendations *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

### airflow.providers.common.ai.example_dags.example_langchain_10k.DECOMPOSE_SYSTEM_PROMPT *= "You are a financial research assistant. Given a comparison question and a list of companies...*

### airflow.providers.common.ai.example_dags.example_langchain_10k.SYNTHESIS_SYSTEM_PROMPT *= "You are a senior financial analyst. Given retrieval results from multiple companies' 10-K...*

### airflow.providers.common.ai.example_dags.example_langchain_10k.DEFAULT_QUESTION *= 'Compare the risk factors and revenue trends across these companies. Which company faces the...*

### airflow.providers.common.ai.example_dags.example_langchain_10k.example_langchain_10k_index()

Fetch 10-K filings from SEC EDGAR and build per-company FAISS indexes.

Runs weekly to refresh indexes when new filings arrive.  Each company
gets its own persisted FAISS index via Dynamic Task Mapping.

Task graph:

```default
download_filings (@task, each company's latest 10-K from SEC EDGAR, saved as a file)
    -> load_filings  (DocumentLoaderOperator x N filings)
    -> check_filings (@task, checked against the 10-K spec, cut into its items)
    -> build_index   (@task x N companies, LangChain FAISS)
```

### airflow.providers.common.ai.example_dags.example_langchain_10k.example_langchain_10k_analysis()

Multi-company financial comparison via LLM-driven sub-question decomposition.

An analyst submits a comparison question.  The LLM decomposes it into
company-specific sub-questions (N decided at runtime), each sub-question
retrieves from the appropriate company's FAISS index in parallel via
Dynamic Task Mapping, and the results are synthesized into a structured
report for human review.

On Airflow 3.1+ the analyst enters the question and approves the report in the UI.
Before 3.1 the question comes from the Dag params and the report is left in XCom.

Task graph:

```default
analyst_input     (HITLEntryOperator, tickers + question; Airflow 3.1+)
    -> get_question        (@task)
    -> get_tickers         (@task)
    -> decompose_question  (@task.llm, structured output)
    -> extract_sub_questions (@task)
    -> build_retrieval_kwargs (@task)
    -> retrieve             (@task x N, LangChain FAISS)
    -> collect_results      (@task)
    -> synthesize_report    (LLMOperator, UsageLimits + AnalysisReport)
    -> format_report        (@task, readable text for reviewer)
    -> review_report        (ApprovalOperator; Airflow 3.1+)
```
