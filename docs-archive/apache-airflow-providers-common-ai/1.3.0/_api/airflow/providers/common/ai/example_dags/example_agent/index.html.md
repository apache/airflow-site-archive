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

### *class* airflow.providers.common.ai.example_dags.example_agent.ListModelsToolset(http_conn_id='my_api')

Bases: [`airflow.providers.common.ai.utils.toolset_base.AirflowToolset`](../../utils/toolset_base/index.html.md#airflow.providers.common.ai.utils.toolset_base.AirflowToolset)

List the models the server hosts: a fixed `GET /v1/models` on an HTTP connection.

#### agent_template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('http_conn_id',)*

#### http_conn_id *= 'my_api'*

#### *property* id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

An ID for the toolset that is unique among all toolsets registered with the same agent.

If you're implementing a concrete implementation that users can instantiate more than once, you should let them optionally pass a custom ID to the constructor and return that here.

A toolset needs to have an ID in order to be used in a durable execution environment like Temporal, in which case the ID will be used to identify the toolset's activities within the workflow.

IDs wrapped in angle brackets ('<agent>' for an agent's own function toolset, '<output>' for
its output tools) name a role the framework fills on the user's behalf rather than a registered
toolset. Don't return one from your own toolset.

#### *async* get_tools(ctx)

The tools that are available in this toolset.

#### *async* execute_tool(name, tool_args, \*, ctx, tool)

Run tool `name` with validated `tool_args` and return its result unmasked.

This is the method a subclass implements; `call_tool()` runs it and masks what it
returns. `ctx` and `tool` are keyword-only so that arguments can be added here later
without breaking subclasses.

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
