# airflow.providers.common.ai.utils.file_analysis

Helpers for building file-analysis prompts for LLM operators.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.utils.file_analysis.bz2 *= None*

### airflow.providers.common.ai.utils.file_analysis.lzma *= None*

### airflow.providers.common.ai.utils.file_analysis.SUPPORTED_FILE_FORMATS *: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), ...]* *= ('avro', 'csv', 'jpeg', 'jpg', 'json', 'log', 'md', 'parquet', 'pdf', 'png', 'txt')*

### airflow.providers.common.ai.utils.file_analysis.log

### *class* airflow.providers.common.ai.utils.file_analysis.FileAnalysisRequest

Prepared prompt content and discovery metadata for the file-analysis operator.

#### user_content *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[pydantic_ai.messages.UserContent]*

#### resolved_paths *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

#### total_size_bytes *: [int](https://docs.python.org/3/builtins/functions.html#int)*

#### omitted_files *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 0*

#### text_truncated *: [bool](https://docs.python.org/3/builtins/functions.html#bool)* *= False*

#### attachment_count *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 0*

#### text_file_count *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 0*

### *class* airflow.providers.common.ai.utils.file_analysis.ColumnarSample

A Parquet or Avro file described for a model.

#### text *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

Its schema and first rows.

#### total_rows *: [int](https://docs.python.org/3/builtins/functions.html#int)*

How many rows the whole file holds.

### airflow.providers.common.ai.utils.file_analysis.build_file_analysis_request(\*, file_path, file_conn_id, prompt, multi_modal, max_files, max_file_size_bytes, max_total_size_bytes, max_text_chars, sample_rows)

Resolve files, normalize supported formats, and build prompt content for an LLM run.

### airflow.providers.common.ai.utils.file_analysis.detect_compression(path)

Return the codec a path's last suffix names, if this Python build can decompress it.

### airflow.providers.common.ai.utils.file_analysis.detect_file_format(path)

Detect the logical file format and compression codec from a path suffix.

### airflow.providers.common.ai.utils.file_analysis.sample_columnar_file(path, \*, file_format, sample_rows, max_bytes)

Describe a Parquet or Avro file for a model: its schema, its first `sample_rows` rows and its row count.

* **Raises:**
  [**LLMFileAnalysisLimitExceededError**](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.LLMFileAnalysisLimitExceededError) -- if the file is larger than `max_bytes`.

### airflow.providers.common.ai.utils.file_analysis.read_bytes(path, \*, compression, max_bytes)

Read `path`, decompressing it with `compression`, and refuse more than `max_bytes`.

* **Raises:**
  [**LLMFileAnalysisLimitExceededError**](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.LLMFileAnalysisLimitExceededError) -- if the content is larger than `max_bytes`.
