# airflow.providers.common.ai.example_dags.example_pydantic_ai_hook

Example DAGs demonstrating PydanticAIHook and direct pydantic-ai Agent usage.

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_pydantic_ai_hook.example_pydantic_ai_hook()

### airflow.providers.common.ai.example_dags.example_pydantic_ai_hook.example_pydantic_ai_structured_output()

### airflow.providers.common.ai.example_dags.example_pydantic_ai_hook.example_task_with_toolsets()

Use toolsets directly in a @task function without AgentOperator.

### airflow.providers.common.ai.example_dags.example_pydantic_ai_hook.example_pydantic_ai_spec_file()

Load agent settings from a YAML spec file instead of inline code.

The spec file (`example_agent_spec.yaml`) declares model, instructions,
model_settings, retries, etc. If `model_id` or the connection's `model`
extra is set, that hook model takes precedence over the file's model.
