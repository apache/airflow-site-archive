# Compare companies' 10-K filings

An analyst wants to know which of several companies carries the most concentrated risk and
which is growing fastest, grounded in the filings rather than the model's memory. A weekly
Dag saves each company's latest 10-K from SEC EDGAR as a file, loads it with
`DocumentLoaderOperator`, checks it against a document spec, and indexes the items the
spec requires. An on-demand Dag has the model split the question per company, retrieves against each index in its own task so a missing
index retries alone, and writes a structured report. On Airflow 3.1+, a human edits the
question on the way in and approves the report on the way out.

Two variants build the same graph: LlamaIndex operators, or LangChain with FAISS.

## What this demonstrates

* [Load documents: DocumentLoaderOperator](../operators/document_loader.html.md) -- one mapped task per filing parses its HTML. A
  filing saved by an earlier run is not downloaded again, and one that cannot be parsed is
  skipped and listed in the `skipped_files` XCom.
* [Embed documents: LlamaIndexEmbeddingOperator](../operators/llamaindex_embedding.html.md) and
  [Retrieve context: LlamaIndexRetrievalOperator](../operators/llamaindex_retrieval.html.md) -- index per ticker on a schedule, retrieve
  per sub-question on demand.
* [Single prompts: LLMOperator and @task.llm](../operators/llm.html.md) -- `@task.llm` with structured output for decomposition, and
  `LLMOperator` bounded by `UsageLimits` for synthesis.
* [Mapped tasks](https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html) -- the model decides
  how many sub-questions there are; the Dag maps over them at runtime.
* [Human in the Loop (HITL) Operators](https://airflow.apache.org/docs/apache-airflow-providers-standard/stable/operators/hitl.html) -- `HITLEntryOperator` on the
  way in, `ApprovalOperator` on the way out (Airflow 3.1+).
* [LangChain models: LangChainHook](../hooks/langchain.html.md) -- the LangChain variant does indexing and retrieval in plain
  `@task` functions over `LangChainHook` and FAISS.
* A document spec, `filings_10k.spec.yaml`, read by `document_spec.py` -- where filings
  come from (its `source` section, which `sec_edgar.py` follows), the metadata each filing
  must carry, and the items (Business, Risk Factors, MD&A, Financial Statements) it must
  contain. A filing that breaks it is held back, with the reasons in the task log and in
  `check_filings`' `held_back` XCom, and its company keeps its last good index instead of
  having the filing's cover pages indexed.

## Run it

1. Install the provider with the LlamaIndex extra (or `langchain` for the other
   variant):
   ```bash
   pip install "apache-airflow-providers-common-ai[openai,llamaindex]"
   ```
2. Create a `llamaindex` connection named `llamaindex_default` for embedding and
   retrieval (see [LlamaIndex connection](../connections/llamaindex.html.md)); `pydanticai_default` does
   decomposition and synthesis.
3. Set the `EDGAR_USER_AGENT` environment variable to your name and email, or replace its
   default in the example Dag. SEC requires a contact address on every EDGAR request. No API
   key is needed.
4. Run the indexing Dag once, then trigger the analysis:
   ```bash
   airflow dags test example_llamaindex_10k_index
   airflow dags test example_llamaindex_10k_analysis
   ```

On Airflow 3.1+ the analysis run pauses at `analyst_input`, where the analyst enters the
question and tickers, and at `review_report`. Answer both from Required Actions in the UI
(see the note on [What you can build](index.html.md)). The analysis Dag's params aren't used on 3.1+. On earlier
versions its question and tickers come from its params (`--conf '{"question": "..."}'`
with `airflow dags test`), and the run finishes without the review step. The
`synthesize_report` XCom holds the `AnalysisReport`.

The Dags share only the index path `INDEX_BASE_DIR/<lowercased ticker>`, so index a
ticker before analyzing it. Filings are saved under the index Dag's `filings_path` param,
one file per filing at `<CIK>/<accession number>/<document>`. The default is a local
folder; when tasks run on more than one machine, use object storage, such as
`s3://aws_default@bucket/filings/10k`, so the task that loads a filing can read what the
task that saved it wrote.

## The document spec

Every filing is fetched and checked as this file says. Its `source` section says what to
fetch from EDGAR; the rest says what each filing must carry and contain:

```yaml

# The rules for 10-K filings, kept apart from the Dag code and used by the 10-K examples. It covers
# complete annual reports, 10-K and 10-KT. A 10-K/A often holds only Part III or exhibits, so
# amendments need a spec of their own. Validated by DocumentSpec in document_spec.py.
---
document_type: form_10k
version: "0.2"  # quoted, so YAML keeps it a string

# Where the 10-K examples fetch filings from: the latest filing of these forms on SEC EDGAR, with
# EDGAR's fields filling the metadata below. What to fetch is kept apart from what to accept
# (vocabularies), so changing one cannot change the other. The checks don't read this section.
source:
  sec_edgar:
    forms: ["10-K", "10-KT"]
    metadata: {form_type: form, fiscal_period_end: reportDate, filing_date: filingDate}

# Metadata every filing must carry. The SEC identifies a filer by its CIK and the period by the
# date the fiscal year ended; the ticker is for the label, since tickers change.
required_metadata: [cik, ticker, fiscal_period_end, form_type]

# Allowed values for metadata fields. A 10-KT is the annual report for a changed fiscal year end.
vocabularies:
  form_type: ["10-K", "10-KT"]

# Items every filing must contain, from the SEC's Form 10-K. The 10-K examples embed these items.
# A filer may title an item another way, as ServiceNow titles Item 8; other_titles lists those.
required_sections:
  - {item: "1", title: Business}
  - {item: "1A", title: Risk Factors}
  - item: "7"
    title: "Management's Discussion and Analysis of Financial Condition and Results of Operations"
  - item: "8"
    title: Financial Statements and Supplementary Data
    other_titles: [Consolidated Financial Statements and Supplementary Data]

# An item counts only when its text is at least this long. That rules out a table of contents
# line, and an item that only points elsewhere: a row of a cross-reference index, such as
# Intel's "| Item 7. | Management's Discussion and Analysis ... | Pages 18-29 |", or one sentence,
# such as NVIDIA's Item 8, "The information required by this Item is set forth in our Consolidated
# Financial Statements ...". Those run to a few hundred characters; the items of a large
# company's 10-K run to well over 10,000. An item that is short even when written out, such as
# Item 7A, on market risk (Lyft's is 1,823 characters), sets its own min_chars.
min_section_chars: 2000

# How chunks are labeled for embedding, so similar filings from different years stay apart.
chunk_label: "{ticker} | {form_type} | fiscal year ended {fiscal_period_end}"
```

Raise `version` when you change the rules. The indexes don't record it yet: a company whose
new filing is held back keeps the index built under the earlier version, and nothing in that
index says so.

## The indexing Dag

Weekly: one task saves the filings, one mapped `DocumentLoaderOperator` per filing parses
them, one task checks them against the spec, and one mapped `LlamaIndexEmbeddingOperator`
per ticker indexes the items:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llamaindex_10k.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llamaindex_10k.py):

```python
@dag(
    schedule="@weekly",
    start_date=datetime(2025, 1, 1),
    catchup=False,
    params={
        "tickers": Param(
            DEFAULT_TICKERS,
            type="string",
            description="Comma-separated stock tickers to fetch and index (e.g. AAPL,MSFT,UBER)",
        ),
        "filings_path": Param(
            FILINGS_PATH,
            type="string",
            description="Folder or object storage path where filings are saved, one file per filing",
        ),
    },
    tags=["example", "llamaindex", "10k"],
)
def example_llamaindex_10k_index():
    """
    Fetch 10-K filings from SEC EDGAR and build per-company vector indexes.

    Runs weekly to refresh indexes when new filings arrive.  Each company
    gets its own persisted index via Dynamic Task Mapping.

    Task graph::

        download_filings (@task, each company's latest 10-K from SEC EDGAR, saved as a file)
            -> load_filings  (DocumentLoaderOperator x N filings)
            -> check_filings (@task, checked against the 10-K spec, cut into its items)
            -> build_index   (LlamaIndexEmbeddingOperator x N companies)
    """

    # [START 10k_index_dtm]
    @task
    def download_filings(params: dict) -> list[dict]:
        tickers = [t.strip().upper() for t in params["tickers"].split(",") if t.strip()]
        return [download_filing(ticker, params["filings_path"], SPEC, EDGAR_USER_AGENT) for ticker in tickers]

    # One task per filing. A file that cannot be parsed is skipped and listed in the
    # ``skipped_files`` XCom; a stray byte that is not UTF-8 is replaced rather than failing it.
    load_filings = DocumentLoaderOperator.partial(
        task_id="load_filings",
        encoding_errors="replace",
        on_file_error="skip",
    ).expand_kwargs(download_filings())

    @task
    def check_filings(loaded: list[list[dict]], ti) -> list[dict]:
        result, held_back = [], []
        for documents in loaded:
            # A company whose filing was skipped or breaks the spec is left out, so it keeps its
            # last good index.
            if not documents:
                continue
            check = check_filing(documents, SPEC)
            if check.held_back:
                held_back += [
                    {
                        "ticker": documents[0]["metadata"].get("ticker"),
                        "file_name": file_name,
                        "reasons": reasons,
                    }
                    for file_name, reasons in check.held_back.items()
                ]
            else:
                ticker = documents[0]["metadata"]["ticker"]
                result.append(
                    {"documents": check.passed, "persist_dir": f"{INDEX_BASE_DIR}/{ticker.lower()}"}
                )
        # Why each filing was held back, to read without opening the task log.
        ti.xcom_push(key="held_back", value=held_back)
        return result

    LlamaIndexEmbeddingOperator.partial(
        task_id="build_index",
        embed_model="text-embedding-3-small",
        llm_conn_id=LLAMAINDEX_CONN_ID,
        chunk_size=512,
        chunk_overlap=50,
    ).expand_kwargs(check_filings(load_filings.output))
    # [END 10k_index_dtm]


```

## The analysis Dag

The output types come first. `DecomposedQuestion` is what the model returns from the
decomposition step, and `AnalysisReport` is what the reviewer approves:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llamaindex_10k.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llamaindex_10k.py):

```python


class SubQuestion(BaseModel):
    """One sub-question targeting a specific company."""

    sub_question: str
    ticker: str


class DecomposedQuestion(BaseModel):
    """LLM-produced decomposition of the analyst's question."""

    sub_questions: list[SubQuestion]


class AnalysisReport(BaseModel):
    """Structured financial comparison report."""

    executive_summary: str
    company_findings: list[dict]
    key_risks: list[str]
    recommendations: list[str]


```

The Dag itself:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llamaindex_10k.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llamaindex_10k.py):

```python
@dag(
    schedule=None,
    catchup=False,
    params={
        "tickers": Param(
            DEFAULT_TICKERS,
            type="string",
            description=(
                "Comma-separated stock tickers (must match indexed companies). Used only before "
                "Airflow 3.1; on 3.1+ the analyst enters them in Required Actions."
            ),
        ),
        "question": Param(
            DEFAULT_QUESTION,
            type="string",
            description=(
                "Financial comparison question. Used only before Airflow 3.1; "
                "on 3.1+ the analyst enters it in Required Actions."
            ),
        ),
    },
    tags=["example", "llamaindex", "10k"],
)
def example_llamaindex_10k_analysis():
    """
    Multi-company financial comparison via LLM-driven sub-question decomposition.

    An analyst submits a comparison question.  The LLM decomposes it into
    company-specific sub-questions (N decided at runtime), each sub-question
    retrieves from the appropriate company's vector index in parallel via
    Dynamic Task Mapping, and the results are synthesized into a structured
    report for human review.

    On Airflow 3.1+ the analyst enters the question and approves the report in the UI.
    Before 3.1 the question comes from the Dag params and the report is left in XCom.

    Task graph::

        analyst_input     (HITLEntryOperator, tickers + question; Airflow 3.1+)
            -> get_question        (@task)
            -> get_tickers         (@task)
            -> decompose_question  (@task.llm, structured output)
            -> extract_sub_questions (@task)
            -> build_retrieval_kwargs (@task)
            -> retrieve             (LlamaIndexRetrievalOperator x N, DTM)
            -> collect_results      (@task)
            -> synthesize_report    (LLMOperator, UsageLimits + AnalysisReport)
            -> format_report        (@task, readable text for reviewer)
            -> review_report        (ApprovalOperator; Airflow 3.1+)
    """

    # ------------------------------------------------------------------
    # Step 1: Analyst submits the comparison question via HITL.
    # ------------------------------------------------------------------
    # [START 10k_hitl_entry]
    analyst_response = None
    if AIRFLOW_V_3_1_PLUS:
        analyst_input = HITLEntryOperator(
            task_id="analyst_input",
            subject="Enter a 10-K comparison question",
            params={
                "tickers": Param(
                    DEFAULT_TICKERS,
                    type="string",
                    description="Comma-separated stock tickers to compare (must match indexed companies)",
                ),
                "question": Param(
                    DEFAULT_QUESTION,
                    type="string",
                    description="Financial comparison question across the selected companies",
                ),
            },
            response_timeout=timedelta(hours=1),
        )
        analyst_response = analyst_input.output
    # [END 10k_hitl_entry]

    @task
    def get_question(hitl_response: dict | None, **context) -> str:
        if hitl_response:
            return hitl_response["params_input"]["question"]
        return context["params"]["question"]

    question = get_question(analyst_response)

    @task
    def get_tickers(hitl_response: dict | None, **context) -> str:
        if hitl_response:
            return hitl_response["params_input"]["tickers"]
        return context["params"]["tickers"]

    tickers = get_tickers(analyst_response)

    # ------------------------------------------------------------------
    # Step 2: LLM decomposes the question into company-specific
    # sub-questions.  N is decided by the LLM at runtime -- this is the
    # dynamic adaptation that a static Dag cannot express.
    # ------------------------------------------------------------------
    # [START 10k_decompose]
    @task.llm(
        llm_conn_id=LLM_CONN_ID,
        system_prompt=DECOMPOSE_SYSTEM_PROMPT,
        output_type=DecomposedQuestion,
        # Push the structured output to XCom as a dict so the example runs on
        # every supported Airflow version (the model-instance form needs 3.3+).
        serialize_output=True,
    )
    def decompose_question(question: str, tickers: str) -> str:
        return (
            f"Decompose this question into company-specific sub-questions.\n"
            f"Available companies (by ticker): {tickers}\n\n"
            f"Question: {question}"
        )

    decomposed = decompose_question(question, tickers)
    # [END 10k_decompose]

    @task
    def extract_sub_questions(decomposed: dict) -> list[dict]:
        return decomposed["sub_questions"]

    sub_questions = extract_sub_questions(decomposed)

    # ------------------------------------------------------------------
    # Step 3: Map sub-questions to LlamaIndexRetrievalOperator kwargs.
    # Each sub-question targets a specific company's pre-built index.
    # ------------------------------------------------------------------
    @task
    def build_retrieval_kwargs(sub_questions: list[dict]) -> list[dict]:
        return [
            {
                "query": sq["sub_question"],
                "index_persist_dir": f"{INDEX_BASE_DIR}/{sq['ticker'].lower()}",
            }
            for sq in sub_questions
        ]

    retrieval_kwargs = build_retrieval_kwargs(sub_questions)

    # ------------------------------------------------------------------
    # Step 4: Retrieve relevant chunks for each sub-question.
    # Dynamic Task Mapping fans out one LlamaIndexRetrievalOperator
    # per sub-question, each targeting the company's vector index.
    # ------------------------------------------------------------------
    # [START 10k_dtm_retrieval]
    retrieval_results = LlamaIndexRetrievalOperator.partial(
        task_id="retrieve",
        embed_model="text-embedding-3-small",
        llm_conn_id=LLAMAINDEX_CONN_ID,
        top_k=5,
    ).expand_kwargs(retrieval_kwargs)
    # [END 10k_dtm_retrieval]

    # ------------------------------------------------------------------
    # Step 5: Collect all retrieval results into a single context.
    # Mapped outputs preserve input order, so zip with sub_questions
    # re-associates each result with its company.
    # ------------------------------------------------------------------
    @task
    def collect_results(sub_questions: list[dict], results: list[dict]) -> str:
        sections = []
        for sq, r in zip(sub_questions, results):
            chunks_text = "\n".join(
                f"  [{i + 1}] (score {c.get('score') or 0.0:.2f}) {c['text']}"
                for i, c in enumerate(r["chunks"])
            )
            sections.append(f"## {sq['ticker']} -- {sq['sub_question']}\n{chunks_text}")
        return "\n\n".join(sections)

    collected = collect_results(sub_questions, retrieval_results.output)

    # ------------------------------------------------------------------
    # Step 6: Synthesize a structured comparison report.
    # UsageLimits caps the token spend; output_type=AnalysisReport
    # enforces the Pydantic schema on the LLM response.
    # ------------------------------------------------------------------
    # [START 10k_synthesis]
    synthesize = LLMOperator(
        task_id="synthesize_report",
        llm_conn_id=LLM_CONN_ID,
        system_prompt=SYNTHESIS_SYSTEM_PROMPT,
        prompt="""\
Synthesize a cross-company financial comparison from these retrieval results.
Cite specific data points and scores.

{{ ti.xcom_pull(task_ids='collect_results') }}""",
        output_type=AnalysisReport,
        serialize_output=True,
        usage_limits=UsageLimits(
            request_limit=10,
            input_tokens_limit=50_000,
            output_tokens_limit=16_000,
        ),
    )
    # [END 10k_synthesis]
    collected >> synthesize

    # ------------------------------------------------------------------
    # Step 7: Format the structured report into readable text for the
    # human reviewer.  The LLM produced a dict (via output_type=
    # AnalysisReport with serialize_output); this task renders it as clean prose.
    # ------------------------------------------------------------------
    @task
    def format_report(report: dict) -> str:
        lines = [f"# Executive Summary\n\n{report['executive_summary']}"]

        if report.get("company_findings"):
            lines.append("\n# Company Findings")
            for finding in report["company_findings"]:
                company = finding.get("company") or finding.get("ticker", "Unknown")
                lines.append(f"\n## {company}")
                for key, value in finding.items():
                    if key not in ("company", "ticker"):
                        lines.append(f"- **{key}**: {value}")

        if report.get("key_risks"):
            lines.append("\n# Key Risks")
            for risk in report["key_risks"]:
                lines.append(f"- {risk}")

        if report.get("recommendations"):
            lines.append("\n# Recommendations")
            for rec in report["recommendations"]:
                lines.append(f"- {rec}")

        return "\n".join(lines)

    review_body = format_report(synthesize.output)

    # ------------------------------------------------------------------
    # Step 8: Analyst reviews the report before it reaches the
    # investment committee.
    # ------------------------------------------------------------------
    # [START 10k_hitl_approval]
    if AIRFLOW_V_3_1_PLUS:
        ApprovalOperator(
            task_id="review_report",
            subject="Review 10-K comparison report before sharing",
            body=review_body,
            response_timeout=timedelta(hours=24),
        )
    # [END 10k_hitl_approval]


```

Decomposition is the step to notice: the model returns a list and the Dag maps retrieval
over it, so the model decides at runtime how many tasks run, each with its own log and
retries.

## Adapting it

* Change `DEFAULT_TICKERS`, or pass `tickers` as a param of the index Dag. The analysis
  Dag takes them as a param only before Airflow 3.1; on 3.1+ the analyst enters them. Any
  US-listed company works; EDGAR resolves the ticker.
* Replace `download_filings` with your own document source: save each document as a file
  and pass the metadata the spec requires as the loader's `metadata_fields`. The spec check
  runs in `check_filings`, so nothing unchecked is embedded. PDF and DOCX files work the same
  way as HTML once the provider's `pdf` or `docx` extra is installed, such as
  `apache-airflow-providers-common-ai[openai,llamaindex,pdf]`. Without it, every
  `load_filings` task fails, even with `on_file_error="skip"`: a missing extra is not a
  problem with the file.
* Edit `filings_10k.spec.yaml` to require other items, such as `Item 1C. Cybersecurity`; the
  examples embed whichever items the spec requires. An item must be written out in the filing,
  under the Form 10-K's title or one the spec lists in `other_titles`, or the whole filing is
  held back. An item that only points elsewhere is under `min_section_chars`, so it holds the
  filing back too: some filers state Item 7A, on market risk, in one line that points into
  MD&A; NVIDIA's Item 8 is one sentence that points to statements printed under Item 15; and
  Intel names its items only in a cross-reference index. Some items are short even when written
  out: Lyft's Item 7A runs to 1,823 characters and Broadcom's to 1,460. Give such an item a
  minimum of its own with `min_chars`. AMD and ServiceNow word Item 7A's title differently,
  so list their wording in `other_titles`:
  ```yaml
  - item: "7A"
    title: Quantitative and Qualitative Disclosures About Market Risk
    other_titles:
      - Quantitative and Qualitative Disclosure About Market Risk
      - Qualitative and Quantitative Disclosures About Market Risk
    min_chars: 1000
  ```
* To fetch other EDGAR forms, give them a spec of their own with a `source` section that
  names the forms and how EDGAR's fields fill its metadata; `sec_edgar.py` fetches whatever
  the spec names.
* To copy an example into your own Dags folder, copy `filings_10k.spec.yaml` next to it: the
  Dag reads the spec from its own folder. `document_spec.py` and `sec_edgar.py` are
  imported from the provider, so copy them only to change them.
* Tighten `UsageLimits` on `synthesize_report` to cap spend per run.
* The LangChain build is `example_langchain_10k.py` (Dag ids `example_langchain_10k_index`
  and `example_langchain_10k_analysis`); it adds a `langchain_default` connection for
  embeddings.
