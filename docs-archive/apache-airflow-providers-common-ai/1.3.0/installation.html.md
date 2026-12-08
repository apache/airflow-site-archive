<a id="howto-installation"></a>

# Installation

The provider needs Airflow 2.11 or later. Install it with the extra that matches the
model vendor your connection will point at:

```bash
pip install "apache-airflow-providers-common-ai[openai]"
```

Quote the package name so the brackets survive your shell. Swap `openai` for
`anthropic`, `google` or `bedrock` as needed, or combine several extras with a
comma. The minimum versions of `apache-airflow` and `pydantic-ai-slim` are listed in
the requirements table on the [landing page](index.html.md).

## Choosing extras

The provider's extras split into a few groups:

* **Model providers** (`openai`, `anthropic`, `google`, `bedrock`, `typesafe`):
  pick the one matching your `llm_conn_id` connection ([Supported model providers](model_providers.html.md) maps
  vendors to extras, prefixes and connection types). `typesafe` differs from the rest
  in kind: it installs a decision model that answers typed questions and cannot write
  text (see [Decision models](decision_models.html.md)). Other decision models, behind the System One API,
  need no extra. The first four mirror the identically named
  `pydantic-ai-slim` optional dependency groups, and `typesafe` adds the `typesafe-sdk`
  the built-in adapter talks to; pydantic-ai supports more model providers
  than these, each under its own extra name, so check the
  [pydantic-ai install docs](https://ai.pydantic.dev/install/#slim-install) for the full list.
* **Agent tooling** (`mcp`, `skills`, `code-mode`, `shields`, `modal`,
  `opensandbox`, `openshell`, `boat`, `islo`): MCP servers, Agent Skills, code-mode
  tool execution, shield capabilities (input/output guards, tool guards, cost tracking),
  and the hosted Modal, Boat and Islo backends and the self-hosted OpenSandbox and
  OpenShell backends for
  [sandboxed execution](sandbox/index.html.md).
* **Document loading** (`pdf`, `docx`, `avro`, `parquet`): file formats for
  document pipelines.
* **Retrieval / SQL** (`sql`, `common.sql`, `langchain`, `llamaindex`): RAG and
  SQL-schema tooling.
* **Git-backed content** (`git`): pulling Agent Skills or documents from a git connection.

The `Optional dependencies` table on the [landing page](index.html.md) lists the exact
package each extra installs.

## Features gated on the Airflow version

The provider runs on Airflow 2.11, but some features need a newer Airflow version:

| Feature | Needs |
|---|---|
| The `skills` and `git` extras (`apache-airflow-providers-git` needs Airflow 3) | Airflow 3.0 |
| The `modal` extra and the Modal sandbox backend (`apache-airflow-providers-modal`<br/>needs Airflow 3) | Airflow 3.0 |
| [Approval gates](approval_gates.html.md) and [HITL review](hitl_review.html.md) | Airflow 3.1 |
| The **Model** field in the connection form; on older Airflow versions put the model in<br/>**Extra**, for example `{"model": "openai:gpt-6.1-sol"}` | Airflow 3.2 |
| [Retry policies](retry_policies.html.md) | Airflow 3.3 |
| [Durable execution](durable_execution.html.md) without configuring<br/>`[common.ai] durable_cache_path` (the task state store) | Airflow 3.3 |
| [Tool approval](tool_approval.html.md) that pauses the task; on older Airflow versions a tool<br/>marked for approval fails the task | Airflow 3.3 |
| A [structured output](structured_output.html.md) reaching downstream tasks as the<br/>Pydantic model; on older Airflow versions it arrives as a `dict` | Airflow 3.3 |
| [Usage limits](operators/agent.html.md#agent-usage-budget) counted across every retry of a task; on<br/>older Airflow versions each attempt starts a fresh count | Airflow 3.3 |
| The [AI Model tab](observability.html.md#howto-observability-model-tab) on the task instance page | Airflow 3.4 |

## Airflow 2.11

On Airflow 2.11 the operators, decorators, hooks and toolsets run as they do on Airflow
3.0, apart from the table above. Three things differ from an Airflow 3 install:

* The examples in these docs import `dag`, `task` and `Param` from `airflow.sdk`.
  On Airflow 2 import `dag` and `task` from `airflow.decorators` and `Param` from
  `airflow.models.param`; the provider's own imports stay the same.
* Install Airflow with its constraints file as usual, then add the provider without it. The
  Airflow 2.11 constraints pin `apache-airflow-providers-common-compat` and
  `apache-airflow-providers-common-sql` to releases older than this provider needs.
  Installing Airflow 2.11.0 without its constraints can also pull in a `universal-pathlib`
  0.3 release, which Airflow 2's `ObjectStoragePath` rejects; 2.11.1 and later cap it.
  Leave out the `skills`, `git` and `modal` extras: they need Airflow 3, and without
  constraints `pip` upgrades Airflow to satisfy them.
* Python 3.11 to 3.12: the provider needs 3.11 or later, and Airflow 2.11 supports up to 3.12.

## Next steps

* [Quick start](quickstart.html.md) creates a connection and runs a first `@task.llm`.
* [Pydantic AI connection](connections/pydantic_ai.html.md) covers every connection field and the vendor-specific
  connection types.
* [Installing from sources](installing-providers-from-sources.html.md) covers verifying and installing a release
  artifact by hand.
