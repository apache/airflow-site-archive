# airflow.providers.common.ai.example_dags.example_llm_fallback

Example Dag demonstrating provider failover, and how to drill it.

The Dag never names a fallback provider: `llm_primary_down` carries the chain in
its extra, so the failover topology belongs to whoever administers the connections.

Prerequisites:
: - Connection `llm_primary_down` with `conn_type='pydanticai'`,
    `host='http://127.0.0.1:9/v1'` (a port nothing listens on, standing in for an
    outage), `password=<any value>`, and
    `extra='{"model": "openai:gpt-6.1-terra", "fallback_conn_ids": ["llm_fallback"]}'`
  - Connection `llm_primary_down_no_chain`: same as `llm_primary_down` but with
    `extra='{"model": "openai:gpt-6.1-terra"}'` (no `fallback_conn_ids`) -- used by
    the operator-argument and hook-argument Dags, so the chain visibly comes from the
    task instead of the connection
  - Connection `llm_fallback` with `conn_type='pydanticai'`,
    `password=<API key>`, `extra='{"model": "anthropic:claude-haiku-4-5-20251001"}'`
  - `pip install apache-airflow-providers-common-ai[anthropic]`

Run it as a drill: the task succeeds, and its log reports `model=claude-haiku-...`
rather than the primary's model. Point `llm_primary_down` at a working endpoint
and the same log names the primary instead -- that difference is the evidence the
chain is live, and it is the check to repeat whenever the topology changes.

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_llm_fallback.example_llm_fallback()

### airflow.providers.common.ai.example_dags.example_llm_fallback.example_llm_fallback_operator_argument()

The chain lives on the task, not the connection -- it overrides any chain in extra.

### airflow.providers.common.ai.example_dags.example_llm_fallback.example_llm_fallback_explicit_chain()
