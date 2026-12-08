# airflow.providers.common.ai.example_dags.example_llm_approval

Example Dag: LLM output that a person approves, edits or rejects before a downstream task uses it.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_llm_approval.CHANGE *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""
Webhook deliveries that fail with a 5xx response are now retried three times
with exponential backoff before the delivery is logged as failed.
Previously a single failed delivery dropped the event.
"""
```

</details>

### airflow.providers.common.ai.example_dags.example_llm_approval.example_llm_approval()
