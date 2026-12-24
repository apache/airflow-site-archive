# airflow.providers.common.ai.operators.llm_sql

Operator for generating SQL queries from natural language using LLMs.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.operators.llm_sql.LLMSQLQueryOperator(\*, db_conn_id=None, table_names=None, schema_context=None, validate_sql=True, allowed_sql_types=DEFAULT_ALLOWED_TYPES, dialect=None, datasource_config=None, \*\*kwargs)

Bases: [`airflow.providers.common.ai.operators.llm.LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator)

Generate SQL queries from natural language using an LLM.

Inherits from [`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator)
for LLM access and optionally uses a
[`DbApiHook`](https://airflow.apache.org/docs/apache-airflow-providers-common-sql/stable/_api/airflow/providers/common/sql/hooks/sql/index.html#airflow.providers.common.sql.hooks.sql.DbApiHook)
for schema introspection. The operator generates SQL but does not execute it -
the generated SQL is returned as XCom and can be passed to
`SQLExecuteQueryOperator` or used in downstream tasks.

When `system_prompt` is provided, it is appended to the built-in SQL safety
instructions - use it for domain-specific guidance (e.g. "prefer CTEs over
subqueries", "always use LEFT JOINs").

* **Parameters:**
  * **prompt** -- Natural language description of the desired query.
  * **llm_conn_id** -- Connection ID for the LLM provider.
  * **model_id** -- Model identifier (e.g. `"openai:gpt-6.1-sol"`).
    Overrides the model stored in the connection's extra field.
  * **fallback_conn_ids** -- Connection IDs to fail over to, in order, when
    the primary provider is unavailable. Overrides the `fallback_conn_ids`
    set in the connection's extra field. `None` (default) reads the
    connection's own extra field; an explicit `[]` disables a chain
    configured there. See
    [`PydanticAIHook`](../../hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook)
    for how blank entries in the list are dropped.
  * **system_prompt** -- Additional instructions appended to the built-in SQL
    safety prompt. Use for domain-specific guidance.
  * **model_settings** -- Pydantic AI `ModelSettings` for the model call, such as
    `temperature` or `max_tokens`. See [`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).
  * **output_retries** -- How many times the model is asked again when its output
    fails validation. See [`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).
  * **db_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Connection ID for database schema introspection.
    The connection must resolve to a `DbApiHook`.
  * **table_names** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*  *|* *None*) -- Tables to include in the LLM's schema context.
    Requires `db_conn_id` for automatic introspection unless `schema_context` is provided.
  * **schema_context** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Manual schema context string. When provided,
    this is used instead of `db_conn_id` introspection.
  * **validate_sql** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Whether to validate generated SQL via AST parsing.
    Default `True` (safe by default).
  * **allowed_sql_types** ([*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *[*[*type*](https://docs.python.org/3/builtins/functions.html#type) *[**sqlglot.exp.Expr* *]* *,*  *...* *]*) -- SQL statement types to allow.
    Default: `(Select, Union, Intersect, Except)`.
  * **dialect** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- SQL dialect for parsing (`postgres`, `mysql`, etc.).
    Auto-detected from the database hook if not set.
  * **datasource_config** ([*airflow.providers.common.sql.config.DataSourceConfig*](https://airflow.apache.org/docs/apache-airflow-providers-common-sql/stable/_api/airflow/providers/common/sql/config/index.html#airflow.providers.common.sql.config.DataSourceConfig) *|* *None*) -- A
    [`DataSourceConfig`](https://airflow.apache.org/docs/apache-airflow-providers-common-sql/stable/_api/airflow/providers/common/sql/config/index.html#airflow.providers.common.sql.config.DataSourceConfig) for an object-storage
    table whose schema is introspected through DataFusion. The DataFusion engine of
    `common.sql` pins `datafusion` below 52. Without `db_conn_id` or `dialect`,
    `validate_sql` reads the generated SQL as DataFusion would, so run it on DataFusion.

`usage_limits` is inherited from
[`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).

Human-in-the-Loop approval parameters are inherited from
[`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator)
(`require_approval`, `approval_timeout`, `on_approval_timeout`,
`allow_modifications`, `approval_notifiers`, `approval_assigned_users`,
`fail_on_reject`, `ignore_downstream_trigger_rules`).
When `allow_modifications=True` and the reviewer edits the SQL, the
modified query is re-validated against the same safety rules before being
returned, unless `validate_sql=False`.

#### template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('prompt', 'llm_conn_id', 'model_id', 'fallback_conn_ids', 'system_prompt', 'model_settings',...*

#### supports_decision_policy *: ClassVar[[bool](https://docs.python.org/3/builtins/functions.html#bool)]* *= False*

#### db_conn_id *= None*

#### table_names *= None*

#### schema_context *= None*

#### validate_sql *= True*

#### allowed_sql_types

#### dialect *= None*

#### datasource_config *= None*

#### *property* db_hook *: [airflow.providers.common.sql.hooks.sql.DbApiHook](https://airflow.apache.org/docs/apache-airflow-providers-common-sql/stable/_api/airflow/providers/common/sql/hooks/sql/index.html#airflow.providers.common.sql.hooks.sql.DbApiHook) | [None](https://docs.python.org/3/builtins/constants.html#None)*

Return DbApiHook for the configured database connection, or None.

#### build_agent()

Build the agent this task runs.

Reads the table schemas to build the system prompt, so it needs the database
connection, as `execute` does.

#### execute(context)

Derive when creating an operator.

The main method to execute the task. Context is the same dictionary used
as when rendering jinja templates.

Refer to get_template_context for more context.

#### execute_complete(context, generated_output, event, decision=None)

Resume after human review, re-validating if the reviewer modified the SQL.
