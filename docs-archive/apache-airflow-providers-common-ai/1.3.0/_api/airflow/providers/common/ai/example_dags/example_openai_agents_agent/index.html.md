# airflow.providers.common.ai.example_dags.example_openai_agents_agent

Run an OpenAI Agents SDK agent in an Airflow task, with Airflow's SQL toolset as its tools.

The agent is plain OpenAI Agents SDK: you build the model, the `Agent` and the run
yourself. Airflow supplies three things. The model's client comes from an Airflow
connection; [`AirflowTools`](../../tools/openai_agents/index.html.md#airflow.providers.common.ai.tools.openai_agents.AirflowTools)
gives the agent a `SQLToolset`'s tools, with read-only SQL validation and bounded
results, and with Airflow's secret masker applied to every tool result; and
[`AirflowTraceProcessor`](../../tools/openai_agents/index.html.md#airflow.providers.common.ai.tools.openai_agents.AirflowTraceProcessor) records
the SDK's traces as the task's OpenTelemetry spans instead of sending them to OpenAI.

Before running:

1. Install the SDK and the OpenAI provider:
   `pip install "openai-agents>=0.20.0" "apache-airflow-providers-openai>=2.2.0"`.
2. Create an OpenAI connection (`LLM_CONN_ID`, default `openai_default`) whose
   password is an OpenAI API key. Set its host to the base URL of any other
   OpenAI-compatible endpoint, such as a gateway or a self-hosted server.
3. Create a database connection (`DB_CONN_ID`, default `sql_default`) whose
   hook is a `DbApiHook` (e.g. SQLite, Postgres, MySQL).
4. Use Airflow 3.2.1 or later: the task is `async`. On an earlier Airflow, see
   the OpenAI Agents SDK guide's fallback for a sync task.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_openai_agents_agent.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_openai_agents_agent.LLM_MODEL

### airflow.providers.common.ai.example_dags.example_openai_agents_agent.DB_CONN_ID

### airflow.providers.common.ai.example_dags.example_openai_agents_agent.DEFAULT_QUESTION *= 'Which tables exist, and how many rows does each contain?'*

### airflow.providers.common.ai.example_dags.example_openai_agents_agent.example_openai_agents_agent()

Answer a question about a database with an OpenAI Agents SDK agent.
