# airflow.providers.common.ai.example_dags.example_llm_analysis_pipeline

Example DAG: triage support tickets with @task.llm, structured output, and dynamic task mapping.

## Classes

## Functions

## Module Contents

### *class* airflow.providers.common.ai.example_dags.example_llm_analysis_pipeline.TicketAnalysis(/, \*\*data)

Bases: `pydantic.BaseModel`

Structured analysis of a single support ticket.

#### priority *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### category *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### summary *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### suggested_action *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

### airflow.providers.common.ai.example_dags.example_llm_analysis_pipeline.example_llm_analysis_pipeline()

Triage a queue of support tickets: one model call per ticket, typed results, ready for a schedule.
