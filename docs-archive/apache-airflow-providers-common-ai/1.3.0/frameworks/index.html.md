<a id="howto-frameworks"></a>

# Agent frameworks

This provider is built on [Pydantic AI](https://ai.pydantic.dev/): its operators
and decorators create and run Pydantic AI agents. If you already build agents with
another framework, you do not have to move them to Pydantic AI to run them in Airflow.
Run the agent in a `@task` as you do today, and use this provider for the parts that
need Airflow: models and tools backed by Airflow connections.

## Why Pydantic AI

An Airflow deployment runs on whichever cloud and model vendor its team chose, and the
same Dags often outlive that choice. The provider's own operators are built on Pydantic
AI because it does not tie a Dag to either:

- **No vendor or cloud to commit to.** The same operator reaches OpenAI, Anthropic,
  Gemini, Vertex AI, Bedrock, Azure OpenAI, Mistral, Groq, DeepSeek and self-hosted
  OpenAI-compatible servers such as Ollama and vLLM, through an Airflow connection.
  Moving a Dag to another vendor is a connection change, not a code change. See
  [Supported model providers](../model_providers.html.md).
- **Typed output.** `output_type` makes the agent return a Pydantic model, so the
  task downstream gets fields to read instead of text to parse. See
  [Structured output and XCom](../structured_output.html.md).
- **Tests that do not call a model.** A connection whose model is `test` runs the Dag
  against Pydantic AI's `TestModel`, and a unit test can script the model's replies.
  Neither calls a model provider or spends tokens. See [Develop and test AI tasks locally](../local_development.html.md).
- **A pause before a tool acts.** Pydantic AI's tool approval API is what lets
  `AgentOperator` stop in front of a marked tool call until a person approves it. See
  [Approve an agent's tool calls](../tool_approval.html.md).

Pydantic AI is the recommendation, not a requirement. For a new agent, start with
`AgentOperator`, which gets the most from this provider. If your team has standardized
on Strands, ADK, LangChain, the Anthropic SDK, the OpenAI Agents SDK, the Claude Agent SDK or the OpenAI
Codex SDK, keep that framework: the table below shows what this provider gives an agent written in each one.

## Supported frameworks

A framework is supported when this provider ships code for it and documents it. What
that code takes on differs from one framework to the next, so the table says which part
is Airflow's and which part stays yours.

| Framework | What this provider gives you | Who runs the agent | Install |
|---|---|---|---|
| Pydantic AI, through `AgentOperator` | [`AgentOperator`](../_api/airflow/providers/common/ai/operators/agent/index.html.md#airflow.providers.common.ai.operators.agent.AgentOperator),<br/>`@task.agent`, the `@task.llm` family and every toolset, plus durable<br/>replay, human review, approval gates, retry policies and tracing. | The operator | Included |
| Pydantic AI, your own agent | A model from a connection through `PydanticAIHook`, and every toolset, since they<br/>are Pydantic AI toolsets. `AirflowDurability` adds durable replay<br/>([Durable execution](../durable_execution.html.md)). Guide: [Pydantic AI](pydantic_ai.html.md). | You | Included |
| Strands Agents | The [`AirflowTools`](../_api/airflow/providers/common/ai/tools/strands/index.html.md#airflow.providers.common.ai.tools.strands.AirflowTools) plugin gives<br/>a Strands agent the tools of `SQLToolset`, `HookToolset`,<br/>`ObjectStorageToolset` and the other toolsets, with Airflow's secret masker<br/>applied to every result. `invoke_durably` adds durable execution, with limits on<br/>what a retry resumes ([Durable execution with Strands](strands.html.md#howto-frameworks-strands-durable)). Guide:<br/>[Strands Agents](strands.html.md). | You | `strands-agents` |
| Google ADK | The [`AirflowTools`](../_api/airflow/providers/common/ai/tools/adk/index.html.md#airflow.providers.common.ai.tools.adk.AirflowTools) toolset gives an<br/>ADK agent the same tools, with the same masking. Guide: [Google ADK](adk.html.md). | You | `google-adk` |
| Anthropic SDK tool runner | [`AirflowTools`](../_api/airflow/providers/common/ai/tools/anthropic/index.html.md#airflow.providers.common.ai.tools.anthropic.AirflowTools) hands the same<br/>tools to `client.beta.messages.tool_runner` and makes a tool failure the model<br/>cannot fix fail the task. Guide: [Anthropic SDK tool runner](anthropic.html.md). | You | `[anthropic]` extra |
| OpenAI Agents SDK | [`AirflowTools`](../_api/airflow/providers/common/ai/tools/openai_agents/index.html.md#airflow.providers.common.ai.tools.openai_agents.AirflowTools) holds the<br/>same tools as `FunctionTool` objects for an `Agent`, and makes a tool failure<br/>the model cannot fix fail the task. `run_durably` adds durable execution, with<br/>limits on what a retry replays ([Durable execution](openai_agents.html.md#howto-frameworks-openai-agents-durable)).<br/>Guide: [OpenAI Agents SDK](openai_agents.html.md). | You | `openai-agents` |
| Claude Agent SDK | [`AirflowTools`](../_api/airflow/providers/common/ai/tools/claude_agent_sdk/index.html.md#airflow.providers.common.ai.tools.claude_agent_sdk.AirflowTools) gives the<br/>SDK's agent loop the same tools through an in-process MCP server, and makes a tool<br/>failure the model cannot fix fail the task. Guide: [Claude Agent SDK](claude_agent_sdk.html.md). | You | `[claude-agent-sdk]` extra |
| OpenAI Codex SDK | [`AirflowTools`](../_api/airflow/providers/common/ai/tools/openai_codex/index.html.md#airflow.providers.common.ai.tools.openai_codex.AirflowTools) serves the same<br/>tools to Codex through an MCP server on `127.0.0.1` in the task's event loop,<br/>points Codex at empty temporary directories instead of the worker's `~/.codex`,<br/>and makes a tool failure the model cannot fix fail the task. Guide:<br/>[OpenAI Codex SDK](openai_codex.html.md). | You | `[openai-codex]` extra |
| LangChain | [`LangChainHook`](../_api/airflow/providers/common/ai/hooks/langchain/index.html.md#airflow.providers.common.ai.hooks.langchain.LangChainHook) returns chat<br/>and embedding models configured from a connection, and<br/>[`airflow_toolset_to_langchain_tools()`](../_api/airflow/providers/common/ai/toolsets/langchain_bridge/index.html.md#airflow.providers.common.ai.toolsets.langchain_bridge.airflow_toolset_to_langchain_tools)<br/>turns any toolset into LangChain tools. Guides: [LangChain models: LangChainHook](../hooks/langchain.html.md),<br/>[LangChain tools in both directions](../toolsets/langchain.html.md). | You | `[langchain]` extra |
| LlamaIndex | [`LlamaIndexHook`](../_api/airflow/providers/common/ai/hooks/llamaindex/index.html.md#airflow.providers.common.ai.hooks.llamaindex.LlamaIndexHook) returns<br/>language and embedding models configured from a connection, and embedding and<br/>retrieval operators build a RAG pipeline from them. Guide:<br/>[Document and RAG pipelines](../rag_pipelines.html.md). | No agent | `[llamaindex]` extra |

The Strands, ADK, Anthropic, OpenAI Agents, Claude Agent SDK and OpenAI Codex SDK integrations and
the tracing helper are experimental: they can change or be removed in a minor release of this provider. The
framework-neutral tool interface under them is stable. See [Stable and experimental features](../stability.html.md#howto-stability).

## Tested versions

| Framework | Version | Notes |
|---|---|---|
| Strands Agents | 1.56.0 | Pins `mcp` below 2.2, so installing it downgrades `mcp` if a newer one is<br/>installed. |
| Google ADK | 2.9.1 and 2.15.0 | Requires `websockets` below 16, lower than the version in the constraints files of<br/>Airflow 3.1.8 and later. Releases before 2.14 also cap OpenTelemetry below the<br/>version in the constraints file of Airflow 3.4. See [Google ADK](adk.html.md). |
| OpenAI Agents SDK | 0.20.0, 0.23.1 and 0.24.0 | 0.21.0 and later require `openai>=3`, so installing with a constraints file that<br/>pins `openai` below 3 gives 0.20. |
| Claude Agent SDK | 0.2.168 | Bundles the Claude Code CLI as the subprocess the SDK talks to. |
| OpenAI Codex SDK | 0.163.0 | Its `openai-codex-cli-bin` dependency bundles the `codex` binary, one wheel per<br/>platform of 119 to 152 MB. The adapter needs `mcp` 2.2.0 or later. Strands Agents<br/>1.62 and earlier pin `mcp` below 2.2, so they cannot be installed in the same<br/>environment; later releases allow `mcp` 2.2. |

These are the versions the adapter tests have been run against. Strands and ADK cap
packages below the versions in Airflow's dependency lock, and no Airflow package depends on
the OpenAI Agents SDK, so CI runs their tests in a job of their own, one framework at a time.
The Claude Agent SDK and OpenAI Codex SDK adapters have no such conflict, so CI runs their
tests.

Outside canary runs, the job holds every package already in the CI image at its
installed version with `--override`, so Strands' and ADK's own dependency caps are
overridden. It installs the newest framework release that is older than the repository's
`exclude-newer` window, so it does not show that the versions in the table above work in
the environment a user gets. Canary runs, which include
scheduled and manual runs on `main` and pull requests labeled `canary`, install each
framework's newest release with its own dependency pins instead.

## Choosing a route

Start from the agent you already have:

- **An existing Pydantic AI agent**: keep it, give it a model with `PydanticAIHook` and
  pass Airflow's toolsets to it. See [Pydantic AI](pydantic_ai.html.md).
- **An existing Strands agent**: keep it, and add Airflow's toolsets with the
  `AirflowTools` plugin. See [Strands Agents](strands.html.md).
- **An existing ADK agent**: keep it, and add Airflow's toolsets with the ADK
  `AirflowTools` toolset. See [Google ADK](adk.html.md).
- **A loop written on the Anthropic SDK**: keep it, and pass the tools of
  `AirflowTools` to its tool runner. See [Anthropic SDK tool runner](anthropic.html.md).
- **An existing OpenAI Agents SDK agent**: keep it, and add Airflow's toolsets to its
  `tools` with `AirflowTools`. See [OpenAI Agents SDK](openai_agents.html.md).
- **A loop written on the Claude Agent SDK**: keep it, and hand it Airflow's toolsets with
  `AirflowTools`. See [Claude Agent SDK](claude_agent_sdk.html.md).
- **A loop written on the OpenAI Codex SDK**: keep it, and hand it Airflow's toolsets with
  `AirflowTools`. See [OpenAI Codex SDK](openai_codex.html.md).
- **An existing LangChain agent**: build its model with `LangChainHook` and add
  Airflow's toolsets with `airflow_toolset_to_langchain_tools`.
- **No agent yet, or no preference**: use `AgentOperator` or `@task.agent`. That route
  is the only one with durable replay on by default for a task that can retry, on Airflow
  3.3 and later, and the only one with a built-in human review step, because both are
  implemented on top of Pydantic AI. The Pydantic AI, OpenAI Agents SDK and Strands routes
  can opt in instead, with `AirflowDurability` ([Durable execution](../durable_execution.html.md)) and the
  experimental `run_durably` and `invoke_durably`.

<a id="howto-frameworks-other"></a>

## Any other framework

Every framework can run inside a `@task`, and every framework can call an Airflow hook
from one of its own tools, so a framework that is not in the table above still has a
route. Before you depend on it, check that its dependencies resolve alongside the
provider versions your deployment uses: some frameworks pin versions of packages
Airflow also depends on, such as OpenTelemetry or a vendor SDK.

To give such a framework Airflow's toolsets rather than hand-written tools, build on
the framework-neutral interface in [`airflow.providers.common.ai.tools`](../_api/airflow/providers/common/ai/tools/index.html.md#module-airflow.providers.common.ai.tools), which is
what the Strands, ADK, Anthropic, OpenAI Agents, Claude Agent SDK and OpenAI Codex SDK integrations are
written against:

- [`AirflowTool`](../_api/airflow/providers/common/ai/tools/index.html.md#airflow.providers.common.ai.tools.AirflowTool) is one operation: a name, a
  description, a JSON Schema for its arguments and an async function. Call it through
  `AirflowTool.call`, which applies the secret masker to what the tool returns. A
  failure the model can correct comes back as an error result; any other failure raises
  [`ToolCallError`](../_api/airflow/providers/common/ai/tools/index.html.md#airflow.providers.common.ai.tools.ToolCallError), which should end the run.
- [`ToolResult`](../_api/airflow/providers/common/ai/tools/index.html.md#airflow.providers.common.ai.tools.ToolResult) is what a call returns:
  JSON-compatible content and an explicit `is_error` flag for failures the model can
  correct.
- [`ToolProvider`](../_api/airflow/providers/common/ai/tools/index.html.md#airflow.providers.common.ai.tools.ToolProvider) is anything with an
  `airflow_tools()` method returning `AirflowTool` objects.
  Every toolset this provider ships that reads from a connection implements it, except
  `MCPToolset` and the Agent Skills toolset. `MCPToolset` works in Pydantic AI agents
  and through the LangChain bridge; for Strands, ADK and other frameworks, connect the
  framework's own MCP client to the server.

An adapter maps these onto the framework's own tool type and error status, and makes
sure a `ToolCallError` ends the run rather than reaching the model, as the Strands
plugin does. [`collect_tools()`](../_api/airflow/providers/common/ai/tools/index.html.md#airflow.providers.common.ai.tools.collect_tools) turns the toolsets and
tools an adapter is given into one list, as the Strands, ADK, Anthropic, OpenAI Agents, Claude Agent SDK
and OpenAI Codex SDK adapters do. It accepts toolsets wrapped with `.filtered()`, `.prefixed()` and
`.renamed()`, and raises `TypeError` for any other wrapper.

Blocking hook calls, such as a SQL query, run one at a time in the task's process, so an
agent that calls two database tools at once gets its answers one after the other.

Run a Strands, ADK or OpenAI Agents SDK agent inside
[`agent_framework_tracing()`](../_api/airflow/providers/common/ai/tools/tracing/index.html.md#airflow.providers.common.ai.tools.tracing.agent_framework_tracing) to keep its
spans tied to the task, and free of prompt text unless `[common.ai] capture_content` is
on; see [Observability (OpenTelemetry tracing)](../observability.html.md). For an OpenAI Agents SDK agent, also register
[`AirflowTraceProcessor`](../_api/airflow/providers/common/ai/tools/openai_agents/index.html.md#airflow.providers.common.ai.tools.openai_agents.AirflowTraceProcessor).
