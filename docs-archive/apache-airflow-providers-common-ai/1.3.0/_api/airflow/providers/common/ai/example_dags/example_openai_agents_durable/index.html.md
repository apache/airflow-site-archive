# airflow.providers.common.ai.example_dags.example_openai_agents_durable

Run an OpenAI Agents SDK agent whose completed model and tool calls a task retry replays.

The agent is the one in `example_openai_agents_agent`: a model whose client comes from
an Airflow connection, and a `SQLToolset`'s tools through
[`AirflowTools`](../../tools/openai_agents/index.html.md#airflow.providers.common.ai.tools.openai_agents.AirflowTools).
[`run_durably()`](../../durable/openai_agents/index.html.md#airflow.providers.common.ai.durable.openai_agents.run_durably) runs it, so
when the task fails and Airflow retries it, the calls the failed try completed return
what they returned then instead of running again.

Before running:

1. Install the SDK and the OpenAI provider:
   `pip install "openai-agents>=0.20.0" "apache-airflow-providers-openai>=2.2.0"`.
2. Create an OpenAI connection (`LLM_CONN_ID`, default `openai_default`) whose
   password is an OpenAI API key. Set its host to the base URL of any other
   OpenAI-compatible endpoint, such as a gateway or a self-hosted server.
3. Create a database connection (`DB_CONN_ID`, default `sql_default`) whose
   hook is a `DbApiHook` (e.g. SQLite, Postgres, MySQL).
4. On Airflow before 3.3, set `[common.ai] durable_cache_path` to where the journal
   is kept; from 3.3 on it is kept in the task state store.
5. Use Airflow 3.2.1 or later: the task is `async`. On an earlier Airflow, see
   the OpenAI Agents SDK guide's fallback for a sync task.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_openai_agents_durable.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_openai_agents_durable.LLM_MODEL

### airflow.providers.common.ai.example_dags.example_openai_agents_durable.DB_CONN_ID

### airflow.providers.common.ai.example_dags.example_openai_agents_durable.DEFAULT_QUESTION *= 'Which tables exist, and how many rows does each contain?'*

### airflow.providers.common.ai.example_dags.example_openai_agents_durable.example_openai_agents_durable()

Answer a question about a database with an OpenAI Agents SDK agent that survives task retries.
