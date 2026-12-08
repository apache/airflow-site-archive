# airflow.providers.common.ai.example_dags.example_strands_durable

Run a Strands Agents agent that a task retry resumes from its last checkpoint.

The agent is the one in `example_strands_agent`: an Anthropic model whose API key
comes from an Airflow connection, and a `SQLToolset`'s tools through the
[`AirflowTools`](../../tools/strands/index.html.md#airflow.providers.common.ai.tools.strands.AirflowTools) plugin.
[`invoke_durably()`](../../durable/strands/index.html.md#airflow.providers.common.ai.durable.strands.invoke_durably) runs it, so when
the task fails and Airflow retries it, the agent carries on from the last cycle it
finished instead of starting over.

Before running:

1. Use Airflow 3.3 or later, where the agent's state is kept in the task state store.
2. Install Strands: `pip install "strands-agents>=1.56.0"`. The Anthropic model
   below also needs `anthropic`, which the `anthropic` extra of this provider
   installs.
3. Create a connection (`LLM_CONN_ID`, default `anthropic_default`) whose
   password is an Anthropic API key. Set its host only to route through a gateway.
4. Create a database connection (`DB_CONN_ID`, default `sql_default`) whose
   hook is a `DbApiHook` (e.g. SQLite, Postgres, MySQL).

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_strands_durable.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_strands_durable.LLM_MODEL

### airflow.providers.common.ai.example_dags.example_strands_durable.DB_CONN_ID

### airflow.providers.common.ai.example_dags.example_strands_durable.DEFAULT_QUESTION *= 'Which tables exist, and how many rows does each contain?'*

### airflow.providers.common.ai.example_dags.example_strands_durable.example_strands_durable()

Answer a question about a database with a Strands agent that survives task retries.
