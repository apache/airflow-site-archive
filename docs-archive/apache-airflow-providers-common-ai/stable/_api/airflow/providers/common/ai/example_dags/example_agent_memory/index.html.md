# airflow.providers.common.ai.example_dags.example_agent_memory

Give an agent memory that outlives the Dag run, with pydantic-ai-harness `Memory`.

`Memory` gives the agent a notebook it reads at the start of a run and writes to with
tools. The notebook lives in a store you choose, so a run tomorrow sees what the agent
wrote today.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_agent_memory.Memory *= None*

### airflow.providers.common.ai.example_dags.example_agent_memory.asyncpg *= None*

### airflow.providers.common.ai.example_dags.example_agent_memory.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_agent_memory.MEMORY_DB

### airflow.providers.common.ai.example_dags.example_agent_memory.MEMORY_CONN_ID

### airflow.providers.common.ai.example_dags.example_agent_memory.example_agent_memory()

### *class* airflow.providers.common.ai.example_dags.example_agent_memory.Customer

#### customer_id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*
