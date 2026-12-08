# airflow.providers.common.ai.example_dags.example_llm

Example DAGs demonstrating LLMOperator and @task.llm usage.

## Classes

## Functions

## Module Contents

### *class* airflow.providers.common.ai.example_dags.example_llm.Entities(/, \*\*data)

Bases: `pydantic.BaseModel`

Named entities extracted from a text.

#### names *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

#### locations *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

### airflow.providers.common.ai.example_dags.example_llm.example_llm_operator()

### airflow.providers.common.ai.example_dags.example_llm.example_llm_operator_structured()

### airflow.providers.common.ai.example_dags.example_llm.example_llm_operator_model_settings()

### airflow.providers.common.ai.example_dags.example_llm.example_llm_decorator()

### airflow.providers.common.ai.example_dags.example_llm.example_llm_decorator_structured()

### airflow.providers.common.ai.example_dags.example_llm.example_llm_operator_usage_limits()

### airflow.providers.common.ai.example_dags.example_llm.example_llm_operator_templated_usage_limits()

### *class* airflow.providers.common.ai.example_dags.example_llm.LogNotifier(message)

Bases: `airflow.providers.common.compat.notifier.BaseNotifier`

BaseNotifier class for sending notifications.

It can be used asynchronously (preferred) if async_notify\`is implemented and/or
synchronously if \`notify is implemented.

Currently, the Dag/Task state change callbacks run on the Dag Processor and only support sync usage.

Usage::
: # Asynchronous usage
  await Notifier(context)
  <br/>
  # Synchronous usage
  notifier = Notifier()
  notifier(context)

#### template_fields *= ('message',)*

#### message

#### notify(context)

Send a notification (sync).

Implementing this is a requirement for running this notifier in the Dag processor, which is where the
on_success_callback and on_failure_callback run.

* **Parameters:**
  **context** -- The airflow context

### airflow.providers.common.ai.example_dags.example_llm.example_llm_operator_approval()
