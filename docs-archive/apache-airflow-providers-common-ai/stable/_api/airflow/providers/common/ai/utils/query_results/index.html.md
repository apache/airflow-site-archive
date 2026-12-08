# airflow.providers.common.ai.utils.query_results

Bounded payloads for the `query` and `get_schema` tools of the SQL toolsets.

A tool result stays in the model's message history for the rest of the run, so its
cost is re-paid on every subsequent request. Three things here keep that bounded:

* **Columnar query results.** `{"columns": [...], "rows": [[...], ...]}` names each
  column once instead of repeating it in a dict per row. On a table with thousands of
  columns the repeated names, not the values, are the bulk of the payload.
* **A byte budget.** `max_rows` and `max_columns` cap how many rows or columns come
  back, which says nothing about size -- a single row of a 3000-column table dwarfs a
  thousand rows of a narrow one. The budget here is what actually bounds context, and
  when it bites the payload says so, in terms the agent can act on (narrow the
  projection, or filter the columns).
* **A column cap for get_schema.** Column names are what the agent needs to write SQL,
  so above `max_columns` the full list is replaced by a summary (count, a type
  histogram, a sample) that points at the `name_contains` filter rather than
  truncating blindly.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.utils.query_results.DEFAULT_MAX_RESULT_BYTES *= 65536*

### airflow.providers.common.ai.utils.query_results.DEFAULT_MAX_COLUMNS *= 100*

### airflow.providers.common.ai.utils.query_results.DEFAULT_MAX_COMMENT_CHARS *= 200*

### airflow.providers.common.ai.utils.query_results.QUERY_TOOL_DESCRIPTION *= 'Execute a SQL query. Returns JSON of the form {"columns": [name, ...], "rows": [[value, ...],...*

### airflow.providers.common.ai.utils.query_results.build_get_schema_description(\*, tool_name='get_schema', include_comments=False)

Render the `get_schema` tool description naming the tool as the model sees it.

* **Parameters:**
  * **tool_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- The tool name as the model sees it, including any prefix.
  * **include_comments** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Describe the comment keys; set only for toolsets that return comments.

### airflow.providers.common.ai.utils.query_results.truncate_comment(comment, \*, max_chars=DEFAULT_MAX_COMMENT_CHARS)

Mask registered secrets in `comment`, then cap it to `max_chars` characters, marking a cut with a trailing ellipsis.

### airflow.providers.common.ai.utils.query_results.build_query_result(columns, rows, \*, max_rows, max_result_bytes, more_rows_available, total_rows=None)

Render query rows as a bounded, columnar JSON tool result.

* **Parameters:**
  * **columns** ([*collections.abc.Sequence*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*) -- Column names, in the order the values appear in each row.
  * **rows** ([*collections.abc.Sequence*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence) *[*[*collections.abc.Sequence*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence) *[**Any* *]* *]*) -- Rows already capped to `max_rows`; only the byte budget is
    applied here.
  * **max_rows** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- The row cap that produced *rows*, reported back to the agent
    so it knows which limit it hit.
  * **max_result_bytes** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Budget for the serialized column names plus rows.
    The surrounding envelope (the `truncated`/`hint` keys) adds a small
    fixed amount on top.
  * **more_rows_available** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Whether the query matched more rows than *rows*
    holds.
  * **total_rows** ([*int*](https://docs.python.org/3/builtins/functions.html#int) *|* *None*) -- Total rows the driver reported for the query, when it
    reports one at all. `None` is common and is not an error -- SQLite and
    several warehouse drivers do not populate it for `SELECT`.

### airflow.providers.common.ai.utils.query_results.build_schema_result(columns, \*, max_columns, max_result_bytes, name_contains=None, tool_name='get_schema', table_comment=None)

Render a table's columns as a bounded JSON tool result.

Column names are the information an agent needs to write SQL, so unlike query rows they cannot
simply be dropped: above `max_columns` (or the byte budget) the full list is replaced by a
summary -- count, a type histogram, and a sample of columns -- that names `name_contains` as
the way to retrieve specific columns. `columns` is assumed to hold distinct names (a table's
introspected columns are unique by construction).

Comments count against the same budget as the columns: each one is capped to
`DEFAULT_MAX_COMMENT_CHARS` characters, and when the result does not fit, the column comments
are dropped first (`comments_omitted` says so) and the full column list is returned. Only if
the columns alone still do not fit does the summary replace them; it likewise carries no column
comments.

* **Parameters:**
  * **columns** ([*collections.abc.Sequence*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence) *[*[*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* [*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]* *]*) -- `{"name", "type"}` dicts in table order, each optionally with a `comment`.
  * **max_columns** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Column count above which a summary replaces the full list.
  * **max_result_bytes** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Budget for the serialized result.
  * **name_contains** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Case-insensitive substring. When given (and non-empty), only matching
    columns are considered and the value is echoed back so a filtered subset is never mistaken
    for the whole table.
  * **tool_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Name of the `get_schema` tool as the model sees it (including any
    `tool_prefix`), so hints point at this toolset's own tool.
  * **table_comment** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- The table's comment, returned as `table_comment` when non-empty.
