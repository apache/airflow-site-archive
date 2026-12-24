<a id="howto-operator-llm-schema-compare"></a>

# Detect schema drift: `LLMSchemaCompareOperator` and `@task.llm_schema_compare`

Use [`LLMSchemaCompareOperator`](../_api/airflow/providers/common/ai/operators/llm_schema_compare/index.html.md#airflow.providers.common.ai.operators.llm_schema_compare.LLMSchemaCompareOperator)
to compare schemas across different database systems and detect drift using LLM reasoning.

The operator introspects schemas from multiple data sources and uses an LLM to identify
mismatches that would break data loading. The LLM handles complex cross-system type
mapping that simple equality checks miss (e.g., `varchar(255)` vs `string`,
`timestamp` vs `timestamptz`).

The result is a structured [`SchemaCompareResult`](../_api/airflow/providers/common/ai/operators/llm_schema_compare/index.html.md#airflow.providers.common.ai.operators.llm_schema_compare.SchemaCompareResult)
containing a list of mismatches with severity levels, descriptions, and suggested actions.

> **See also:**
> 
> [Connection configuration](../connections/pydantic_ai.html.md#howto-connection-pydanticai)

## Basic Usage

Provide `db_conn_ids` pointing to two or more database connections and
`table_names` to compare. The operator introspects each table via
`DbApiHook.get_table_schema()` and sends the schemas to the LLM:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_schema_compare.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_schema_compare.py):

```python
@dag(tags=["example"])
def example_llm_schema_compare_basic():
    LLMSchemaCompareOperator(
        task_id="detect_schema_drift",
        prompt="Identify schema mismatches that would break data loading between systems",
        llm_conn_id="pydanticai_default",
        db_conn_ids=["postgres_default", "snowflake_default"],
        table_names=["customers"],
    )


```

## Basic context strategy

By default the schema context sent to the model includes primary keys, foreign keys and
indexes alongside the columns (`context_strategy="full"`). Set
`context_strategy="basic"` to send column names and types only, which shortens the
prompt for tables with many indexes and constraints, or when the comparison is about
columns alone:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_schema_compare.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_schema_compare.py):

```python
@dag(tags=["example"])
def example_llm_schema_compare_basic_context():
    LLMSchemaCompareOperator(
        task_id="detect_schema_drift",
        prompt=(
            "Compare schemas and generate a migration plan. "
            "Flag any differences that would break nightly ETL loads."
        ),
        llm_conn_id="pydanticai_default",
        db_conn_ids=["postgres_source", "snowflake_target"],
        table_names=["customers", "orders"],
        context_strategy="basic",
    )


```

## With Object Storage or a Database Table

> **Note:**
> 
> A source whose connection is not a `DbApiHook` runs on the DataFusion
> engine of `common.sql`, which pins `datafusion` below 52 because the DataFusion
> 52 crate is not supported with `iceberg-core`.

Use `data_sources` with
[`DataSourceConfig`](https://airflow.apache.org/docs/apache-airflow-providers-common-sql/stable/_api/airflow/providers/common/sql/config/index.html#airflow.providers.common.sql.config.DataSourceConfig) to include
object-storage sources (S3, GCS, Azure Blob Storage, Parquet, CSV, Iceberg, etc.) in the comparison.
These can be freely combined with `db_conn_ids`. Whether an entry is
introspected via `DbApiHook` or DataFusion depends on what its `conn_id`
resolves to, not on its `uri`/`format` fields: a `DataSourceConfig`
with neither `uri` nor `format` set only works when `conn_id` resolves
to a `DbApiHook`:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_schema_compare.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_schema_compare.py):

```python
@dag(tags=["example"])
def example_llm_schema_compare_with_object_storage():
    s3_source = DataSourceConfig(
        conn_id="aws_default",
        table_name="customers",
        uri="s3://data-lake/customers/",
        format="parquet",
    )
    # snowflake_default resolves to a DbApiHook, so no uri/format is needed;
    # a plain database table can be listed alongside object-storage sources.
    snowflake_source = DataSourceConfig(conn_id="snowflake_default", table_name="customers")

    LLMSchemaCompareOperator(
        task_id="compare_s3_vs_db",
        prompt="Compare S3 Parquet schema against the Postgres and Snowflake tables and flag breaking changes",
        llm_conn_id="pydanticai_default",
        db_conn_ids=["postgres_default"],
        table_names=["customers"],
        data_sources=[s3_source, snowflake_source],
    )


```

## Customizing the System Prompt

The operator ships with a `DEFAULT_SYSTEM_PROMPT` that teaches the LLM about
cross-system type equivalences (e.g., `varchar` vs `string`, `bigint` vs
`int64`) and severity-level definitions (`critical`, `warning`, `info`).

When you pass a custom `system_prompt`, it **replaces** the default entirely.
If you want to **keep** the built-in rules and add any specific instructions
on top, concatenate them:

```python
from airflow.providers.common.ai.operators.llm_schema_compare import (
    DEFAULT_SYSTEM_PROMPT,
    LLMSchemaCompareOperator,
)

LLMSchemaCompareOperator(
    task_id="compare_with_custom_rules",
    prompt="Compare schemas and flag breaking changes",
    llm_conn_id="pydanticai_default",
    db_conn_ids=["postgres_source", "snowflake_target"],
    table_names=["customers"],
    system_prompt=DEFAULT_SYSTEM_PROMPT
    + ("Project-specific rules:\n" "- Snowflake VARIANT columns are compatible with PostgreSQL jsonb.\n"),
)
```

## TaskFlow Decorator

The `@task.llm_schema_compare` decorator lets you write a function that returns
the prompt. The decorator handles schema introspection, LLM comparison, and
structured output:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_schema_compare.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_schema_compare.py):

```python
@dag(tags=["example"])
def example_llm_schema_compare_decorator():
    @task.llm_schema_compare(
        llm_conn_id="pydanticai_default",
        db_conn_ids=["postgres_source", "snowflake_target"],
        table_names=["customers"],
    )
    def check_migration_readiness(ds=None):
        return f"Compare schemas as of {ds}. Flag breaking changes and suggest migration actions."

    check_migration_readiness()


```

The callable may also return a non-empty `Sequence[UserContent]` for
multimodal inputs -- see
[@task.agent multimodal prompts](agent.html.md#howto-operator-agent-multimodal).

## Human-in-the-Loop Approval

Set `require_approval=True` to pause the task after the comparison and wait
for a human reviewer to approve the result before it is returned. The review
body shows the compatibility verdict, a mismatch severity summary, and the
full result JSON. Rejecting the review, or letting `approval_timeout`
expire with the default `on_approval_timeout="fail"`, fails the task:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_schema_compare.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_schema_compare.py):

```python
@dag(tags=["example"])
def example_llm_schema_compare_approval():
    LLMSchemaCompareOperator(
        task_id="detect_schema_drift_with_approval",
        prompt="Identify schema mismatches that would break data loading between systems",
        llm_conn_id="pydanticai_default",
        db_conn_ids=["postgres_source", "snowflake_target"],
        table_names=["customers"],
        require_approval=True,
        approval_timeout=timedelta(hours=1),
    )


```

`approval_timeout`, `on_approval_timeout`, `allow_modifications`,
`approval_notifiers`, `approval_assigned_users`, and the rest of the approval
behaviour are inherited from
[LLMOperator](llm.html.md#howto-operator-llm).
`decision_policy` is not supported here: the operator runs its own `execute` without the
confidence gate and rejects a policy with a bar at construction.

## Conditional ETL Based on Schema Compatibility

The operator returns a dict with a `compatible` boolean. Use it with
`@task.branch` to gate downstream ETL on schema compatibility:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_schema_compare.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_llm_schema_compare.py):

```python
@dag(tags=["example"])
def example_llm_schema_compare_conditional():
    @task.llm_schema_compare(
        llm_conn_id="pydanticai_default",
        db_conn_ids=["postgres_source", "snowflake_target"],
        table_names=["customers"],
        context_strategy="full",
    )
    def check_before_etl():
        return (
            "Compare schemas and flag any mismatches that would break data loading. "
            "No migrations allowed — report only."
        )

    @task.branch
    def decide(comparison_result):
        if comparison_result["compatible"]:
            return "run_etl"
        return "notify_team"

    comparison = check_before_etl()
    decision = decide(comparison)

    @task(task_id="run_etl")
    def run_etl():
        return "ETL completed"

    @task(task_id="notify_team")
    def notify_team():
        return "Schema drift detected — team notified"

    decision >> [run_etl(), notify_team()]


```

## Structured Output

The operator always returns a dict (serialized from
[`SchemaCompareResult`](../_api/airflow/providers/common/ai/operators/llm_schema_compare/index.html.md#airflow.providers.common.ai.operators.llm_schema_compare.SchemaCompareResult))
with these fields:

- `compatible` (bool): `False` if any critical mismatches exist.
- `mismatches` (list): Each mismatch contains:
  - `source` / `target`: The data source labels.
  - `column`: Column where the mismatch was detected.
  - `source_type` / `target_type`: The data types in each system.
  - `severity`: `"critical"`, `"warning"`, or `"info"`.
  - `description`: Human-readable explanation.
  - `suggested_action`: Recommended resolution.
  - `migration_query`: Suggested migration SQL.
- `summary` (str): High-level summary of the comparison.

## Parameters

- `prompt`: Instructions for the LLM on what to compare and flag.
- `llm_conn_id`: Airflow connection ID for the LLM provider.
- `model_id`: Model identifier (e.g. `"openai:gpt-6.1-sol"`). Overrides the
  connection's extra field.
- `system_prompt`: Instructions included in the LLM system prompt. Defaults to
  `DEFAULT_SYSTEM_PROMPT` which contains cross-system type equivalences and
  severity definitions. Passing a value **replaces** the default, so concatenate
  with `DEFAULT_SYSTEM_PROMPT` to extend it (see
  [Customizing the System Prompt](#howto-operator-llm-schema-compare) above).
- `model_settings`: Pydantic AI `ModelSettings` for the model call, such as
  `temperature` or `max_tokens`. Supports Jinja templating.
- `output_retries`: How many times the model is asked again when its output fails
  validation. Default `None` (Pydantic AI's default).
- `usage_limits`: Optional pydantic-ai `UsageLimits` (or a templated `dict` of
  the same fields) enforced on the run; the task fails when a budget is exceeded.
  Default `None`. See [Usage Limits](llm.html.md#howto-operator-llm-usage-limits).
- `db_conn_ids`: List of database connection IDs to compare. Each must resolve
  to a `DbApiHook`.
- `table_names`: Tables to introspect from each `db_conn_id`.
- `data_sources`: List of `DataSourceConfig` objects for object-storage
  or catalog-managed sources. An entry with neither `uri` nor `format`
  set works only if its `conn_id` resolves to a `DbApiHook`.
- `context_strategy`: `"full"` (default) sends column names and types plus primary
  keys, foreign keys and indexes; `"basic"` sends column names and types only.
- `require_approval`: If `True`, the task pauses after the comparison and
  waits for human review before returning the result.  Default `False`.
- `approval_timeout`: Maximum time to wait for a review (`timedelta`).  `None`
  means wait indefinitely.  Default `None`.
- `on_approval_timeout`: Outcome when `approval_timeout` expires without a
  review: `"fail"` (default), `"approve"`, or `"reject"`.  Requires
  `require_approval=True` and a positive `approval_timeout`.
- `allow_modifications`: If `True`, the reviewer can edit the result JSON
  before approving.  An edit that is not a valid result fails the task with
  `ReviewedOutputValidationError`.  Default `False`.
- `approval_notifiers`: Notifier, or list of notifiers, called once the review
  is open.  Default `None`.
- `approval_assigned_users`: Users allowed to answer the review.  `None`
  (default) lets any user with the permission respond.  Needs Airflow 3.1+.

## Logging

After each LLM call, the operator logs a summary with model name, token usage,
and request count at INFO level. See [AgentOperator logging](agent.html.md#howto-operator-agent)
for details on the log format.

Like [Single prompts: LLMOperator and @task.llm](llm.html.md), the operator also pushes `usage`, `run_id` and the model name to
XCom, on a failed run too. See [Observability (OpenTelemetry tracing)](../observability.html.md).
