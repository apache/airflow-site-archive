# airflow.providers.common.ai.example_dags.example_agent_loop_budget

Revise a draft until a judge passes it, within a dollar and a token budget, using a task loop.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_agent_loop_budget.log

### airflow.providers.common.ai.example_dags.example_agent_loop_budget.THRESHOLD *= 0.9*

### airflow.providers.common.ai.example_dags.example_agent_loop_budget.MAX_USD

### airflow.providers.common.ai.example_dags.example_agent_loop_budget.MAX_TOKENS *= 500000*

### airflow.providers.common.ai.example_dags.example_agent_loop_budget.INCIDENT_NOTES *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""09:12 UTC p95 latency on the orders API jumps from 180 ms to 4 s.
09:20 Checkout errors at 12% in eu-west. Other regions normal.
09:41 Cause: a connection pool limit lowered in this morning's config deploy.
09:55 Config rolled back. Error rate falling, 2% at 10:05.
Next update at 10:30 UTC.
"""
```

</details>

### airflow.providers.common.ai.example_dags.example_agent_loop_budget.JUDGE_INSTRUCTIONS *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""Score a customer status page update from 0 to 1 against this style guide, and give one
sentence of feedback on what to fix. Score 1 only if every rule holds.

1. Every fact matches the incident notes.
2. The first sentence says which customers are affected and how.
3. No internal terms: no metric names, config, deploys, connection pools or rollbacks.
4. At most 80 words.
5. It ends with the time of the next update.
"""
```

</details>

### *class* airflow.providers.common.ai.example_dags.example_agent_loop_budget.Score(/, \*\*data)

Bases: `pydantic.BaseModel`

The judge's verdict on one draft.

#### score *: [float](https://docs.python.org/3/builtins/functions.html#float)*

#### feedback *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

### airflow.providers.common.ai.example_dags.example_agent_loop_budget.example_agent_loop_budget()
