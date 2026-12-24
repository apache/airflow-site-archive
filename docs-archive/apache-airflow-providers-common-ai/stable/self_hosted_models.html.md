<a id="howto-self-hosted-models"></a>

# Self-hosted models

This guide serves an open model on your own infrastructure, points
[`PydanticAIHook`](_api/airflow/providers/common/ai/hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook) at it
instead of a cloud provider, runs a `@task.llm` task and an
`AgentOperator` with tool calling against it, and then routes the same
setup through a bearer-token AI gateway instead of talking to the server
directly. Running a model locally keeps prompt and response data inside your
own infrastructure, avoids per-call cost, and works offline.

## Before you start

This guide assumes a working [Installation of Airflow®](https://airflow.apache.org/docs/apache-airflow/stable/installation/index.html)
(Airflow 2.11+; on Airflow 2 see [Installation](installation.html.md#howto-installation) for
what differs) already exists. Its job stops at wiring Airflow to a server
that's already running -- it doesn't cover installing or operating the
model-serving stack itself.

### Prerequisites

You need an OpenAI-compatible model server reachable from where Airflow
runs, and hardware able to run the model you pick. The provider is built on
pydantic-ai, which reaches these servers by speaking the OpenAI-compatible
wire protocol -- that's why the server needs to expose an OpenAI-compatible
API. Any server that does works the same way; see
pydantic-ai's [OpenAI-compatible models docs](https://pydantic.dev/docs/ai/models/overview/#openai-compatible-providers)
for the full list of what qualifies. Ollama, vLLM, and LM Studio are three
common choices, used as the examples throughout this guide:

- [Ollama](https://ollama.com/) -- see its
  [hardware support docs](https://docs.ollama.com/gpu) for GPU/CPU
  requirements.
- [vLLM](https://docs.vllm.ai/) -- a higher-throughput alternative,
  commonly GPU-hosted; see its
  [GPU installation requirements](https://docs.vllm.ai/en/latest/getting_started/installation/gpu/).
- [LM Studio](https://lmstudio.ai/) -- a desktop app with a built-in
  OpenAI-compatible server; see its
  [system requirements](https://lmstudio.ai/docs/app/system-requirements).

This page uses these three as running examples rather than trying to cover
every option; for how to point Airflow at any of the others, see
[Other OpenAI-compatible servers](#self-hosted-models-other-servers) below.

## 1. Start an OpenAI-compatible server

Ollama is the reference server this guide proves end to end. The vLLM and LM
Studio tabs show equivalent wiring for readers already running one of those
instead, but this guide hasn't exercised them itself.

### Ollama

[Install it](https://ollama.com/download) and pull a model:

```bash
ollama pull gemma4
```

Installing Ollama sets up a background service (the macOS/Windows app,
or a systemd service on Linux), so the server is already running --
`ollama pull` only downloads the model. Ollama then serves an
OpenAI-compatible API at `http://localhost:11434`. On a headless host
with no service, start it yourself with `ollama serve`.

### vLLM

Unlike Ollama and LM Studio, vLLM serves a model by its full
HuggingFace identifier (`organization/model-name`) rather than a
short tag. Serve one, aliasing the served name to `gemma4` to match
the connection below:

```bash
vllm serve Qwen/Qwen2.5-1.5B-Instruct --served-model-name gemma4
```

See [vLLM's installation docs](https://docs.vllm.ai/en/latest/getting_started/installation/)
for install and GPU requirements. vLLM then serves an
OpenAI-compatible API at `http://localhost:8000`.

### LM Studio

Download a model, load it, then start the server:

```bash
lms get gemma4
lms load gemma4
lms server start
```

See [LM Studio's CLI docs](https://lmstudio.ai/docs/cli) for the
full `lms` reference (you can also download and load a model from
the LM Studio UI instead). LM Studio then serves an OpenAI-compatible
API at `http://localhost:1234`.

## 2. Create the connection

Every LLM call goes through a Pydantic AI connection (`conn_type`
`pydanticai`, default connection id `pydanticai_default`).

### Ollama

For a local, keyless server:

```bash
export AIRFLOW_CONN_PYDANTICAI_DEFAULT='{"conn_type": "pydanticai", "host": "http://localhost:11434/v1", "extra": {"model": "ollama:gemma4"}}'
```

### vLLM

```bash
export AIRFLOW_CONN_PYDANTICAI_DEFAULT='{"conn_type": "pydanticai", "host": "http://localhost:8000/v1", "extra": {"model": "openai:gemma4"}}'
```

### LM Studio

```bash
export AIRFLOW_CONN_PYDANTICAI_DEFAULT='{"conn_type": "pydanticai", "host": "http://localhost:1234/v1", "extra": {"model": "openai:gemma4"}}'
```

`http://localhost:1234` is the default server port shown in [LM
Studio's OpenAI-compatibility docs](https://lmstudio.ai/docs/app/api/endpoints/openai).

- `host` -- the server's base URL.
- `password` -- left empty for a keyless local server. That triggers two
  separate things: the Airflow hook forwards no key at all when `password`
  is empty (only `base_url` goes to the provider constructor); pydantic-ai's
  provider class then fills in its own placeholder API key and does send
  that placeholder in the actual HTTP request. A server with no auth check
  doesn't care, so the request still succeeds either way.
- `extra["model"]` -- `ollama:<model>` picks up Ollama-specific tuning;
  vLLM and LM Studio have no dedicated pydantic-ai provider class, so they
  use `openai:<model>` instead. See
  [Model identifier format](#self-hosted-models-model-id) below for
  details.

The examples above all use `gemma4` to illustrate the format -- the actual
value must match a model your server is really serving:

- Ollama -- `ollama list` shows the tags you've pulled.
- vLLM -- defaults to its `--model` startup argument; the
  `--served-model-name` flag can set an alias explicitly (e.g. to
  `gemma4`) if you want the served name to differ from `--model`.
- LM Studio -- the model `key` that `GET /api/v1/models` lists.
  `LMStudioBackend` accepts only that key.
- Any of the three (and any other OpenAI-compatible server) --
  `curl <host>/v1/models` lists what the server actually reports as
  available.

See [Pydantic AI connection](connections/pydantic_ai.html.md#howto-connection-pydanticai) for the full connection field
reference.

## 3. Run your first Dag with `@task.llm`

The `@task.llm` decorator turns a function that returns a prompt string
into a task that sends that prompt to the connection above and returns the
response:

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

Run it like any other Dag (`airflow dags test quickstart_llm`); the
`summarize` task completes using the local model, not a cloud provider.

## 4. Run an agent with tool calling

Tool calling needs a model that supports pydantic-ai's `tools` capability
-- not every small local model does.

### Ollama

The connection from the previous steps already points at a model
that supports it, so this step runs against the same connection
with no changes.

### vLLM

vLLM needs extra server startup flags to enable tool calling for a
given model (`--enable-auto-tool-choice` plus a matching
`--tool-call-parser`) -- see its
[Tool Calling docs](https://docs.vllm.ai/en/latest/features/tool_calling/)
for how to pick the right ones for your model.

### LM Studio

LM Studio's built-in server supports tool calling out of the box
through `/v1/chat/completions` -- see its
[Tool Use docs](https://lmstudio.ai/docs/developer/openai-compat/tools).
Its docs note that smaller models, or ones not trained for tool use,
may return improperly formatted tool calls.

`AgentOperator` can call an HTTP endpoint through a small toolset of your own.
This example uses an HTTP connection named `my_api` -- point it at the same
server that runs your model, using the same base URL as the `pydanticai`
connection but without the trailing `/v1`, because the tool adds
`/v1/models` itself:

### Ollama

```bash
export AIRFLOW_CONN_MY_API='{"conn_type": "http", "host": "http://localhost:11434"}'
```

### vLLM

```bash
export AIRFLOW_CONN_MY_API='{"conn_type": "http", "host": "http://localhost:8000"}'
```

### LM Studio

```bash
export AIRFLOW_CONN_MY_API='{"conn_type": "http", "host": "http://localhost:1234"}'
```

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_agent.py`](https://github.com/apache/airflow/blob/ac8ec9a44fe4c2d3653edf588c1702f8309d55dc/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_agent.py):

```python
class ListModelsToolset(AirflowToolset):
    """List the models the server hosts: a fixed ``GET /v1/models`` on an HTTP connection."""

    agent_template_fields: Sequence[str] = ("http_conn_id",)

    def __init__(self, http_conn_id: str = "my_api") -> None:
        self.http_conn_id = http_conn_id

    @property
    def id(self) -> str:
        return f"list-models-{self.http_conn_id}"

    async def get_tools(self, ctx: RunContext[Any]) -> dict[str, ToolsetTool[Any]]:
        return {
            "list_models": ToolsetTool(
                toolset=self,
                tool_def=ToolDefinition(
                    name="list_models",
                    description="List the models the server hosts.",
                    parameters_json_schema={"type": "object", "properties": {}},
                ),
                max_retries=ctx.max_retries,
                args_validator=SchemaValidator(core_schema.typed_dict_schema({})),
            )
        }

    async def execute_tool(
        self,
        name: str,
        tool_args: dict[str, Any],
        *,
        ctx: RunContext[Any],
        tool: ToolsetTool[Any],
    ) -> Any:
        # The method and the endpoint are fixed here; the model chooses neither.
        hook = HttpHook(method="GET", http_conn_id=self.http_conn_id)
        # run_blocking runs one hook call at a time, so a stalled request would hold up every
        # other blocking call in the worker; bound it with a timeout.
        response = await self.run_blocking(hook.run, "v1/models", extra_options={"timeout": 30})
        return response.json()


@dag(tags=["example"])
def example_agent_self_hosted():
    AgentOperator(
        task_id="list_models",
        prompt="Which models are available?",
        llm_conn_id="pydanticai_default",
        system_prompt="You are an API assistant. Use the tools to answer questions.",
        toolsets=[ListModelsToolset(http_conn_id="my_api")],
    )


```

The `list_models` tool takes no arguments. It fixes the method (`GET`) and
the endpoint (`/v1/models`, the OpenAI-compatible model list every one of
these servers exposes) itself, and returns the parsed JSON body, so the model
reads the real response. See [Writing your own toolset](toolsets/custom.html.md#howto-toolset-custom) for how to write a
toolset.

Because the tool fixes the endpoint, the `system_prompt` does not need to
tell the model where to look.

If the server answers outside the 2xx/3xx range, the call raises and the task fails;
the model does not get to retry (see [Writing your own toolset](toolsets/custom.html.md#howto-toolset-custom)).

<a id="self-hosted-models-ensure-model-ready"></a>

## Waiting for an Ollama model to load

Ollama loads a model into memory on the first request. pydantic-ai's default
HTTP read timeout is 600 seconds, longer than the 300 seconds used below, so with
default settings the agent's first request waits for the load itself. Loading
ahead of time matters when `model_settings` sets a shorter `timeout`: the first
request then times out before the model has loaded. In that case, call
[`ensure_model_ready()`](_api/airflow/providers/common/ai/hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook.ensure_model_ready)
before the task builds its agent. It sends Ollama a load request for this
connection's model and waits until Ollama answers, which it does once the model
is available (right away if it is already loaded):

```python
from airflow.providers.common.ai.hooks.pydantic_ai import PydanticAIHook

hook = PydanticAIHook(llm_conn_id="pydanticai_default")
hook.ensure_model_ready(timeout=300)
agent = hook.create_agent(instructions="Answer briefly.")
```

Nothing calls it for you; it is opt-in. It has these limits:

- Only Ollama is built in. For any other model prefix pass `backend_factory=`
  (see below); without it, `NotImplementedError` is raised.
- Only the hook's own connection is checked. Models behind `fallback_conn_ids`
  are not loaded.
- The call blocks and holds the worker slot for the whole wait.
- The built-in Ollama backend does not send the connection's password, so an Ollama
  server behind authentication is not supported.

`@task.llm` and `AgentOperator` build their own hook from `llm_conn_id` and
their `model_id`, so call `ensure_model_ready` from an upstream task with
the same connection and, if the downstream task sets `model_id`, the same
`model_id`. Otherwise the upstream task loads the connection's own model:

```python
from airflow.providers.common.ai.hooks.pydantic_ai import PydanticAIHook
from airflow.sdk import task


@task
def load_model():
    hook = PydanticAIHook(llm_conn_id="pydanticai_default", model_id="ollama:llama3")
    hook.ensure_model_ready(timeout=300)
```

The load request does not send `keep_alive`, so Ollama unloads the model after
its own keep-alive time (5 minutes by default) like any other model. If the
downstream LLM task can wait in the queue longer than that, raise the server's
default with the `OLLAMA_KEEP_ALIVE` environment variable.

The upstream task and the LLM task must reach the same Ollama server for the
load to help. With one Ollama on each worker (a `localhost` connection) or several
replicas behind a load balancer, the load request can reach a different server
than the LLM call, and then it has no effect on that call.

`timeout` is passed as is to the load request. Running out while the model
loads ends in a `TimeoutError` naming the model. A refused connection raises
`httpx2.ConnectError` and a connect timeout, such as a host that drops
packets, raises `TimeoutError`; both name the server, not the model. Nothing
is retried, so a wrong host, a server error or a request timing out is raised
right away.

<a id="self-hosted-models-readiness-backend"></a>

### Using your own readiness backend

`ensure_model_ready` accepts `backend_factory=`, a callable that is called
with the keyword arguments `model_name` (the model name without its provider
prefix) and `base_url` (the connection's host, or `None`) and returns any
object with a keyword-only `load(*, timeout)` method, described by
[`ModelReadinessBackend`](_api/airflow/providers/common/ai/hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.ModelReadinessBackend).
`load` should return once the model is available. With `backend_factory=`,
the model prefix and the connection host are not checked, and errors are raised
as is. The `base_url` the factory receives is only the connection's host, never
`OLLAMA_BASE_URL`; the factory decides what to do when it is `None`.

```python
class MyServerBackend:
    def __init__(self, model_name: str, base_url: str | None) -> None: ...

    def load(self, *, timeout: float) -> None: ...


hook.ensure_model_ready(backend_factory=MyServerBackend)
```

The prefix is not used to detect the server, because `openai:<model>` can
point at Ollama's `/v1` endpoint as well as at any other OpenAI-compatible
server. When it points at Ollama, pass `OllamaBackend` as the factory
(`base_url` may keep its `/v1` suffix). When the connection has no host,
`OllamaBackend` uses the `OLLAMA_BASE_URL` environment variable, and raises
`ValueError` if that is not set either:

```python
from airflow.providers.common.ai.hooks.ollama import OllamaBackend

hook = PydanticAIHook(llm_conn_id="pydanticai_default", model_id="openai:llama3")
hook.ensure_model_ready(backend_factory=OllamaBackend)
```

For LM Studio, pass `LMStudioBackend`. It needs LM Studio 0.4.0 or later, the
release that introduced the native
[v1 REST API](https://lmstudio.ai/docs/developer/rest) (see also the
[API changelog](https://lmstudio.ai/docs/developer/api-changelog)). It lists
the models with
[GET /api/v1/models](https://lmstudio.ai/docs/developer/rest/list) and sends
[POST /api/v1/models/load](https://lmstudio.ai/docs/developer/rest/load)
only when the model has no loaded instance.

```python
from airflow.providers.common.ai.hooks.lmstudio import LMStudioBackend

hook = PydanticAIHook(llm_conn_id="pydanticai_default", model_id="openai:qwen3")
hook.ensure_model_ready(backend_factory=LMStudioBackend)
```

Things to know:

- **List first, then load.** LM Studio answers a load request for a model that
  is already loaded by loading a second instance of it, so the backend lists the
  models first and sends the load request only when the model has no loaded
  instance. The load request returns once the model is loaded. A failed load is
  reported with the server's error message when the response has one, or the
  start of the response body otherwise.
- **Model name and list shape.** The model name is compared with the `key` of
  the listed models, so use the model key that LM Studio lists. If no listed
  model has that key, `ValueError` names the listed keys and nothing is
  loaded. A `loaded_instances` that is missing, empty or not a list counts as
  not loaded, and an entry without a `key` never matches and is not listed. If
  the list is not a JSON object with a `models` list of objects, for example
  when a proxy answers with a login page, `ValueError` is raised instead of
  loading anyway.
- **Timeout.** The list request gets `timeout` seconds and the load request
  gets the time the list request left. Each is an httpx2 timeout, which applies
  to the connect, write and read phases separately, so both requests together
  can take longer than `timeout`. A timeout message names the time that
  request was given.
- **Concurrent tasks.** The list and the load are two requests, not one atomic
  step, so two tasks that start together can both see the model as not loaded
  and both send a load request. Each of those loads is another instance, and as
  the next item says, it stays in memory until you unload it.
- **The model stays loaded.** The load request sends no TTL, and a model loaded
  this way has none: LM Studio neither unloads it when it is idle nor evicts it
  to make room for another model, both of which only apply to models with a TTL
  or loaded just in time (see
  [TTL and auto-evict](https://lmstudio.ai/docs/developer/core/ttl-and-auto-evict)).
  It stays in memory until you unload it, for example with
  [POST /api/v1/models/unload](https://lmstudio.ai/docs/developer/rest/unload).
  This holds only for a load the backend sends. If the list already shows an
  instance of the model, for example one an earlier LLM call loaded just in
  time, the backend sends no load request and that instance keeps whatever TTL
  it was loaded with.
- **Connection.** `base_url` may end in `/v1` or `/api/v1` and must be set
  (`ValueError` otherwise). The backend does not send an API token, so LM
  Studio with
  [authentication](https://lmstudio.ai/docs/developer/core/authentication)
  turned on is not supported.

## Routing through an AI gateway

The same wiring routes through a bearer-token AI gateway instead of talking
to the server directly -- swap three fields on the `pydanticai` connection:

- `host` -- the gateway's base URL, with no `/v1` suffix; pydantic-ai's
  `openai` provider appends the API path itself.
- `password` -- the bearer token the gateway expects.
- `extra["model"]` -- `openai:<route>`, where `<route>` is the route
  name the gateway exposes for the model you want.

Only `api_key` and `base_url` reach the provider class -- there is no
extension point for custom headers. A gateway that authenticates with a
bearer token works through this connection shape; one that requires
additional custom headers does not.

If you use the `list_models` tool from the example above, point the `my_api`
connection at the gateway too, otherwise the tool keeps listing the models of the
server it was set up against instead of the gateway's routes. Use the same
host as the `pydanticai` connection (no `/v1`) and send the token as an
`Authorization` header in `extra`. The HTTP connection's `password` is only
used together with `login` for basic auth, so it does not carry a bearer token:

```bash
export AIRFLOW_CONN_MY_API='{"conn_type": "http", "host": "https://gateway.example.com", "extra": {"Authorization": "Bearer <your-token>"}}'
```

You can validate this pattern locally with any OpenAI-compatible proxy that
speaks bearer-token auth -- for example, LiteLLM's proxy mode running in
front of a model server. That's a different role than the `litellm:` model
prefix covered in the reference section below: here LiteLLM stands in for
the gateway itself, reached through the generic `openai:<route>` prefix,
not addressed via its own model-prefix.

## Reference

The rest of this page is reference material for the connection shapes
above.

<a id="self-hosted-models-model-id"></a>

### Model identifier format

The `extra` JSON's `model` value keeps the `provider:model` format (or
set the prefix once as Default Model Provider, see
[OpenAI-compatible gateway](connections/pydantic_ai.html.md#conn-example-openai-compatible-gateway)), but which `provider` prefix to
use depends on the endpoint:

- **vLLM** has no dedicated provider class in pydantic-ai, so use one of the
  OpenAI prefixes: `openai:<model>` for the Responses API or
  `openai-chat:<model>` for Chat Completions. pydantic-ai's `openai`
  provider class talks to whatever `host` points at, so either works against
  vLLM's OpenAI-compatible API even though the weights being served aren't
  OpenAI's.
- **Ollama** has two valid options: the dedicated `ollama:<model>` prefix
  (recommended) applies Ollama-specific model-profile tuning based on the
  model name (`llama`, `gemma`, `qwen`, `deepseek`, `mistral`,
  `command`, and `gpt-oss` prefixes get tuned defaults); the generic
  `openai:<model>` prefix also works, since Ollama exposes an
  OpenAI-compatible API too, but skips that tuning.

Both prefixes need the same `openai` extra
(`pip install "apache-airflow-providers-common-ai[openai]"`) -- pydantic-ai's
Ollama provider is built on the same underlying `openai` Python package as
its OpenAI provider, and there's no separate `ollama` extra.

> **Note:**
> 
> `LiteLLMProvider` is an exception: its constructor takes `api_base`
> instead of `base_url`, so passing `host` raises a `TypeError` that
> the hook re-raises as a `ValueError`: the connection is rejected rather
> than falling back to environment-variable auth. Point a LiteLLM proxy's
> OpenAI-compatible endpoint via `openai:<model>` instead -- this is the
> same proxy role used in the gateway section above, just addressed through
> the working prefix rather than the rejected `litellm:` one.

<a id="self-hosted-models-other-servers"></a>

### Other OpenAI-compatible servers

The same `openai:<model>` plus `host` setup works against any other
server that exposes an OpenAI-compatible API -- for example
[LM Studio](https://lmstudio.ai/),
[llama.cpp](https://github.com/ggml-org/llama.cpp)'s `llama-server`, or
[LocalAI](https://localai.io/). Point `host` at that server's
OpenAI-compatible endpoint the same way as the vLLM example above.

### Cross-hook naming differences

[`LangChainHook`](_api/airflow/providers/common/ai/hooks/langchain/index.html.md#airflow.providers.common.ai.hooks.langchain.LangChainHook) also
supports self-hosted endpoints through the same `host` connection field,
forwarding it to the same constructor keyword as `PydanticAIHook`.
[`LlamaIndexHook`](_api/airflow/providers/common/ai/hooks/llamaindex/index.html.md#airflow.providers.common.ai.hooks.llamaindex.LlamaIndexHook) accepts
`host` too, but forwards it to a different keyword -- and, unlike the other
two, does not actually support self-hosted models (see the note after the
table):

| Hook | Connection field | Constructor keyword |
|---|---|---|
| `PydanticAIHook` | `host` | `base_url` |
| `LangChainHook` | `host` | `base_url` |
| `LlamaIndexHook` | `host` | `api_base` |

`LlamaIndexHook` does **not** support Ollama or vLLM: `get_llm()` and
`get_embedding_model()` return LlamaIndex's `OpenAI` / `OpenAIEmbedding`
classes, which validate `model=` client-side against LlamaIndex's
OpenAI-only model-name allowlists, so a self-hosted model name is rejected
before any request reaches `host`. Only an OpenAI-compatible proxy that
accepts OpenAI's exact model names works. See [Using LlamaIndex directly: LlamaIndexHook](hooks/llamaindex.html.md) for
details.

## Where to go next

- [Pydantic AI connection](connections/pydantic_ai.html.md#howto-connection-pydanticai) -- the full connection field reference.
- [Decision models](decision_models.html.md) -- a self-hosted decision model, such as Strands Decider or one
  Ollama runs, takes `system-one:<model>` with the server URL in `host` rather than
  the `openai:` or `ollama:` prefixes on this page.
- [Retry policies](retry_policies.html.md) -- the "Local LLM support" section covers pointing
  `LLMRetryPolicy` at a self-hosted endpoint.
- [Example Dags](examples.html.md) -- more runnable Dags against the `pydanticai`
  connection type; point one at any of the connections on this page.
- pydantic-ai isn't limited to Ollama and vLLM -- any OpenAI-compatible
  endpoint works the same way. See the
  [pydantic-ai install docs](https://ai.pydantic.dev/install/#slim-install)
  for the full list of providers it supports.
- [pydantic-ai's OpenAI-compatible models docs](https://pydantic.dev/docs/ai/models/overview/#openai-compatible-providers)
  -- background on the `openai` provider class this guide's
  `openai:<model>` examples use.
