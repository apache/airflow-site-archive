# airflow.providers.common.ai.example_dags.example_adk_agent

Run a Google ADK agent in an Airflow task, with Airflow's SQL toolset as its tools.

The agent is plain ADK: you build the model, the `LlmAgent` and the runner
yourself. Airflow supplies two things. The model's API key comes from an Airflow
connection, and [`AirflowTools`](../../tools/adk/index.html.md#airflow.providers.common.ai.tools.adk.AirflowTools) gives
the agent a `SQLToolset`'s tools, with read-only SQL validation and bounded
results, and with Airflow's secret masker applied to every tool result.

Before running:

1. Install ADK and this provider's `anthropic` and `sql` extras, without Airflow's
   constraints file:
   `pip install "google-adk>=2.9.1" "apache-airflow-providers-common-ai[anthropic,sql]"`.
   ADK requires `websockets` below 16, and the constraints files of Airflow 3.1.8
   and later pin a newer one. The Anthropic model below needs `anthropic` and `SQLToolset` needs
   `sqlglot`.
2. Create a connection (`LLM_CONN_ID`, default `anthropic_default`) whose
   password is an Anthropic API key. Set its host only to route through a gateway.
3. Create a database connection (`DB_CONN_ID`, default `sql_default`) whose
   hook is a `DbApiHook` (e.g. SQLite, Postgres, MySQL).

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_adk_agent.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_adk_agent.LLM_MODEL

### airflow.providers.common.ai.example_dags.example_adk_agent.DB_CONN_ID

### airflow.providers.common.ai.example_dags.example_adk_agent.DEFAULT_QUESTION *= 'Which tables exist, and how many rows does each contain?'*

### airflow.providers.common.ai.example_dags.example_adk_agent.example_adk_agent()

Answer a question about a database with a Google ADK agent.
