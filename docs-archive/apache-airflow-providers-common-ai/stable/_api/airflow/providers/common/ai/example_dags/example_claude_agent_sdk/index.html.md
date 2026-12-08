# airflow.providers.common.ai.example_dags.example_claude_agent_sdk

Answer a question about a database with the Claude Agent SDK's agent loop, in an Airflow task.

The agent loop is the SDK's own `query()`, which runs the bundled Claude Code CLI as a
subprocess. Airflow supplies the API key, from a connection, and the tools:
[`AirflowTools`](../../tools/claude_agent_sdk/index.html.md#airflow.providers.common.ai.tools.claude_agent_sdk.AirflowTools) serves a
`SQLToolset` to the CLI through an in-process MCP server, with read-only SQL validation,
bounded results and Airflow's secret masker applied to every result. `AirflowTools.build_options`
also turns off the CLI's built-in tools and every settings source on the worker, so the only
tools the model can call are Airflow's.

Before running:

1. Install this provider's `claude-agent-sdk` extra:
   `pip install "apache-airflow-providers-common-ai[claude-agent-sdk]"`.
2. Create a connection (`LLM_CONN_ID`, default `anthropic_default`) whose password is
   an Anthropic API key.
3. Create a database connection (`DB_CONN_ID`, default `sql_default`) whose hook is a
   `DbApiHook` (e.g. SQLite, Postgres, MySQL).

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_claude_agent_sdk.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_claude_agent_sdk.LLM_MODEL

### airflow.providers.common.ai.example_dags.example_claude_agent_sdk.DB_CONN_ID

### airflow.providers.common.ai.example_dags.example_claude_agent_sdk.DEFAULT_QUESTION *= 'Which tables exist, and how many rows does each contain?'*

### airflow.providers.common.ai.example_dags.example_claude_agent_sdk.example_claude_agent_sdk()

Answer a question about a database with the Claude Agent SDK's agent loop.
