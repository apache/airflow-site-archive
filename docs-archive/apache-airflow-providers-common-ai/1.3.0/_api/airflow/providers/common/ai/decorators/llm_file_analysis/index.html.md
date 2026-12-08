# airflow.providers.common.ai.decorators.llm_file_analysis

TaskFlow decorator for LLM-backed file analysis.

## Functions

## Module Contents

### airflow.providers.common.ai.decorators.llm_file_analysis.llm_file_analysis_task(python_callable=None, \*\*kwargs)

Wrap a callable that returns a prompt into an LLM-backed file-analysis task.

Any file-analysis keyword arguments accepted by
[`LLMFileAnalysisOperator`](../../operators/llm_file_analysis/index.html.md#airflow.providers.common.ai.operators.llm_file_analysis.LLMFileAnalysisOperator),
including `sample_rows`, can be passed through this decorator.
