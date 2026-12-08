# airflow.providers.common.ai.example_dags.example_openai_codex

Answer a question about a database with the OpenAI Codex SDK's agent loop, in an Airflow task.

The agent loop is Codex's own, run by the `codex app-server` subprocess that `AsyncCodex`
starts. Airflow supplies the API key, from a connection, and the tools:
[`AirflowTools`](../../tools/openai_codex/index.html.md#airflow.providers.common.ai.tools.openai_codex.AirflowTools) serves a `SQLToolset`
to Codex through an MCP server on `127.0.0.1` in the task's event loop, with read-only SQL
validation, bounded results and Airflow's secret masker applied to every result.
`AirflowTools.serve` and `build_thread_options` also point Codex at empty temporary
directories instead of the worker's `~/.codex`, ask Codex to turn off its own shell and the
other built-in tools that do not belong here, and run the thread in a read-only sandbox that
never asks for approval.

This example is experimental and was not run against a model: the tool round trip, that the
built-in tools are gone from the model's tool list, and that the sandbox refuses writes still
need to be checked by hand; see the guide.

Before running:

1. Install this provider's `openai-codex` and `sql` extras:
   `pip install "apache-airflow-providers-common-ai[openai-codex,sql]"`.
2. Create a connection (`LLM_CONN_ID`, default `openai_default`) whose password is
   an OpenAI API key.
3. Create a database connection (`DB_CONN_ID`, default `sql_default`) whose hook is a
   `DbApiHook` (e.g. SQLite, Postgres, MySQL).

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_openai_codex.LLM_CONN_ID

### airflow.providers.common.ai.example_dags.example_openai_codex.LLM_MODEL

### airflow.providers.common.ai.example_dags.example_openai_codex.DB_CONN_ID

### airflow.providers.common.ai.example_dags.example_openai_codex.DEFAULT_QUESTION *= 'Which tables exist, and how many rows does each contain?'*

### airflow.providers.common.ai.example_dags.example_openai_codex.example_openai_codex()

Answer a question about a database with the OpenAI Codex SDK's agent loop.
