# airflow.providers.common.ai.example_dags.example_strands_agent

Run a Strands Agents agent in an Airflow task, with Airflow's SQL toolset as its tools.

The agent is plain Strands: you build the model and the `Agent` yourself and call
it as you would anywhere else. Airflow supplies two things. The model's API key comes
from an Airflow connection, and the
[`AirflowTools`](../../tools/strands/index.html.md#airflow.providers.common.ai.tools.strands.AirflowTools) plugin gives the agent a
`SQLToolset`'s tools, with read-only SQL validation and bounded results, and with
Airflow's secret masker applied to every tool result.

Before running:

1. Install Strands and this provider's `anthropic` and `sql` extras:
   `pip install "strands-agents>=1.56.0" "apache-airflow-providers-common-ai[anthropic,sql]"`.
   The Anthropic model below needs `anthropic` and `SQLToolset` needs `sqlglot`.
2. Create a connection (`LLM_CONN_ID`, default `anthropic_default`) whose
   password is an Anthropic API key. Set its host only to route through a gateway.
3. Create a database connection (`DB_CONN_ID`, default `sql_default`) whose
   hook is a `DbApiHook` (e.g. SQLite, Postgres, MySQL).

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_strands_agent.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_strands_agent.LLM_MODEL

### airflow.providers.common.ai.example_dags.example_strands_agent.DB_CONN_ID

### airflow.providers.common.ai.example_dags.example_strands_agent.DEFAULT_QUESTION *= 'Which tables exist, and how many rows does each contain?'*

### airflow.providers.common.ai.example_dags.example_strands_agent.example_strands_agent()

Answer a question about a database with a Strands agent.
