# airflow.providers.common.ai.example_dags.example_pydantic_ai_agent

Run a Pydantic AI agent you build yourself, with Airflow's toolsets as its tools.

`AgentOperator` builds the agent for you. When you already have a Pydantic AI agent,
keep it and run it in an ordinary `@task`: `PydanticAIHook` gives it a model from an
Airflow connection, and Airflow's toolsets are Pydantic AI toolsets, so they go straight
into `toolsets=`.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_pydantic_ai_agent.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_pydantic_ai_agent.DB_CONN_ID

### airflow.providers.common.ai.example_dags.example_pydantic_ai_agent.FILES

### airflow.providers.common.ai.example_dags.example_pydantic_ai_agent.FILES_CONN_ID

### airflow.providers.common.ai.example_dags.example_pydantic_ai_agent.DEFAULT_QUESTION *= "Does the September report's revenue match the orders table?"*

### airflow.providers.common.ai.example_dags.example_pydantic_ai_agent.example_pydantic_ai_agent()

Answer a question across a database and a reports bucket with your own agent.
