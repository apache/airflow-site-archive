# airflow.providers.common.ai.example_dags.example_adk_data_access

Give a Google ADK agent bounded access to a warehouse and a bucket.

The agent reads two tables through a `SQLToolset` and one prefix of a bucket through
an `ObjectStorageToolset`. Each toolset logs in through an Airflow connection, and
[`AirflowTools`](../../tools/adk/index.html.md#airflow.providers.common.ai.tools.adk.AirflowTools) hands their tools to the
agent with Airflow's secret masker applied to every result.

Before running:

1. Install ADK, this provider's `anthropic` and `sql` extras and the Amazon
   provider's `s3fs` extra, without Airflow's constraints file:
   `pip install "google-adk>=2.9.1" "apache-airflow-providers-common-ai[anthropic,sql]"
   "apache-airflow-providers-amazon[s3fs]"`.
2. Create a connection (`LLM_CONN_ID`, default `anthropic_default`) whose
   password is an Anthropic API key. Set its host only to route through a gateway.
3. Create `warehouse_agent_reader`, a connection whose hook is a `DbApiHook` and
   whose role can read the `orders` and `customers` tables.
4. Create `aws_reports_reader`, an AWS connection that can read the reports prefix.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_adk_data_access.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_adk_data_access.LLM_MODEL

### airflow.providers.common.ai.example_dags.example_adk_data_access.DEFAULT_QUESTION *= 'Why did EMEA revenue drop in October?'*

### airflow.providers.common.ai.example_dags.example_adk_data_access.example_adk_data_access()

Answer a revenue question from the warehouse and the finance reports.
