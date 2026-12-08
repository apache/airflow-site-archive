# airflow.providers.common.ai.example_dags.example_llm_retry_policy

Example DAG demonstrating LLM-powered retry policies.

`llm_policy` is the plain form: a text model classifies the failure and decides whether to
retry and how long to wait, guided by its instructions. `patient_policy` and the
decision-model policies are `ClassifierRetryPolicy`: the model only names the kind of failure
and the policy's table decides the action, the delay and how sure the model has to be.

Prerequisites:
: - Connection `pydanticai_default` with `conn_type='pydanticai'`,
    `password=<API key>`, `extra='{"model": "anthropic:claude-haiku-4-5-20251001"}'`
  - `pip install apache-airflow-providers-common-ai[anthropic]`
  - For the decision-model Dag: a connection `decision_default` whose model is a decision
    model, as set up in the "Decision models" guide. Its confidence bars were calibrated on
    `typesafe:jev-1.13.0`; measure them again for another model.

## Attributes

## Module Contents

### airflow.providers.common.ai.example_dags.example_llm_retry_policy.llm_policy
