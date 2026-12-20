<a id="howto-operator-document-loader"></a>

# Load documents: `DocumentLoaderOperator`

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../stability.html.md#howto-stability).

Use [`DocumentLoaderOperator`](../_api/airflow/providers/common/ai/operators/document_loader/index.html.md#airflow.providers.common.ai.operators.document_loader.DocumentLoaderOperator)
to parse files into `list[dict(text, metadata)]` for downstream embedding
pipelines. The operator bridges Airflow's connectivity layer (hooks that
produce bytes or local files) and the AI embedding layer (operators that
need structured text with metadata).

The operator is **framework-agnostic** -- it has no dependency on LlamaIndex,
LangChain, or any other AI framework.

## Basic usage

`.txt`, `.md`, `.csv`, `.json`, and `.jsonl` are handled with zero
extra dependencies:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_document_loader.py`](https://github.com/apache/airflow/blob/c88d955d0502b15c579e758ea8aeee773e9553f5/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_document_loader.py):

```python
@dag(schedule=None, tags=["example"])
def example_document_loader_basic():
    """Parse a single local file -- the operator infers the format from the suffix."""

    load_docs = DocumentLoaderOperator(
        task_id="load_docs",
        source_path="/opt/airflow/data/articles/sample.md",
    )

    @task
    def count_chunks(docs: list[dict]) -> int:
        return len(docs)

    count_chunks(load_docs.output)


```

CSV files produce one document per row, with empty cells skipped. JSON files
with a top-level array produce one document per element; a single JSON object
produces one document. By default each dict is flattened into `"key: value,
key: value"` text so the embedding sees content tokens rather than JSON
syntax (see the `json_text_field` section below for the structured variant).
JSON Lines files produce one document per non-empty line. A JSON array on a
single line remains one document rather than being expanded, and
`json_text_field` applies to each line just as it does to JSON records.

## PDF parsing

Install the `pdf` extra to parse PDF files via
[pypdf](https://pypdf.readthedocs.io/):

```default
pip install "apache-airflow-providers-common-ai[pdf]"
```

Each page with extractable text becomes a separate document. Empty pages are
skipped. `page_number` is included in the document metadata.

## DOCX parsing

Install the `docx` extra to parse Word documents via
[python-docx](https://python-docx.readthedocs.io/):

```default
pip install "apache-airflow-providers-common-ai[docx]"
```

Paragraphs and tables in the document body are concatenated, in document
order, into a single document per file. Empty paragraphs and table rows are
skipped. Each table row becomes one line:

```text
Quarterly results

| Region | Revenue |
| EMEA | 1.2M |
```

A cell merged across columns appears once, with an empty cell for each further
column it spans, so later values stay under their headers. A cell merged down
several rows is repeated on each of those rows, so every row still reads on its own.
A table nested inside a cell is flattened into that cell, with `/` between its
cells and `;` between its rows. A table is skipped with a warning when it is
malformed, such as one with a broken vertical merge or a cell whose column span
does not fit the table, when it has more than 1,000 columns, or when its output,
including any tables nested in it, would be longer than about 1,000,000
characters. If a skipped table is nested inside a cell, only that table is left
out. The document's metadata then gets `"truncated": True`, since its text is
not the whole file.

Reading stops with a warning once the text passes about 10,000,000 characters,
or the document has more than 1,000,000 elements: paragraphs, runs of text and
the text, tab and break elements in them, hyperlinks, tables, table rows and
cells, including the empty cells that pad out a row. The text read up to that
point is kept, the rest of the document is left out, and the document's metadata
gets `"truncated": True`. A table that reading
stops inside is left out whole, together with the rows already read from it, so a
document laid out inside one table comes back empty. The text of a table skipped
for being longer than about 1,000,000 characters still counts toward the
10,000,000.

> **Note:**
> 
> Only paragraphs and tables in the document body are read. Headers, footers,
> footnotes, content controls, text boxes, and pending tracked insertions are
> not included. For richer DOCX parsing, use a dedicated extraction tool
> (`Unstructured`, `docling`) in a `@task` that returns the same
> `list[dict(text, metadata)]` shape.

## Directory mode and filtering

Point `source_path` at a directory or pass a glob pattern (`**` enables
recursive matching). Combine with `file_extensions` to scope which files
are processed:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_document_loader.py`](https://github.com/apache/airflow/blob/c88d955d0502b15c579e758ea8aeee773e9553f5/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_document_loader.py):

```python
@dag(schedule=None, tags=["example"])
def example_document_loader_directory():
    """Walk a directory recursively, only picking up PDFs and Markdown."""

    load_docs = DocumentLoaderOperator(
        task_id="load_docs",
        # `**` matches across subdirectories thanks to glob's recursive mode.
        source_path="/opt/airflow/data/library/**/*",
        file_extensions=[".pdf", ".md"],
        metadata_fields={"corpus": "library_v3"},
    )

    @task
    def summarise(docs: list[dict]) -> dict:
        return {
            "files": len({d["metadata"]["file_path"] for d in docs}),
            "chunks": len(docs),
        }

    summarise(load_docs.output)


```

Directory-mode behavior when `file_extensions` is omitted:

- Files whose name starts with a `.` (`.DS_Store`, editor swap files,
  `.gitkeep`, ...) are silently ignored.
- Files whose extension is not in the built-in dispatch map are skipped
  with a warning rather than crashing the operator. A glob pattern that
  matches an unknown extension is treated as intentional and parsed via
  the explicit `parser` argument.

## Loading from bytes

When upstream tasks produce file content as bytes (S3, GCS, HTTP, etc.),
pass them via `source_bytes` and tell the operator how to interpret them
with `file_type`. `source_bytes` is not a template field because Jinja
would render `bytes` as their `repr` text, which would break binary
parsing:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_document_loader.py`](https://github.com/apache/airflow/blob/c88d955d0502b15c579e758ea8aeee773e9553f5/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_document_loader.py):

```python
@dag(schedule=None, tags=["example"])
def example_document_loader_bytes():
    """Feed raw bytes from an upstream hook (e.g. an S3 download) into the parser."""

    @task
    def fetch_pdf_bytes() -> bytes:
        # In real use this would be an S3Hook.read_key, a GCSHook.download_as_bytes,
        # or any other byte-producing call.
        return b"%PDF-1.4 ..."

    load_docs = DocumentLoaderOperator(
        task_id="load_docs",
        source_bytes=fetch_pdf_bytes(),
        file_type=".pdf",
        metadata_fields={"corpus": "uploads"},
    )

    load_docs


```

PDF and DOCX bytes are parsed via an in-memory stream -- no temporary files
on disk.

## Structured JSON ingestion

For arrays of records where one field is the body and the rest are metadata
(article ingestion, ticket exports, ...), set `json_text_field` to the key
that holds the text. Every other key on the same item lands in `metadata`:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_document_loader.py`](https://github.com/apache/airflow/blob/c88d955d0502b15c579e758ea8aeee773e9553f5/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_document_loader.py):

```python
@dag(schedule=None, tags=["example"])
def example_document_loader_json_field():
    """Read an array of records, embedding only the ``body`` field per item.

    Every other key (``title``, ``author``, ``published_at``, ...) lands in
    ``metadata`` so it stays available for filtering or display.
    """

    load_docs = DocumentLoaderOperator(
        task_id="load_docs",
        source_path="/opt/airflow/data/articles.json",
        json_text_field="body",
    )

    load_docs


```

For **arbitrary API data** (Salesforce SOQL results, database query exports),
a `@task` that maps fields to text and metadata is still appropriate when
the field shape is more complex than what `json_text_field` covers:

```python
@task
def transform_cases(records: list[dict]) -> list[dict]:
    return [
        {
            "text": f"{r['Subject']}\n\n{r['Description']}",
            "metadata": {"case_id": r["Id"], "source": "salesforce"},
        }
        for r in records
    ]
```

## No chunking

The operator parses files into documents; it does **not** split them into
fixed-size chunks. The right chunking strategy depends on the embedding
model and is intentionally left to a downstream text-splitter or embedding
operator (LlamaIndex's `LlamaIndexEmbeddingOperator`, LangChain's text splitters,
...).

## Formats without a built-in parser

The built-in dispatch covers `.txt`, `.md`, `.csv`, `.json`, `.jsonl`, `.pdf`
and `.docx`. There is no built-in parser for `.pptx` (`python-pptx`), `.epub`
(`ebooklib`), `.xlsx` (`openpyxl`), `.html` (`beautifulsoup4`) or image OCR
(`pytesseract`); the library in brackets is the usual choice for a `@task` that does
it. For audio, a model call through `LLMOperator` or `AgentOperator` is a better fit
than a parser.

For anything not in the dispatch map, set `parser` explicitly (`"text"`
to read as plain text) or write the parser inline in a `@task` that calls
`DocumentLoaderOperator` with `source_bytes` for known formats.

## Composing with downstream embedding operators

The output format (`list[dict(text, metadata)]`) is designed to feed
directly into embedding operators. With LlamaIndex's `LlamaIndexEmbeddingOperator`:

```python
load = DocumentLoaderOperator(
    task_id="load",
    source_path="/data/docs/*.pdf",
)

embed = LlamaIndexEmbeddingOperator(
    task_id="embed",
    documents="{{ ti.xcom_pull(task_ids='load') }}",
    llm_conn_id="llamaindex_default",
)

load >> embed
```

## Cloud storage URIs

`source_path` accepts any URI that
[`ObjectStoragePath`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.ObjectStoragePath) resolves via fsspec
(`s3://`, `gs://`, `azure://`, `file://`, ...). Point it at a
single object, a directory, or a glob pattern such as
`s3://bucket/logs/**/*.json`. Wildcards must not appear in the scheme or
bucket segment.

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_document_loader.py`](https://github.com/apache/airflow/blob/c88d955d0502b15c579e758ea8aeee773e9553f5/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_document_loader.py):

```python
@dag(schedule=None, tags=["example"])
def example_document_loader_cloud_uri():
    """Read PDFs directly from S3 -- no separate download step."""

    load_docs = DocumentLoaderOperator(
        task_id="load_docs",
        source_path="s3://my-bucket/reports/",
        source_conn_id="aws_default",
        file_extensions=[".pdf"],
    )

    load_docs


```

Use `source_conn_id` to point at the Airflow connection that holds the
cloud credentials (`aws_default`, `google_cloud_default`, ...). For
single-file URIs, `source_conn_id` works the same way.

If you'd rather download the file with a dedicated provider operator
first (e.g. to get retry semantics specific to that storage), the
download-then-parse pattern still works:

```python
from airflow.providers.amazon.aws.transfers.s3_to_local import S3ToLocalFilesystemOperator

download = S3ToLocalFilesystemOperator(
    task_id="download",
    bucket_name="my-bucket",
    key="documents/report.pdf",
    local_path="/tmp/report.pdf",
)

load = DocumentLoaderOperator(
    task_id="load",
    source_path="/tmp/report.pdf",
)

download >> load
```

## Non-UTF-8 inputs

The text parsers (`.txt` / `.md` / `.csv` / `.json` / `.jsonl`) and
the bytes path default to UTF-8. To handle Windows-1252 CSVs, files with a
leading `utf-8-sig` byte-order mark, or any other encoding, set the
`encoding` parameter on the operator (and optionally
`encoding_errors="replace"` to tolerate mixed-encoding sources at the cost
of some character loss). A failed decode includes the offending file path in
the error so directory-mode runs are easy to diagnose.

## Metadata precedence

Auto-extracted metadata keys -- `file_name`, `file_path`, `row_index`,
`item_index`, `page_number` -- take precedence over keys with the same
name in `metadata_fields`. `metadata_fields` fills gaps; it never
overwrites the auto-extracted shape.

Do not put `truncated` in `metadata_fields`. A DOCX document only gets it
when part of the file was left out, so a value given there would also appear on
documents that were read in full.

## Parameters

| Parameter | Description |
|---|---|
| `source_path` | Local file, directory, or glob pattern, **or** a storage URI<br/>(`s3://`, `gs://`, `azure://`, `file://`) resolved via<br/>[`ObjectStoragePath`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.ObjectStoragePath). `**` is recursive for<br/>both local globs and cloud URIs; wildcards must not appear in the<br/>scheme or bucket segment. Mutually exclusive with `source_bytes`. |
| `source_conn_id` | Airflow connection ID for the cloud-storage credentials used by<br/>`ObjectStoragePath` (`aws_default`, `google_cloud_default`,<br/>...). Ignored for local paths. |
| `source_bytes` | Raw file bytes from XCom. Requires `file_type`. Mutually exclusive<br/>with `source_path`. Not a template field (bytes don't survive Jinja). |
| `file_type` | File extension hint (e.g. `".pdf"`). Required with `source_bytes`;<br/>optional with `source_path` to override auto-detection. |
| `parser` | Parsing backend. `"auto"` (default) picks from the file extension.<br/>Set explicitly to force a backend (e.g. `"text"` to treat an<br/>unknown extension as plain text). |
| `file_extensions` | Filter for `source_path` directory or glob. When omitted in<br/>directory mode, files whose name starts with a `.` are ignored<br/>and unknown-extension files are skipped with a warning. |
| `metadata_fields` | Extra key-value pairs merged into every document's metadata. Does<br/>not override auto-extracted keys. |
| `encoding` | Text encoding for the bytes path and `.txt` / `.md` / `.csv` /<br/>`.json` / `.jsonl` files. Defaults to `"utf-8"`. |
| `encoding_errors` | How decode errors are handled (`"strict"` / `"replace"` /<br/>`"ignore"`). Defaults to `"strict"`. |
| `json_text_field` | When parsing JSON or JSON Lines, treat this key as the embedding text;<br/>every other key on the same item lands in `metadata`. When unset,<br/>dicts are flattened to `"k: v, k: v"` so the embedding sees content<br/>tokens rather than JSON syntax. |
