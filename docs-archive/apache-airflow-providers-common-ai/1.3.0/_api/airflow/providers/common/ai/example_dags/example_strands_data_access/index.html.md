# airflow.providers.common.ai.example_dags.example_strands_data_access

Give a Strands Agents agent bounded access to a warehouse and a bucket.

The agent reads two tables through a `SQLToolset` and one prefix of a bucket through
an `ObjectStorageToolset`. Each toolset logs in through an Airflow connection, and the
[`AirflowTools`](../../tools/strands/index.html.md#airflow.providers.common.ai.tools.strands.AirflowTools) plugin hands their tools
to the agent with Airflow's secret masker applied to every result.

Before running:

1. Install Strands, this provider's `anthropic` and `sql` extras and the Amazon
   provider's `s3fs` extra:
   `pip install "strands-agents>=1.56.0" "apache-airflow-providers-common-ai[anthropic,sql]"
   "apache-airflow-providers-amazon[s3fs]"`.
2. Create a connection (`LLM_CONN_ID`, default `anthropic_default`) whose
   password is an Anthropic API key. Set its host only to route through a gateway.
3. Create `warehouse_agent_reader`, a connection whose hook is a `DbApiHook` and
   whose role can read the `orders` and `customers` tables.
4. Create `aws_reports_reader`, an AWS connection that can read the reports prefix.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_strands_data_access.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_strands_data_access.LLM_MODEL

### airflow.providers.common.ai.example_dags.example_strands_data_access.DEFAULT_QUESTION *= 'Why did EMEA revenue drop in October?'*

### airflow.providers.common.ai.example_dags.example_strands_data_access.example_strands_data_access()

Answer a revenue question from the warehouse and the finance reports.
