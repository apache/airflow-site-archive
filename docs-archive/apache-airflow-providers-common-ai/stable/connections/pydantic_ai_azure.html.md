<a id="howto-connection-pydanticai-azure"></a>

# Pydantic AI (Azure OpenAI) connection

The `pydanticai_azure` connection type configures access to
[Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-services/openai-service)
via the pydantic-ai framework. It backs `PydanticAIAzureHook`, the dedicated
subclass of `PydanticAIHook` that maps Airflow connection fields to
Azure-specific parameters: `api_key`, `azure_endpoint`, and, for endpoints
that do not use the OpenAI-compatible v1 API, `api_version`. The generic
[Pydantic AI connection](pydantic_ai.html.md) connection instead supplies `api_key` and an optional
`base_url`.

> **Note:**
> 
> This connection type was previously named `pydanticai-azure`. Connections
> stored as a URI or as JSON keep working; a type stored verbatim, such as a row
> created in the UI, must be re-created. See [A connection of type pydanticai-azure, pydanticai-bedrock or pydanticai-vertex no longer resolves](../troubleshooting.html.md#troubleshooting-conn-type-rename).

## Default Connection IDs

The `PydanticAIAzureHook` uses `pydanticai_azure_default` by default.

## Configuring the Connection

Model
: Azure model identifier (e.g. `azure:gpt-5`, or the bare `gpt-6.1-sol`). This
  field appears as a dedicated input in the connection form (via
  `conn-fields`) and stores its value in `extra["model"]`.
  <br/>
  A bare name is automatically resolved to `azure:<name>` -- Azure OpenAI is
  this connection type's own platform, so nothing else needs naming it
  explicitly. Writing the `azure:` prefix yourself has the same effect and is
  still accepted. A name prefixed with a *different*, recognized platform (e.g.
  `openai:gpt-6.1-sol`) is used verbatim instead -- a name is only treated as
  already prefixed when the segment before its first `:` is itself a real
  pydantic-ai provider, not merely present. That other platform's provider
  class is built from the fields this connection forwards (`API Key`,
  `Azure Endpoint` as `azure_endpoint`, `API Version`), so it works only
  if it accepts all of them. `OpenAIProvider` does not accept
  `azure_endpoint` or `api_version`, so `openai:` with an endpoint or API
  version set fails with a `ValueError` naming the fields passed; it never
  silently falls back to environment-variable credentials.

API Key (Password field)
: The Azure OpenAI API key.

Azure Endpoint (Host field)
: The Azure OpenAI resource endpoint, e.g.
  `https://<resource>.openai.azure.com/openai/v1`.

API Version (Extra field)
: Azure OpenAI API version (e.g. `2024-07-01-preview`). Set it when the
  endpoint path does not end in `/v1` and the host is not
  `*.models.ai.azure.com`. When required, it falls back to the
  `OPENAI_API_VERSION` environment variable if omitted. Endpoints matching
  either OpenAI-compatible v1 form reject this field.

Fallback Connections
: Other connection IDs to fail over to, in order, while this provider is
  unavailable. Stored in `extra["fallback_conn_ids"]`. Entries may name any
  `pydanticai` connection type, so one chain can span vendors. See
  [Provider fallback](../provider_fallback.html.md).

## Examples

```json
{
    "conn_type": "pydanticai_azure",
    "password": "<azure-api-key>",
    "host": "https://<resource>.openai.azure.com/openai/v1",
    "extra": "{\"model\": \"azure:gpt-5\"}"
}
```

## Relationship to the hook

`PydanticAIAzureHook` maps the connection's `password` to the provider's
`api_key` and `host` to `azure_endpoint`, and maps
`extra["api_version"]` to `api_version` when provided. The API version is
valid only when the endpoint path does not end in `/v1` and the host is not
`*.models.ai.azure.com`. The hook then constructs pydantic-ai's Azure provider
with those values. If none of them are set, it falls back to pydantic-ai's own
environment-variable resolution (`AZURE_OPENAI_API_KEY`,
`AZURE_OPENAI_ENDPOINT`, `OPENAI_API_VERSION`).
