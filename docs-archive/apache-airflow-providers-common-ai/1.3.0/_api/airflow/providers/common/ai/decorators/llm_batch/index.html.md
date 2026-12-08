# airflow.providers.common.ai.decorators.llm_batch

TaskFlow decorator for `@task.llm_batch`.

The user writes a function that **returns the batch's inputs** (a
`list[str]` or `list[BatchRequest]`), not a single prompt: a batch submits
many requests at once.

## Functions

## Module Contents

### airflow.providers.common.ai.decorators.llm_batch.llm_batch_task(python_callable=None, \*\*kwargs)

Wrap a function that returns a batch's inputs into an `@task.llm_batch` task.

The function body constructs the list of inputs (it can use Airflow
context, XCom, etc.). Results are written to `result_path` as JSONL;
the XCom value is a manifest describing where to find them (see
[`LLMBatchOperator`](../../operators/llm_batch/index.html.md#airflow.providers.common.ai.operators.llm_batch.LLMBatchOperator)).

Usage:

```default
@task.llm_batch(
    llm_conn_id="pydanticai_default",
    model_id="openai:gpt-6.1-sol",
    result_path="s3://bucket/prefix/{{ run_id }}",
)
def build_prompts(rows: list[str]) -> list[str]:
    return [f"Summarize: {row}" for row in rows]
```

With structured output:

```default
@task.llm_batch(
    llm_conn_id="pydanticai_default",
    model_id="openai:gpt-6.1-sol",
    result_path="s3://bucket/prefix/{{ run_id }}",
    output_type=Diagnosis,
)
def build_prompts(rows: list[str]) -> list[str]:
    return [f"Diagnose: {row}" for row in rows]
```

* **Parameters:**
  **python_callable** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *|* *None*) -- Function to decorate.
