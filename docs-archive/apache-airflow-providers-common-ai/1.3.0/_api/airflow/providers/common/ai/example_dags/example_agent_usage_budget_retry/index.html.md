# airflow.providers.common.ai.example_dags.example_agent_usage_budget_retry

Fail an agent task, without retrying, once its usage budget is spent.

Prerequisites:
: - Connection `pydanticai_default` with `conn_type='pydanticai'`,
    `password=<API key>`, `extra='{"model": "anthropic:claude-haiku-4-5-20251001"}'`
  - The provider installed with the `anthropic` extra
  - Airflow 3.3+ for retry policies

## Attributes

## Module Contents

### airflow.providers.common.ai.example_dags.example_agent_usage_budget_retry.spent_budget_policy
