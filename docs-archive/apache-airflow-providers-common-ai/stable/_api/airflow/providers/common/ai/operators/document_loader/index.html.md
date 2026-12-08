# airflow.providers.common.ai.operators.document_loader

## Attributes

## Classes

## Module Contents

### airflow.providers.common.ai.operators.document_loader.FilePathT

### *class* airflow.providers.common.ai.operators.document_loader.DocumentLoaderOperator(\*, source_path=None, source_conn_id=None, source_bytes=None, file_type=None, parser='auto', file_extensions=None, metadata_fields=None, encoding='utf-8', encoding_errors='strict', json_text_field=None, \*\*kwargs)

Bases: [`airflow.providers.common.compat.sdk.BaseOperator`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.BaseOperator)

Parse files into `list[dict(text, metadata)]` for downstream embedding.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

Bridges Airflow's connectivity layer (hooks that produce bytes or local
files) and the AI embedding layer (operators that need structured text
with metadata). Framework-agnostic: no LlamaIndex, LangChain, or other
AI framework dependency.

Built-in parsers handle `.txt`, `.md`, `.csv`, `.json`, and
`.jsonl` with zero extra dependencies. PDF and DOCX support require
optional packages installable via extras:

```default
pip install apache-airflow-providers-common-ai[pdf]    # pypdf
pip install apache-airflow-providers-common-ai[docx]   # python-docx
```

Provide exactly one of `source_path` or `source_bytes`. When using
`source_bytes`, `file_type` is required so the operator knows which
parser to use.

The operator is intentionally a **loader**: it does not split documents
into fixed-size chunks. Pass the output to a downstream text-splitter or
embedding operator if you need chunking.

* **Parameters:**
  * **source_path** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- A local path, glob pattern, or storage URI
    (`s3://`, `gs://`, `azure://`, `file://`, ...). Cloud URIs
    go through [`ObjectStoragePath`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.ObjectStoragePath) / fsspec.
    `**` enables recursive matching, for both local paths and cloud
    URIs. Wildcards must not appear in the scheme or bucket segment
    of a cloud URI.
  * **source_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Airflow connection ID used by
    `ObjectStoragePath` for cloud URIs (`aws_default`,
    `google_cloud_default`, ...). Ignored for local paths.
  * **source_bytes** ([*bytes*](https://docs.python.org/3/builtins/stdtypes.html#bytes) *|* *None*) -- Raw file bytes, typically from XCom.
  * **file_type** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- File extension hint (e.g. `".pdf"`). Required when
    using `source_bytes`, since bytes carry no extension to detect.
    Omitting it is rejected when the operator is constructed -- Dag parse
    time for a regular task, run time for a mapped one, since `expand()`
    validates argument names only and defers construction to `unmap()`.
    Optional with `source_path`, where it overrides auto-detection.
  * **parser** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Parsing backend selection. `"auto"` (default) picks the
    backend from the file extension.
  * **file_extensions** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- When `source_path` is a directory or glob,
    only process files whose extension is in this list. When omitted,
    the operator processes only files whose extension is known to the
    built-in dispatch (others are skipped with a warning) and silently
    ignores files whose name starts with a dot.
  * **metadata_fields** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]*  *|* *None*) -- Extra key-value pairs merged into every
    document's `metadata` dict. Auto-extracted fields such as
    `file_name`, `file_path`, `row_index`, `item_index`, and
    `page_number` take precedence over keys with the same name.
  * **encoding** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Text encoding used for
    `.txt`/`.md`/`.csv`/`.json`/`.jsonl` and for the bytes path.
    Defaults to `"utf-8"`.
  * **encoding_errors** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- How decode errors are handled. Defaults to
    `"strict"`; set to `"replace"` or `"ignore"` to tolerate
    mixed-encoding inputs at the cost of some character loss.
  * **json_text_field** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- When parsing JSON or JSON Lines, treat this key
    as the embedding text and put every other key into `metadata`.
    Applies to each item when the top-level JSON is a list, to the object
    when it is a single dict, or to each JSON Lines record. When `None`
    (default), the operator flattens dicts into `"k: v, k: v"` text
    (same shape as the CSV parser).

#### template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('source_path', 'source_conn_id', 'file_type', 'file_extensions', 'parser', 'metadata_fields')*

#### EXTENSION_BACKEND_MAP *: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

#### source_path *= None*

#### source_conn_id *= None*

#### source_bytes *= None*

#### file_type *= None*

#### parser *= 'auto'*

#### file_extensions *= None*

#### metadata_fields *= None*

#### encoding *= 'utf-8'*

#### encoding_errors *= 'strict'*

#### json_text_field *= None*

#### execute(context)

Derive when creating an operator.

The main method to execute the task. Context is the same dictionary used
as when rendering jinja templates.

Refer to get_template_context for more context.
