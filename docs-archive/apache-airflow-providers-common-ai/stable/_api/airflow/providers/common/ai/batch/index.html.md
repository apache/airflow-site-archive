# airflow.providers.common.ai.batch

Batch execution for `@task.llm_batch`.

The extension points for other packages, all experimental, are `BatchAdapter` (the contract a
provider batch engine implements), `BatchRequest` (one input item) and
`register_adapter()` (how another provider package plugs its adapter in).

## Submodules

* [airflow.providers.common.ai.batch.base](base/index.html.md)
* [airflow.providers.common.ai.batch.dispatch](dispatch/index.html.md)
* [airflow.providers.common.ai.batch.output_schema](output_schema/index.html.md)
* [airflow.providers.common.ai.batch.polling](polling/index.html.md)
* [airflow.providers.common.ai.batch.pydantic_ai_backend](pydantic_ai_backend/index.html.md)
* [airflow.providers.common.ai.batch.results](results/index.html.md)
* [airflow.providers.common.ai.batch.state](state/index.html.md)
