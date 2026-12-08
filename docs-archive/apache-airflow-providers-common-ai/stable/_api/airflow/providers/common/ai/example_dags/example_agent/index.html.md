# airflow.providers.common.ai.example_dags.example_agent

Example DAGs demonstrating AgentOperator, @task.agent, and toolsets.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_agent.SQLToolset *= None*

### airflow.providers.common.ai.example_dags.example_agent.CodeMode *= None*

### *class* airflow.providers.common.ai.example_dags.example_agent.Analysis(/, \*\*data)

Bases: `pydantic.BaseModel`

Structured analysis output for the agent example.

#### summary *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### top_items *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

#### row_count *: [int](https://docs.python.org/3/builtins/functions.html#int)*

### airflow.providers.common.ai.example_dags.example_agent.example_agent_operator_sql()

### airflow.providers.common.ai.example_dags.example_agent.example_agent_operator_hook()

### airflow.providers.common.ai.example_dags.example_agent.example_agent_self_hosted()

### airflow.providers.common.ai.example_dags.example_agent.example_agent_decorator()

### airflow.providers.common.ai.example_dags.example_agent.example_agent_structured_output()

### airflow.providers.common.ai.example_dags.example_agent.example_agent_chain()

### airflow.providers.common.ai.example_dags.example_agent.example_agent_operator_hitl_review()

AgentOperator with HITL review - a human approves output via hitl-review plugin UI.

### airflow.providers.common.ai.example_dags.example_agent.example_agent_operator_code_mode()

### airflow.providers.common.ai.example_dags.example_agent.example_agent_session()

Resume a conversation across runs via `message_history`.

The agent step seeds itself with the prior transcript and re-emits the
updated transcript to XCom (key `message_history`). Loading and storing
that transcript under a session key is the DAG's job -- here, a JSON file in
object storage keyed by `session_id`. Swap the path for `s3://` /
`gs://` in a deployment.

### airflow.providers.common.ai.example_dags.example_agent.example_agent_dynamic_system_prompt()
