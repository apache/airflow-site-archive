# `apache-airflow-providers-common-ai`

Run model calls and tool-using agents as Airflow tasks. A task can classify, extract,
summarize or route with any model vendor, or hand a model a set of tools built from your
Airflow connections and let it work. The model comes from a
connection too. The tools carry guardrails such as table allow-lists and secret masking, a
retried agent can replay the calls it already made, and a run can pause for a person to
approve an output or a tool call without holding a worker. [Why Common AI](why_common_ai.html.md) compares
this with a plain `@task`.

## Start here

- [Why Common AI](why_common_ai.html.md): what this provider handles that an agent in a plain `@task`
  leaves to you, and when a plain task is enough.
- [Feature map](features.html.md): what the provider can do, with the page, extra, minimum Airflow
  version and stability of each feature.
- [Quick start](quickstart.html.md): install, connect a vendor, run a two-task Dag and check its output.
- [What you can build](use_cases/index.html.md): jobs a data team already has, each with the Dag that does it.
- [Supported model providers](model_providers.html.md): which vendors work, and the extra, connection and prefix for each.

This is the Dag the quick start runs. The `summarize` task sends the release notes to the
model on the `pydanticai_default` connection; `publish` receives the answer like any
other upstream result:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_quickstart.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_quickstart.py):

```python
from airflow.sdk import dag, task

RELEASE_NOTES = """
Changes since the last release:
- Tasks can now carry a retry policy that decides whether a failure is worth retrying.
- Heartbeat writes are batched, which cut metadata database load by about a third in testing.
- Fixed a crash when two tasks in one Dag file shared a task id.
- Dropped support for Python 3.9.
"""


@dag(schedule=None, tags=["example"])
def quickstart_llm():
    @task.llm(llm_conn_id="pydanticai_default", system_prompt="You write release announcements. Be concise.")
    def summarize(notes: str):
        return f"Summarize these release notes in two sentences for a team status update:\n{notes}"

    @task
    def publish(summary: str) -> dict[str, str | int]:
        print(f"Release summary: {summary}")
        return {"summary": summary, "characters": len(summary)}

    publish(summarize(RELEASE_NOTES))


quickstart_llm()
```

Point `pydanticai_default` at OpenAI, Anthropic, Google, Bedrock or a self-hosted server
and the Dag does not change. [Core concepts](concepts.html.md) explains the ideas behind the provider in one
page.

## When to use this provider

| Use case | Use | Package |
|---|---|---|
| Portable generation, classification, extraction, branching, or a<br/>worker-run agent with toolsets | `common.ai` | `apache-airflow-providers-common-ai` |
| Many prompts through a batch API at half the price, with retry-safe re-attachment<br/>and results landed on object storage | `common.ai` | `apache-airflow-providers-common-ai` ([Batch processing: LLMBatchOperator](operators/llm_batch.html.md)) |
| A vendor's native Embeddings or Responses API, or a batch of raw provider request<br/>bodies (multi-turn, images, non-chat endpoints) | The vendor's own provider | e.g. [apache-airflow-providers-openai](https://airflow.apache.org/docs/apache-airflow-providers-openai/stable/index.html),<br/>[apache-airflow-providers-anthropic](https://airflow.apache.org/docs/apache-airflow-providers-anthropic/stable/index.html),<br/>[apache-airflow-providers-cohere](https://airflow.apache.org/docs/apache-airflow-providers-cohere/stable/index.html) |
| A vendor-managed, server-side agent session (e.g. Anthropic Managed Agents) | The vendor's own provider | e.g. [apache-airflow-providers-anthropic](https://airflow.apache.org/docs/apache-airflow-providers-anthropic/stable/index.html) |

As a rule of thumb: if Airflow should *run* the AI step (and the model should stay
swappable), use `common.ai`; if the Dag *submits work to* a vendor-managed service and
waits for the result, use that vendor's provider.

## apache-airflow-providers-common-ai package

AI/LLM hooks and operators for Airflow pipelines using [pydantic-ai](https://ai.pydantic.dev/).

Release: 1.3.0

## Provider package

This package is for the `common.ai` provider.
All classes for this package are included in the `airflow.providers.common.ai` python package.

## Installation

You can install this package on top of an existing Airflow installation via
`pip install apache-airflow-providers-common-ai`.
For the minimum Airflow version supported, see `Requirements` below.

## Requirements

The minimum Apache Airflow version supported by this provider distribution is `2.11.0`.

| PIP package | Version required |
|---|---|
| `apache-airflow` | `>=2.11.0` |
| `apache-airflow-providers-common-compat` | `>=1.22.0` |
| `apache-airflow-providers-standard` | `>=1.20.0` |
| `httpx2` | `>=2.7` |
| `pydantic-ai-slim` | `>=2.66.0` |
| `structlog` | `>=24.2.0` |

## Optional cross provider package dependencies

Those are dependencies that might be needed in order to use all the features of the package.
You need to install the specified provider distributions in order to use them.

You can install such cross-provider dependencies when installing from PyPI. For example:

```bash
pip install apache-airflow-providers-common-ai[common.sql]
```

| Dependent package | Extra |
|---|---|
| [apache-airflow-providers-common-sql](https://airflow.apache.org/docs/apache-airflow-providers-common-sql) | `common.sql` |
| [apache-airflow-providers-git](https://airflow.apache.org/docs/apache-airflow-providers-git) | `git` |
| [apache-airflow-providers-modal](https://airflow.apache.org/docs/apache-airflow-providers-modal) | `modal` |

## Optional dependencies

These extras install optional third-party libraries that enable additional features of the provider.
Install them when installing from PyPI. For example:

```bash
pip install apache-airflow-providers-common-ai[anthropic]
```

| Extra | Dependencies |
|---|---|
| `anthropic` | `pydantic-ai-slim[anthropic]>=2.66.0`, `anthropic>=1.15.0,<2` |
| `bedrock` | `pydantic-ai-slim[bedrock]>=2.46.0` |
| `google` | `pydantic-ai-slim[google]>=2.66.0`, `google-genai>=2.30.0` |
| `openai` | `pydantic-ai-slim[openai]>=2.66.0`, `openai>=3.31.0` |
| `typesafe` | `typesafe-sdk>=0.6.0` |
| `mcp` | `pydantic-ai-slim[mcp]>=2.46.0` |
| `modal` | `apache-airflow-providers-modal`, `modal>=1.5.2` |
| `opensandbox` | `opensandbox>=1.1.0` |
| `boat` | `boat-sdk>=1.9.3` |
| `openshell` | `openshell>=0.1.2,<0.2`, `grpcio>=1.78.0`, `protobuf>=6.31.1` |
| `code-mode` | `pydantic-ai-harness[codemode]>=0.35.0` |
| `shields` | `pydantic-ai-shields>=0.3.4` |
| `skills` | `apache-airflow-providers-git>=0.4.0`, `pydantic-ai-harness[skills]>=0.66.0`, `pydantic-ai-skills>=1.2.0,<2` |
| `islo` | `islo>=0.3.19` |
| `avro` | `fastavro>=1.10.0; python_version < "3.14"`, `fastavro>=1.12.1; python_version >= "3.14"` |
| `parquet` | `pyarrow>=18.0.0; python_version < '3.14'`, `pyarrow>=22.0.0; python_version >= '3.14'` |
| `sql` | `apache-airflow-providers-common-sql>=3.2.0`, `sqlglot>=30.0.0` |
| `common.sql` | `apache-airflow-providers-common-sql>=3.2.0` |
| `langchain` | `langchain>=1.0.0` |
| `llamaindex` | `dataclasses-json>=0.6.7`, `llama-index-core>=0.14.5`, `llama-index-embeddings-openai>=0.7.0`, `llama-index-llms-openai>=0.8.4` |
| `pdf` | `pypdf>=4.0.0` |
| `docx` | `python-docx>=1.1.2` |
| `git` | `apache-airflow-providers-git` |
| `claude-agent-sdk` | `claude-agent-sdk>=0.2.160` |
| `openai-codex` | `openai-codex>=0.163.0`, `mcp>=2.2.0`, `uvicorn>=0.31.1` |

## Downloading official packages

You can download officially released packages and verify their checksums and signatures from the
[Official Apache Download site](https://downloads.apache.org/airflow/providers/)

* [The apache-airflow-providers-common-ai 1.3.0 sdist package](https://downloads.apache.org/airflow/providers/apache_airflow_providers_common_ai-1.3.0.tar.gz) ([asc](https://downloads.apache.org/airflow/providers/apache_airflow_providers_common_ai-1.3.0.tar.gz.asc), [sha512](https://downloads.apache.org/airflow/providers/apache_airflow_providers_common_ai-1.3.0.tar.gz.sha512))
* [The apache-airflow-providers-common-ai 1.3.0 wheel package](https://downloads.apache.org/airflow/providers/apache_airflow_providers_common_ai-1.3.0-py3-none-any.whl) ([asc](https://downloads.apache.org/airflow/providers/apache_airflow_providers_common_ai-1.3.0-py3-none-any.whl.asc), [sha512](https://downloads.apache.org/airflow/providers/apache_airflow_providers_common_ai-1.3.0-py3-none-any.whl.sha512))
