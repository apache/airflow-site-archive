# airflow.providers.common.ai.example_dags.example_anthropic_tool_runner

Answer a question about a database with the Anthropic SDK's tool runner, in an Airflow task.

The agent loop is the Anthropic SDK's own `client.beta.messages.tool_runner`. Airflow
supplies the API key, from a connection, and the tools:
[`AirflowTools`](../../tools/anthropic/index.html.md#airflow.providers.common.ai.tools.anthropic.AirflowTools) turns a `SQLToolset`
into runner tools, with read-only SQL validation, bounded results and Airflow's secret
masker applied to every result.

Before running:

1. Install this provider's `anthropic` and `sql` extras:
   `pip install "apache-airflow-providers-common-ai[anthropic,sql]"`.
2. Create a connection (`LLM_CONN_ID`, default `anthropic_default`) whose password is
   an Anthropic API key. Set its host only to route through a gateway.
3. Create a database connection (`DB_CONN_ID`, default `sql_default`) whose hook is a
   `DbApiHook` (e.g. SQLite, Postgres, MySQL).

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_anthropic_tool_runner.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_anthropic_tool_runner.LLM_MODEL

### airflow.providers.common.ai.example_dags.example_anthropic_tool_runner.DB_CONN_ID

### airflow.providers.common.ai.example_dags.example_anthropic_tool_runner.DEFAULT_QUESTION *= 'Which tables exist, and how many rows does each contain?'*

### airflow.providers.common.ai.example_dags.example_anthropic_tool_runner.example_anthropic_tool_runner()

Answer a question about a database with the Anthropic SDK's tool runner.
