# airflow.providers.common.ai.example_dags.example_openai_agents_approval

Have a person approve each refund an OpenAI Agents SDK support agent wants to issue.

The agent looks orders up on its own, but `issue_refund` sets `needs_approval=True`, so
[`run_durably()`](../../durable/openai_agents/index.html.md#airflow.providers.common.ai.durable.openai_agents.run_durably) pauses the task
in Required Actions for every refund and resumes it with the reviewer's answer.

Before running:

1. Install the SDK and the OpenAI provider:
   `pip install "openai-agents>=0.20.0" "apache-airflow-providers-openai>=2.2.0"`.
2. Create an OpenAI connection (`LLM_CONN_ID`, default `openai_default`) whose
   password is an OpenAI API key. Set its host to the base URL of any other
   OpenAI-compatible endpoint, such as a gateway or a self-hosted server.
3. Use Airflow 3.4 or later, with a standard provider that has
   [`request_input()`](https://airflow.apache.org/docs/apache-airflow-providers-standard/stable/_api/airflow/providers/standard/operators/hitl/index.html#airflow.providers.standard.operators.hitl.request_input).

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_openai_agents_approval.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_openai_agents_approval.LLM_MODEL

### airflow.providers.common.ai.example_dags.example_openai_agents_approval.ORDERS

### airflow.providers.common.ai.example_dags.example_openai_agents_approval.DEFAULT_TICKET *= 'Order A-1001 arrived broken and A-1002 never came. Please refund both in full.'*

### airflow.providers.common.ai.example_dags.example_openai_agents_approval.example_openai_agents_approval()

Resolve a support ticket with an agent whose refunds a person approves in Required Actions.
