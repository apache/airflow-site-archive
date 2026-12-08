# airflow.providers.common.ai.example_dags.example_openai_agents_data_access

Give an OpenAI Agents SDK agent read access to two warehouse tables and one prefix of a bucket.

Each toolset logs in through an Airflow connection the agent never sees, and limits what
the agent can reach with it: `SQLToolset` to two tables, read-only, and
`ObjectStorageToolset` to one prefix of a bucket.
[`AirflowTools`](../../tools/openai_agents/index.html.md#airflow.providers.common.ai.tools.openai_agents.AirflowTools) hands both to the
agent as function tools.

Before running:

1. Install the SDK, the OpenAI provider and the provider the bucket needs:
   `pip install "openai-agents>=0.20.0" "apache-airflow-providers-openai>=2.2.0" "apache-airflow-providers-amazon[s3fs]"`.
2. Create an OpenAI connection (`LLM_CONN_ID`, default `openai_default`) whose
   password is an OpenAI API key. Set its host to the base URL of any other
   OpenAI-compatible endpoint, such as a gateway or a self-hosted server.
3. Create the two data connections: `warehouse_agent_reader` (a `DbApiHook`
   database, such as Postgres) and `aws_reports_reader` (AWS). Give each credentials
   that can read only what the agent needs.
4. Use Airflow 3.2.1 or later: the task is `async`. On an earlier Airflow, see
   the OpenAI Agents SDK guide's fallback for a sync task.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_openai_agents_data_access.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_openai_agents_data_access.LLM_MODEL

### airflow.providers.common.ai.example_dags.example_openai_agents_data_access.DEFAULT_QUESTION *= 'Why did EMEA revenue drop in October?'*

### airflow.providers.common.ai.example_dags.example_openai_agents_data_access.example_openai_agents_data_access()

Answer a revenue question from the warehouse and the finance reports.
