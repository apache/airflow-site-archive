# Supported services

`common.ai` reaches external services on two axes: the model providers its connections
talk to, and the systems its toolsets talk to. For per-model detail beyond the vendor level
(exact model ids, pricing, capabilities), see [pydantic-ai's model list](https://ai.pydantic.dev/models/).

This page is the complete list of what this provider reaches; for a curated, install- and
credential-oriented walkthrough of each model vendor, see [Supported model providers](model_providers.html.md).

## Connections

| Connection type | External services |
|---|---|
| [Pydantic AI](connections/pydantic_ai.html.md#howto-connection-pydanticai) | Alibaba Cloud Model Studio, Anthropic, AWS Bedrock, AWS Bedrock Mantle, Azure OpenAI, Cerebras, Cloudflare Workers AI, Cohere, Crusoe, DeepSeek, Fireworks AI, GitHub Copilot, Google Gemini, Google Vertex AI, Groq, Heroku, Hugging Face, LiteLLM, Meta, Mistral AI, Moonshot AI, Nebius, Ollama, OpenAI, OpenAI Decisions, OpenRouter, Otari, OVHcloud, Pydantic AI Gateway, SambaNova, Snowflake Cortex, Stav, System One, Together AI, TypeSafe, Vercel AI Gateway, vLLM, xAI, Z.AI |
| [Pydantic AI (Azure OpenAI)](connections/pydantic_ai_azure.html.md#howto-connection-pydanticai-azure) | Azure OpenAI |
| [Pydantic AI (AWS Bedrock)](connections/pydantic_ai_bedrock.html.md#howto-connection-pydanticai-bedrock) | AWS Bedrock |
| [Pydantic AI (Google Vertex AI)](connections/pydantic_ai_vertex.html.md#howto-connection-pydanticai-vertex) | Google Vertex AI |
| [MCP Server](connections/mcp.html.md#howto-connection-mcp) | Any MCP server (user-supplied endpoint) |
| [LangChain](connections/langchain.html.md#howto-connection-langchain) | OpenAI, Anthropic, Groq, Mistral AI, DeepSeek, Ollama, vLLM |
| [LlamaIndex](connections/llamaindex.html.md#howto-connection-llamaindex) | OpenAI |

## Toolsets

| Toolset | External services |
|---|---|
| [HookToolset](toolsets/hook.html.md) | Any Airflow connection, through its provider hook |
| [SQLToolset](toolsets/sql.html.md) | Any common.sql database connection (with table allowlists and AST validation) |
| [DataFusionToolset](toolsets/datafusion.html.md) | Object storage (S3, GCS, Azure Blob Storage, local filesystem, Apache Iceberg) via<br/>Apache DataFusion |
| [ToolLoggingCapability](toolsets/logging.html.md) | Airflow task logs |
| [MCPToolset](toolsets/mcp.html.md) | Any MCP server (user-supplied endpoint) |
| [ObjectStorageToolset](toolsets/object_storage.html.md) | Object storage (S3, GCS, Azure Blob Storage, or any store<br/>[`ObjectStoragePath`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.ObjectStoragePath) can open), read-only |
| [SandboxToolset](sandbox/index.html.md) | Modal, Islo, OpenSandbox, OpenShell, Boat and Docker Sandboxes (sbx), through the<br/>shipped backends; other services can be added with a<br/>`SandboxBackend` subclass |
| [AgentSkills](toolsets/skills.html.md) | Agent skills from local paths and remote Git repositories, cloned with `GitSkills` |
| [AgentSkillsToolset](toolsets/skills.html.md) (deprecated; use `AgentSkills`) | Agent skills from local paths and remote Git repositories |
| [LangChain Bridge](toolsets/langchain.html.md) | LangChain tools |
| [Managed Agent Toolsets](toolsets/managed_agent.html.md) | Amazon Bedrock AgentCore and Vertex AI Agent Engine, through the Amazon and Google<br/>providers' hooks |

## Notes

* The `langchain` connection type's row above is limited to OpenAI-compatible credential
  surfaces (`api_key` + optional `base_url`); see [Supported providers](connections/langchain.html.md#langchain-supported-providers) for the providers that reject those kwargs and are not
  usable through it.
* Azure OpenAI, Google Vertex AI, and AWS Bedrock are also reachable through the generic
  `pydanticai` connection type, but each has its own dedicated connection type
  ([Pydantic AI (Azure OpenAI) connection](connections/pydantic_ai_azure.html.md), [Pydantic AI (Google Vertex AI) connection](connections/pydantic_ai_vertex.html.md),
  [Pydantic AI (AWS Bedrock) connection](connections/pydantic_ai_bedrock.html.md)) for their non-standard auth.
* Most model providers need an extra installed alongside `apache-airflow-providers-common-ai`
  - see the "Choosing extras" section of [Installation](installation.html.md).
* "Pydantic AI Gateway" in the `pydanticai` row is a routing layer, not an upstream vendor
  in its own right: set the connection's Model field to `gateway/<vendor>:<model>` (for
  example `gateway/anthropic:claude-sonnet-5`) to send the request through it instead of
  directly to the vendor. It currently routes to Anthropic, AWS Bedrock, Google Gemini,
  Google Vertex AI, Groq, and OpenAI - all already listed above in their own right.
