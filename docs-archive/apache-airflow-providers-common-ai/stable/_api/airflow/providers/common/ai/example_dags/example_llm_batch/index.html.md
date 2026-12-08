# airflow.providers.common.ai.example_dags.example_llm_batch

Example Dags for `LLMBatchOperator` and `@task.llm_batch`.

Each Dag submits a handful of product reviews to a provider batch API, waits
for the batch in deferrable mode, lands the results as JSONL on object storage
and reads them back in a downstream task. `pydanticai_default` is a
`pydanticai` connection whose password is the provider API key.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_llm_batch.REVIEWS *= ['Absolutely loved it, would buy again.', 'Broke after one use, very disappointed.', 'Does what...*

### airflow.providers.common.ai.example_dags.example_llm_batch.RESULT_ROOT *= 's3://my-bucket/llm-batch/{{ dag.dag_id }}/{{ run_id }}'*

### *class* airflow.providers.common.ai.example_dags.example_llm_batch.Sentiment(/, \*\*data)

Bases: `pydantic.BaseModel`

Structured output requested from every request in the batch.

#### label *: Literal['positive', 'negative', 'neutral']*

#### confidence *: [float](https://docs.python.org/3/builtins/functions.html#float)*

#### reason *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

### airflow.providers.common.ai.example_dags.example_llm_batch.summarize_manifest(manifest)

Read the landed JSONL rows back; the XCom value is only the manifest.

### airflow.providers.common.ai.example_dags.example_llm_batch.example_llm_batch_operator()

### airflow.providers.common.ai.example_dags.example_llm_batch.example_llm_batch_decorator()

### airflow.providers.common.ai.example_dags.example_llm_batch.example_llm_batch_provider_params()

### airflow.providers.common.ai.example_dags.example_llm_batch.example_llm_batch_gemini()

### airflow.providers.common.ai.example_dags.example_llm_batch.example_llm_batch_per_request_overrides()
