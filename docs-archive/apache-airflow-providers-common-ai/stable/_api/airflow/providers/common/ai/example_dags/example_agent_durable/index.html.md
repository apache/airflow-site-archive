# airflow.providers.common.ai.example_dags.example_agent_durable

Example Dags demonstrating durable execution with AgentOperator, @task.agent and a plain @task.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_agent_durable.SQLToolset *= None*

### airflow.providers.common.ai.example_dags.example_agent_durable.example_agent_durable_operator()

The task can retry, so durable execution is on: a retry replays the steps the failed attempt completed.

### airflow.providers.common.ai.example_dags.example_agent_durable.example_agent_durable_decorator()

### airflow.providers.common.ai.example_dags.example_agent_durable.example_airflow_durability_capability()

### airflow.providers.common.ai.example_dags.example_agent_durable.today()

Return today's date in UTC.

### airflow.providers.common.ai.example_dags.example_agent_durable.example_agent_durable_tool_opt_out()

### airflow.providers.common.ai.example_dags.example_agent_durable.get_order(order_id)

Look up an order's status and carrier.

### airflow.providers.common.ai.example_dags.example_agent_durable.track_parcel(carrier, order_id)

Return where a carrier's parcel for an order is.

### airflow.providers.common.ai.example_dags.example_agent_durable.carrier_tools(ctx)

Build the carrier tools for each run.

### airflow.providers.common.ai.example_dags.example_agent_durable.example_agent_durable_toolsets_without_id()

### airflow.providers.common.ai.example_dags.example_agent_durable.reserve_slot(day)

Hold a delivery slot in an in-memory booking session that ends with the attempt.

### airflow.providers.common.ai.example_dags.example_agent_durable.example_agent_durable_opt_out()
