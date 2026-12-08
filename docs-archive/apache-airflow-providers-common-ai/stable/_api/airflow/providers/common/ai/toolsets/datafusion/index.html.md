# airflow.providers.common.ai.toolsets.datafusion

Curated SQL toolset wrapping DataFusionEngine for agentic object-store workflows.

## Attributes

## Classes

## Module Contents

### airflow.providers.common.ai.toolsets.datafusion.log

### *class* airflow.providers.common.ai.toolsets.datafusion.DataFusionToolset(datasource_configs, \*, allow_writes=False, max_rows=50, max_result_bytes=DEFAULT_MAX_RESULT_BYTES, max_columns=DEFAULT_MAX_COLUMNS, tool_prefix='', max_retries=None)

Bases: [`airflow.providers.common.ai.utils.tool_prefix.ToolPrefixMixin`](../../utils/tool_prefix/index.html.md#airflow.providers.common.ai.utils.tool_prefix.ToolPrefixMixin), [`airflow.providers.common.ai.utils.toolset_base.AirflowToolset`](../../utils/toolset_base/index.html.md#airflow.providers.common.ai.utils.toolset_base.AirflowToolset)

Curated toolset that gives an LLM agent SQL access to object-storage data via Apache DataFusion.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

Provides three tools - `list_tables`, `get_schema`, and `query` -
backed by
[`DataFusionEngine`](https://airflow.apache.org/docs/apache-airflow-providers-common-sql/stable/_api/airflow/providers/common/sql/datafusion/engine/index.html#airflow.providers.common.sql.datafusion.engine.DataFusionEngine).

Each [`DataSourceConfig`](https://airflow.apache.org/docs/apache-airflow-providers-common-sql/stable/_api/airflow/providers/common/sql/config/index.html#airflow.providers.common.sql.config.DataSourceConfig) entry
registers a table backed by Parquet, CSV, Avro, or Iceberg data on S3 or
local storage. Multiple configs can be registered so that SQL queries can
join across tables.

Requires the `datafusion` extra of `apache-airflow-providers-common-sql`.

* **Parameters:**
  * **datasource_configs** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*airflow.providers.common.sql.config.DataSourceConfig*](https://airflow.apache.org/docs/apache-airflow-providers-common-sql/stable/_api/airflow/providers/common/sql/config/index.html#airflow.providers.common.sql.config.DataSourceConfig) *]*) -- One or more DataFusion data-source configurations.
  * **allow_writes** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Allow data-modifying SQL (CREATE TABLE, CREATE VIEW,
    INSERT INTO, etc.). Default `False` - only SELECT-family statements
    are permitted. `EXPLAIN` reaches the engine only with `allow_writes=True`,
    and fails there: the `max_rows` limit wraps the plan, and DataFusion requires
    `EXPLAIN` to be the root of the plan. The agent gets an error result, not the
    plan.
  * **max_rows** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Maximum number of rows returned from the `query` tool.
    Default `50`. The query is limited to `max_rows + 1` rows, so a large
    result is never fully materialized; the extra row only signals truncation.
  * **max_result_bytes** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Budget for the serialized `query` result, in bytes, and the
    byte backstop that also triggers the `get_schema` summary (see `max_columns`).
    Default 64 KiB. `max_rows` bounds rows, which says nothing about size: one
    row of a 3000-column table is larger than a thousand rows of a narrow one, and
    a tool result stays in the model's message history for the rest of the run, so
    its cost is re-paid on every subsequent request. Rows are returned as a
    contiguous prefix, stopping at the first that does not fit the remaining budget
    rather than skipping it and packing later ones, so one wide row early in the
    result ends it. The result reports which limit it hit so the agent can narrow
    its projection rather than page through the table.
  * **max_columns** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Maximum number of columns `get_schema` returns in full. Default
    `100`. Above it -- or when the serialized columns exceed `max_result_bytes` --
    the full list is replaced by a bounded summary (column count, a type histogram, a
    sample of columns) that points the agent at the `name_contains` filter, so a
    several-thousand-column table cannot exhaust the context before a query is written.
  * **tool_prefix** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Optional prefix joined to each tool name with an underscore
    (e.g. `"lake"` produces `"lake_query"`). Must be a valid Python identifier. Set it
    when one agent has another toolset with the same tool names, such as a `SQLToolset`,
    since duplicate tool names are rejected.
  * **max_retries** ([*int*](https://docs.python.org/3/builtins/functions.html#int) *|* *None*) -- How many times the model may correct a failed call to one of these
    tools before the run fails. `None` (the default) uses the agent's tool retry
    budget, its `retries`, as pydantic-ai's own toolsets do.

#### *property* id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

An ID for the toolset that is unique among all toolsets registered with the same agent.

If you're implementing a concrete implementation that users can instantiate more than once, you should let them optionally pass a custom ID to the constructor and return that here.

A toolset needs to have an ID in order to be used in a durable execution environment like Temporal, in which case the ID will be used to identify the toolset's activities within the workflow.

IDs wrapped in angle brackets ('<agent>' for an agent's own function toolset, '<output>' for
its output tools) name a role the framework fills on the user's behalf rather than a registered
toolset. Don't return one from your own toolset.

#### *async* get_tools(ctx)

The tools that are available in this toolset.

#### *async* execute_tool(name, tool_args, \*, ctx, tool)

Run tool `name` with validated `tool_args` and return its result unmasked.

This is the method a subclass implements; `call_tool()` runs it and masks what it
returns. `ctx` and `tool` are keyword-only so that arguments can be added here later
without breaking subclasses.
