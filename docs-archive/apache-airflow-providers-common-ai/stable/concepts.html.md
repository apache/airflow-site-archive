<a id="howto-concepts"></a>

# Core concepts

The provider connects Airflow to a model through a connection, runs the call or the agent
loop inside a task, gives agents tools through toolsets, and returns results through XCom.

## Connections choose the model

`common.ai` is built on [pydantic-ai](https://ai.pydantic.dev/), so the model vendor
(OpenAI, Anthropic, Google, Bedrock, ...) is picked by the connection `llm_conn_id` points
at, so switching providers later is a connection change, not a Dag rewrite. Most connections
use the generic `pydanticai` type, but Azure OpenAI, Bedrock, and Vertex AI also have their
own connection types (`pydanticai_azure`, `pydanticai_bedrock`, `pydanticai_vertex`) for
provider-specific authentication.

The model name lives on the connection in `provider:model` form, and `model_id` on an
operator overrides it. [Pydantic AI connection](connections/pydantic_ai.html.md) has the full resolution order, and
[Provider fallback](provider_fallback.html.md) explains how one connection can name others to fail over to.

## Operators and decorators do the work

Every operator ships with a matching `@task` decorator, so a Dag can use whichever style
it already uses. `LLMOperator` sends one prompt and returns one answer. `AgentOperator`
runs a multi-turn loop in which the model calls tools until it is done. The other
operators are specializations of the first: branching on the answer, analyzing a file,
generating SQL, comparing schemas, or submitting many prompts as one batch.
[Operators and decorators](operators/index.html.md) has the selection table.

The AI step is orchestrated by Airflow: the model calls, the agent loop, and any tools
run in the Airflow worker by default, where they get retries, logging, and observability like
any other task. The exception is [SandboxToolset](sandbox/index.html.md#sandbox-placement), which exists so
that code the *model* writes runs somewhere else.

## Toolsets give agents reach

A toolset is what an agent is allowed to call. The provider ships toolsets that wrap
Airflow hooks, SQL databases, files through DataFusion, MCP servers, Agent Skills, a
sandboxed shell, and vendor-managed agents. An agent's reach is exactly the toolsets you
register on it. [Toolsets](toolsets/index.html.md) compares them and [Securing agent tools](agent_security.html.md) explains
the defense layers.

Existing LangChain tools are not locked out either: pydantic-ai ships
`pydantic_ai.ext.langchain.LangChainToolset` upstream, which wraps LangChain tools for a
common.ai agent, and the provider's own
[`airflow_toolset_to_langchain_tools()`](_api/airflow/providers/common/ai/toolsets/langchain_bridge/index.html.md#airflow.providers.common.ai.toolsets.langchain_bridge.airflow_toolset_to_langchain_tools)
converts the other way, from Airflow-managed toolsets into LangChain tools (see
[LangChain tools in both directions](toolsets/langchain.html.md)).

## Hooks are the plumbing underneath

The provider's hooks bridge an Airflow connection to a specific framework's model objects.
Each hook is a thin adapter: it reads credentials and config from the connection, then
returns native framework objects (a `pydantic_ai` `Agent` / `Model`, a LangChain
`BaseChatModel` or `Embeddings`, an MCP client, ...). Operators and `@task` decorators
use these hooks internally, and you reach for one directly only when you want the
framework object in a plain `@task`.

| Hook | When to use |
|---|---|
| [`PydanticAIHook`](_api/airflow/providers/common/ai/hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook) | Default for `common.ai` operators (`LLMOperator`, `AgentOperator`,<br/>`LLMBranchOperator`, ...). Returns a pydantic-ai `Agent` / `Model`.<br/>See [Using the hook directly: PydanticAIHook](hooks/pydantic_ai.html.md). |
| [`LangChainHook`](_api/airflow/providers/common/ai/hooks/langchain/index.html.md#airflow.providers.common.ai.hooks.langchain.LangChainHook) | Direct LangChain access for tasks that compose `Runnable`\\s, use the<br/>LangChain agent surface, or need LangChain-native chat / embedding model<br/>objects. Independent of the pydantic-ai-backed operators.<br/>See [LangChain models: LangChainHook](hooks/langchain.html.md). |
| [`LlamaIndexHook`](_api/airflow/providers/common/ai/hooks/llamaindex/index.html.md#airflow.providers.common.ai.hooks.llamaindex.LlamaIndexHook) | Backs the LlamaIndex `LlamaIndexEmbeddingOperator` and<br/>`LlamaIndexRetrievalOperator`.<br/>Returns LlamaIndex-native `BaseEmbedding` / `LLM` objects (OpenAI<br/>by default). For non-OpenAI vendors, pass a pre-built<br/>`BaseEmbedding` / `LLM` instance straight to the operator and<br/>bypass the hook. See [Using LlamaIndex directly: LlamaIndexHook](hooks/llamaindex.html.md). |
| [`MCPHook`](_api/airflow/providers/common/ai/hooks/mcp/index.html.md#airflow.providers.common.ai.hooks.mcp.MCPHook) | Backs `MCPToolset` (see [MCP servers: MCPToolset](toolsets/mcp.html.md)) for agent tasks that call<br/>tools on a remote MCP server. Configure the connection via<br/>[MCP server connection](connections/mcp.html.md). See [MCPHook](hooks/mcp.html.md). |

## Results flow through XCom

Every operator pushes its result to XCom like any other task. A plain string arrives as a
string. A Pydantic `output_type` arrives as the model instance, typed, so a downstream
task can use attribute access (a model inside a list of types arrives as a `dict`). [Structured output and XCom](structured_output.html.md) explains how the class is
registered for deserialization and where that stops working.

## Related providers

Use a vendor's own provider instead when the Dag needs that vendor's **native API surface**, a
service the vendor runs for you, which no vendor-neutral operator wraps:

* [apache-airflow-providers-openai](https://airflow.apache.org/docs/apache-airflow-providers-openai/stable/index.html): the Embeddings and Responses APIs, and Batch
  jobs built from a pre-uploaded JSONL file of raw request bodies.
* [apache-airflow-providers-anthropic](https://airflow.apache.org/docs/apache-airflow-providers-anthropic/stable/index.html): Message Batches built from raw Messages
  API request bodies (multi-turn, images, tools), and Managed Agents sessions where the agent
  loop runs on Anthropic's infrastructure rather than in the Airflow worker.
* [apache-airflow-providers-cohere](https://airflow.apache.org/docs/apache-airflow-providers-cohere/stable/index.html): Cohere's own Embed API.
* [apache-airflow-providers-google](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/index.html): Vertex AI's Batch Prediction jobs
  (`CreateBatchPredictionJobOperator`), a managed batch service like OpenAI's Batch API.
* [apache-airflow-providers-amazon](https://airflow.apache.org/docs/apache-airflow-providers-amazon/stable/index.html): Bedrock's Batch Inference
  (`BedrockBatchInferenceOperator`), and Bedrock AgentCore's managed agent runtime
  (`BedrockCreateAgentRuntimeOperator` / `BedrockInvokeAgentRuntimeOperator`), where the
  agent loop runs on AWS's infrastructure rather than in the Airflow worker.

The [landing page](index.html.md) has the decision table and the rule of thumb that separates
the two.
