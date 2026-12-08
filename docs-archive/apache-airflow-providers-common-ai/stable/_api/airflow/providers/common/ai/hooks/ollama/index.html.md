# airflow.providers.common.ai.hooks.ollama

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.hooks.ollama.build_ollama_native_root(base_url)

Return the server root of an Ollama URL, dropping a trailing `/v1` (the OpenAI-compatible path).

### *class* airflow.providers.common.ai.hooks.ollama.OllamaBackend(base_url, model_name, \*, transport=None)

Load control for a model served by Ollama, through its native `/api/generate` endpoint.

* **Parameters:**
  * **base_url** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Ollama URL; a trailing `/v1` is dropped to reach the native API. When `None`
    or empty, the `OLLAMA_BASE_URL` environment variable is used.
  * **model_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Model name without the `ollama:` prefix.
  * **transport** (*httpx2.BaseTransport* *|* *None*) -- Optional httpx2 transport, mainly to stub the server in tests.
* **Raises:**
  [**ValueError**](https://docs.python.org/3/builtins/exceptions.html#ValueError) -- If *base_url* is not given and `OLLAMA_BASE_URL` is not set.

Known limitation: the connection password is not sent, so no `Authorization` header is
added and servers behind authentication are not supported.

#### root

#### model_name

#### load(\*, timeout)

Load the model, waiting at most *timeout* seconds.

* **Raises:**
  * [**TimeoutError**](https://docs.python.org/3/builtins/exceptions.html#TimeoutError) -- If a request times out or the model does not finish loading within *timeout*.
  * **httpx2.ConnectError** -- If the server cannot be reached.
  * **httpx2.HTTPStatusError** -- If the server answers with an error status; the message names the
    model and carries the server's `error` text (the response body when it has none).
