# airflow.providers.common.ai.operators.llm_schema_compare

Operator for cross-system schema drift detection powered by LLM reasoning.

## Attributes

## Classes

## Module Contents

### *class* airflow.providers.common.ai.operators.llm_schema_compare.SchemaMismatch(/, \*\*data)

Bases: `pydantic.BaseModel`

A single schema mismatch between data sources.

#### source *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### target *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### column *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### source_type *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### target_type *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### severity *: Literal['critical', 'warning', 'info']*

#### description *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### suggested_action *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### migration_query *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

### *class* airflow.providers.common.ai.operators.llm_schema_compare.SchemaCompareResult(/, \*\*data)

Bases: `pydantic.BaseModel`

Structured output from schema comparison.

#### compatible *: [bool](https://docs.python.org/3/builtins/functions.html#bool)*

#### mismatches *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[SchemaMismatch](#airflow.providers.common.ai.operators.llm_schema_compare.SchemaMismatch)]*

#### summary *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

### airflow.providers.common.ai.operators.llm_schema_compare.DEFAULT_SYSTEM_PROMPT *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""Consider cross-system type equivalences:
- varchar(n) / text / string / TEXT may be compatible
- int / integer / int4 / INT32 are equivalent
- bigint / int8 / int64 / BIGINT are equivalent
- timestamp / timestamptz / TIMESTAMP_NTZ / datetime may differ in timezone handling
- numeric(p,s) / decimal(p,s) / NUMBER — check precision and scale
- boolean / bool / BOOLEAN / tinyint(1) — check semantic equivalence

Severity levels:
- critical: Will cause data loading failures or data loss (e.g., column missing in target, incompatible types)
- warning: May cause data quality issues (e.g., precision loss, timezone mismatch)
- info: Cosmetic differences that won't affect data loading (e.g., varchar length differences within safe range)

"""
```

</details>

### *class* airflow.providers.common.ai.operators.llm_schema_compare.LLMSchemaCompareOperator(\*, data_sources=None, db_conn_ids=None, table_names=None, context_strategy='full', system_prompt=DEFAULT_SYSTEM_PROMPT, \*\*kwargs)

Bases: [`airflow.providers.common.ai.operators.llm.LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator)

Compare schemas across different database systems and detect drift using LLM reasoning.

The LLM handles complex cross-system type mapping that simple equality checks
miss (e.g., `varchar(255)` vs `string`, `timestamp` vs `timestamptz`).

Accepts data sources via two patterns:

1. **data_sources** - a list of
   [`DataSourceConfig`](https://airflow.apache.org/docs/apache-airflow-providers-common-sql/stable/_api/airflow/providers/common/sql/config/index.html#airflow.providers.common.sql.config.DataSourceConfig) for each
   system. If the connection resolves to a
   [`DbApiHook`](https://airflow.apache.org/docs/apache-airflow-providers-common-sql/stable/_api/airflow/providers/common/sql/hooks/sql/index.html#airflow.providers.common.sql.hooks.sql.DbApiHook), schema is
   introspected via SQLAlchemy; otherwise DataFusion is used.
2. **db_conn_ids + table_names** - shorthand for comparing the same table
   across multiple database connections (all must resolve to `DbApiHook`).

* **Parameters:**
  * **prompt** -- Instructions for the LLM on what to compare and flag.
  * **llm_conn_id** -- Connection ID for the LLM provider.
  * **model_id** -- Model identifier (e.g. `"openai:gpt-6.1-sol"`).
  * **fallback_conn_ids** -- Connection IDs to fail over to, in order, when
    the primary provider is unavailable. Overrides the `fallback_conn_ids`
    set in the connection's extra field. `None` (default) reads the
    connection's own extra field; an explicit `[]` disables a chain
    configured there. See
    [`PydanticAIHook`](../../hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook)
    for how blank entries in the list are dropped.
  * **system_prompt** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Instructions included in the LLM system prompt. Defaults to
    `DEFAULT_SYSTEM_PROMPT` which contains cross-system type equivalences and
    severity definitions. Passing a value **replaces** the default system prompt
  * **model_settings** -- Pydantic AI `ModelSettings` for the model call, such as
    `temperature` or `max_tokens`. See [`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).
  * **output_retries** -- How many times the model is asked again when its output
    fails validation. See [`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).
  * **data_sources** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*airflow.providers.common.sql.config.DataSourceConfig*](https://airflow.apache.org/docs/apache-airflow-providers-common-sql/stable/_api/airflow/providers/common/sql/config/index.html#airflow.providers.common.sql.config.DataSourceConfig) *]*  *|* *None*) -- List of DataSourceConfig objects, one per system. A
    source whose connection is not a `DbApiHook` is read through DataFusion, which
    `common.sql` pins below 52.
  * **db_conn_ids** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Connection IDs for databases to compare (used with
    `table_names`).
  * **table_names** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Tables to introspect from each `db_conn_id`.
  * **context_strategy** (*Literal* *[* *'basic'* *,*  *'full'* *]*) -- `"basic"` for column names and types only;
    `"full"` to include primary keys, foreign keys, and indexes.
    Default `"full"`.

`usage_limits` is inherited from
[`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).

Human-in-the-Loop approval parameters are inherited from
[`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator)
(`require_approval`, `approval_timeout`, `on_approval_timeout`,
`allow_modifications`, `approval_notifiers`, `approval_assigned_users`,
`fail_on_reject`, `ignore_downstream_trigger_rules`).
The task pauses after the comparison and only returns the result once a
reviewer approves. The review body shows the compatibility verdict, a
mismatch severity summary, and the full result JSON.

#### template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('prompt', 'llm_conn_id', 'model_id', 'fallback_conn_ids', 'system_prompt', 'model_settings',...*

#### supports_decision_policy *: ClassVar[[bool](https://docs.python.org/3/builtins/functions.html#bool)]* *= False*

#### data_sources *= []*

#### db_conn_ids *= []*

#### table_names *= []*

#### context_strategy *= 'full'*

#### system_prompt *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""Consider cross-system type equivalences:
- varchar(n) / text / string / TEXT may be compatible
- int / integer / int4 / INT32 are equivalent
- bigint / int8 / int64 / BIGINT are equivalent
- timestamp / timestamptz / TIMESTAMP_NTZ / datetime may differ in timezone handling
- numeric(p,s) / decimal(p,s) / NUMBER — check precision and scale
- boolean / bool / BOOLEAN / tinyint(1) — check semantic equivalence

Severity levels:
- critical: Will cause data loading failures or data loss (e.g., column missing in target, incompatible types)
- warning: May cause data quality issues (e.g., precision loss, timezone mismatch)
- info: Cosmetic differences that won't affect data loading (e.g., varchar length differences within safe range)

"""
```

</details>

#### build_agent()

Build the agent this task runs.

Reads the schemas of the tables being compared to build the system prompt, so it
needs the database connections, as `execute` does.

#### execute(context)

Derive when creating an operator.

The main method to execute the task. Context is the same dictionary used
as when rendering jinja templates.

Refer to get_template_context for more context.
