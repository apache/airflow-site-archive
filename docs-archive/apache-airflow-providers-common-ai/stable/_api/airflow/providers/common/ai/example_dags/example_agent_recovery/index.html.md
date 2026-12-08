# airflow.providers.common.ai.example_dags.example_agent_recovery

Example Dag: an agent task that keeps its progress through a provider outage.

`fallback_conn_ids` moves a failed model request to the next connection inside the
attempt, and that connection continues the run from the same message history.
Durable execution, on by default on Airflow 3.3+ because the task can retry, keeps what
each attempt completed, so when every connection fails, or the worker running the task
dies, the retry replays those steps and continues the run on whichever connection
answers.

Prerequisites:
: - Connection `llm_primary` with `conn_type='pydanticai'`, `password=<API key>`
    and `extra='{"model": "openai:gpt-6.1-terra"}'`
  - Connection `llm_standby` with `conn_type='pydanticai'`, `password=<API key>`
    and `extra='{"model": "anthropic:claude-sonnet-5"}'`
  - Connection `warehouse` to a database with an `orders` table
  - The provider installed with the `anthropic`, `openai` and `sql` extras
  - On Airflow before 3.3, `durable=True` on the task and `[common.ai] durable_cache_path`
    set to shared storage

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_agent_recovery.SQLToolset *= None*

### airflow.providers.common.ai.example_dags.example_agent_recovery.example_agent_recovery()
