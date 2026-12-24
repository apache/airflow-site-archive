<a id="howto-features"></a>

# Feature map

Most of the provider's operators and decorators run
[Pydantic AI](https://ai.pydantic.dev/) agents, with the model taken from an Airflow
connection. A feature that calls a model through those connections also needs the extra
for your model vendor ([Supported model providers](model_providers.html.md)); the **Extra** column lists what it needs
on top of that, and a bare name there is an extra of this provider. [Installation](installation.html.md)
lists the features that need a newer Airflow than the provider's 2.11, and
[Stable and experimental features](stability.html.md) says which features are stable.

## Run a model or an agent

| Feature | What it does | Extra |
|---|---|---|
| [@task.llm](operators/llm.html.md) | Sends one prompt and returns the answer as text or a typed object. | None |
| [@task.agent](operators/agent.html.md) | Runs an agent that calls tools until it has an answer. | None |
| [@task.llm_branch](operators/llm_branch.html.md) | Lets the model pick which downstream tasks run. | None |
| [@task.llm_sql](operators/llm_sql.html.md) | Writes a SQL query from a question and checks it, without running it. | `sql`; for files, `apache-airflow-providers-common-sql[datafusion]` |
| [@task.llm_file_analysis](operators/llm_file_analysis.html.md) | Sends files from object storage, including images and PDFs, to the model with a<br/>prompt. | `parquet` or `avro` for those formats |
| [@task.llm_schema_compare](operators/llm_schema_compare.html.md) | Compares table schemas across databases and files and grades each mismatch. | `common.sql`; for files, `apache-airflow-providers-common-sql[datafusion]` |
| [@task.llm_batch](operators/llm_batch.html.md) | Sends many prompts through the OpenAI, Anthropic or Gemini batch API at about half the<br/>per-token price. | None |
| [Document and RAG pipelines](rag_pipelines.html.md) | Loads documents, embeds them and retrieves the passages closest to a question. | `llamaindex`, and install the vendor's package for vendors other than OpenAI;<br/>`pdf` or `docx` for those formats |

## Choose a model

| Feature | What it does | Extra |
|---|---|---|
| [Models and providers](model_providers.html.md) | Takes the vendor, model and key from a connection, so changing vendor is a<br/>connection edit. | The vendor's, such as `openai` or `anthropic`; the linked page lists each |
| [Self-hosted models](self_hosted_models.html.md) | Runs tasks against a model server you host, such as Ollama or vLLM. | `openai` |
| [Decision models](decision_models.html.md) | Uses a model that cannot write text, such as TypeSafe's hosted Jev or Ollama's<br/>decision models, to answer a typed question with one value from a set you<br/>define, plus a confidence. | Jev: `typesafe`; others: install `pydantic-ai-slim` 2.53+ |
| [LlamaIndex models](hooks/llamaindex.html.md) | Builds LlamaIndex language and embedding models from a connection. | `llamaindex`, and install the vendor's package for vendors other than OpenAI |

## Give an agent tools

[Toolsets](toolsets/index.html.md) compares what each toolset reaches and how you limit it;
[Securing agent tools](agent_security.html.md) covers what an agent holding them can reach, with a production
checklist.

| Feature | What it does | Extra |
|---|---|---|
| [HookToolset](toolsets/hook.html.md) | Turns the methods you list on any Airflow hook into tools. | None |
| [SQLToolset](toolsets/sql.html.md) | Queries a database, read-only by default, and only the tables in<br/>`allowed_tables` when you set it. | `sql` |
| [ObjectStorageToolset](toolsets/object_storage.html.md) | Lists and reads files under one object storage path. | None |
| [MCPToolset](toolsets/mcp.html.md) | Gives the agent the tools of an MCP server. | `mcp` |
| [DataFusionToolset](toolsets/datafusion.html.md) | Runs SQL over Parquet, CSV and Avro files and Iceberg tables, in the worker. | `sql`, plus `apache-airflow-providers-common-sql[datafusion]`, and its<br/>`apache.iceberg` extra for Iceberg |
| [AgentSkillsToolset](toolsets/skills.html.md) (deprecated) | Loads `SKILL.md` instruction bundles when the model asks for one. Use `AgentSkills`. | `skills`; on Airflow 2, install `pydantic-ai-skills>=1.2.0,<2` |
| [AgentSkills](toolsets/skills.html.md#agent-skills-capability) | The capability form of the same Agent Skills, built on `pydantic-ai-harness`'s `Skills`,<br/>with resource and script tools. | `skills`; on Airflow 2, install `pydantic-ai-harness[skills]>=0.66.0`, since the Git provider<br/>the extra pulls in needs Airflow 3 |
| [SandboxToolset](sandbox/index.html.md) | Gives the agent a shell and a filesystem in an isolated sandbox: a hosted<br/>service, a server you run, or a microVM on your machine for local development. | `modal`, `islo`, `opensandbox`, `openshell` or `boat`, by<br/>[backend](sandbox/backends/index.html.md); none for `sbx` |
| [ManagedAgentToolset](toolsets/managed_agent.html.md) | Sends a prompt to an agent on Bedrock AgentCore or Vertex AI Agent Engine. | The Amazon or Google provider's `common.ai` extra |
| [Progressive tool disclosure](toolsets/progressive_disclosure.html.md) | Hides a toolset's tools from the model until it searches for them, with<br/>`.defer_loading()` on any toolset. | None |

## Control output and spend

| Feature | What it does | Extra |
|---|---|---|
| [Structured output](structured_output.html.md) | Returns a Pydantic object instead of text, on `@task.llm`,<br/>`@task.llm_file_analysis` and `@task.agent`. | None |
| [Usage limits](operators/agent.html.md#agent-usage-budget) | Fails the task past a cap on requests, tokens, tool calls or estimated cost (for<br/>models pydantic-ai can price), on `@task.agent` and every `@task.llm*` task<br/>except `@task.llm_batch`. | None |

## Shape an agent run

These configure `@task.agent` and `AgentOperator`.

| Feature | What it does | Extra |
|---|---|---|
| [Message history](message_history.html.md) | Continues a conversation from an earlier run. | None |
| [Capabilities and guardrails](capabilities.html.md) | Turns on model reasoning (`Thinking`), web search (`WebSearch`) and other<br/>Pydantic AI capabilities, and input and output guards. | `shields` for guards |
| [Code mode](code_mode.html.md) | Lets the model call several tools from one Python snippet. | `code-mode` |
| [Agent memory](memory.html.md) | Pydantic AI's `Memory` capability keeps notes the agent writes in one Dag run<br/>and reads in the next. | None; install `pydantic-ai-harness` |
| [Prompt caching](operators/agent.html.md#agent-prompt-caching) | Marks the repeated start of each request for caching on Anthropic, and on the<br/>Bedrock and OpenRouter models that support it, so later requests pay less for it;<br/>OpenAI and Gemini cache on their own. On by default. | None |

## Put a Human in the loop

| Feature | What it does | Extra |
|---|---|---|
| [Approve outputs](approval_gates.html.md) | Pauses any `@task.llm*` task except `@task.llm_batch` until a person approves<br/>or rejects the output, optionally editing it. | None |
| [Confidence gate](approval_gates.html.md#approval-gates-uncertain) | Sends the answer to a person, or fails the task, when the model's confidence is<br/>under a bar you set. Only decision models report a confidence; with a text model<br/>every answer counts as uncertain. On `@task.llm` and `@task.llm_branch`. | As for decision models |
| [Review agent sessions](hitl_review.html.md) | Lets a reviewer send a `@task.agent` answer back with feedback, round after<br/>round. | None |
| [Approve tool calls](tool_approval.html.md) | Pauses `@task.agent` before a marked tool runs, until a person approves or<br/>rejects the call. | None |

## Recover from failures

| Feature | What it does | Extra |
|---|---|---|
| [Durable execution](durable_execution.html.md) | On by default in `AgentOperator` and `@task.agent` for a task that can retry on<br/>Airflow 3.3 and later, or with the `AirflowDurability` capability on your own<br/>agent: a retry replays the model and tool calls that finished instead of paying for<br/>them again. | None |
| [Retry policies](retry_policies.html.md) | Has a model read a failure and decide whether the task retries, and when. Works<br/>on any task. | None |
| [Provider fallback](provider_fallback.html.md) | Moves to the next connection in `fallback_conn_ids` when a vendor's API<br/>returns an error. | None |

## Bring your own agent

The Strands, ADK, Anthropic SDK, OpenAI Agents SDK, Claude Agent SDK, OpenAI Codex SDK and
other-framework routes get every toolset except
`MCPToolset` and `AgentSkillsToolset`.

| Feature | What it does | Extra |
|---|---|---|
| [Pydantic AI agent](frameworks/pydantic_ai.html.md) | Gives an agent you run in a `@task` a model from a connection and the toolsets. | None |
| [Strands Agents](frameworks/strands.html.md) | Gives a Strands agent the toolsets. Run through `invoke_durably`, it resumes on<br/>retry. | None; install `strands-agents` |
| [Google ADK](frameworks/adk.html.md) | Gives an ADK agent the toolsets. | None; install `google-adk` |
| [Anthropic SDK tool runner](frameworks/anthropic.html.md) | Gives a loop on the Anthropic SDK's `tool_runner` the toolsets. | `anthropic` |
| [OpenAI Agents SDK](frameworks/openai_agents.html.md) | Gives an OpenAI Agents SDK agent the toolsets. Run through `run_durably`, a retry<br/>replays its completed calls. | None; install `openai-agents` |
| [Claude Agent SDK](frameworks/claude_agent_sdk.html.md) | Gives the Claude Agent SDK's agent loop the toolsets through an in-process MCP<br/>server. | `claude-agent-sdk` |
| [OpenAI Codex SDK](frameworks/openai_codex.html.md) | Gives the OpenAI Codex SDK's agent loop the toolsets through an MCP server on<br/>`127.0.0.1`. | `openai-codex` |
| [LangChain](hooks/langchain.html.md) | Builds LangChain chat and embedding models from a connection, and<br/>[turns a toolset into LangChain tools](toolsets/langchain.html.md). | `langchain`, and install `langchain-<vendor>` |
| [Any other framework](frameworks/index.html.md#howto-frameworks-other) | Gives an agent in any framework the toolsets, through a framework-neutral tool<br/>interface. | None |

## See what ran

| Feature | What it does | Extra |
|---|---|---|
| [Tracing](observability.html.md) | Exports model and tool calls as OpenTelemetry spans. | None |
| [AI Model tab](observability.html.md#howto-observability-model-tab) | Shows the model on the task instance page of `@task.agent` and every `@task.llm*`<br/>task except `@task.llm_batch`, and their token counts and an estimated cost. | None |
