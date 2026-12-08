# airflow.providers.common.ai.utils.tool_definition

Version-tolerant helpers for building pydantic-ai `ToolDefinition` objects.

## Functions

## Module Contents

### airflow.providers.common.ai.utils.tool_definition.return_schema_kwargs(schema)

Return `{"return_schema": schema}` when pydantic-ai supports the field, else `{}`.

`return_schema` lets CodeMode (the Monty sandbox) render a typed function
signature for a tool (`-> str`) instead of `-> Any`, which helps the
model write correct code. It has no effect outside code mode.

* **Parameters:**
  **schema** ([*dict*](https://docs.python.org/3/builtins/stdtypes.html#dict) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *,* *Any* *]*) -- A JSON Schema fragment describing the tool's return value.

### airflow.providers.common.ai.utils.tool_definition.serialize_for_llm(value)

Convert a Python return value to a string suitable for an LLM, with registered secrets masked.

`bytes` that are valid UTF-8 are returned as their text, like a `str`. Any other
`bytes` are returned as `{"base64": "..."}`, whose value the model can pass unchanged
to a `bytes` parameter, rather than as text with the bytes that do not decode replaced. `bytes`
nested inside a container are still rendered as UTF-8 text.

* **Parameters:**
  **value** (*Any*) -- The tool's return value.

### airflow.providers.common.ai.utils.tool_definition.code_arg_kwargs(arg_name, language)

Mark a tool as a code-execution surface whose `arg_name` argument holds code.

Two consumers read this metadata. Instrumentation renders the argument as
code in traces, tagged with `language`. More importantly, CodeMode uses it
to decide which tools stay native: a tool that itself executes code must not
be folded into `run_code`, because the model would then have to write a
script whose argument is a second script quoted as a string. Without the
marker, a sandbox tool is folded in and the generated orchestration runs
in-process on the worker -- the opposite of what a sandbox tool is for.

Returns `{}` when the installed pydantic-ai predates
`ToolDefinition.metadata`, matching [`return_schema_kwargs()`](#airflow.providers.common.ai.utils.tool_definition.return_schema_kwargs).

* **Parameters:**
  * **arg_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- The tool argument that carries the code or command.
  * **language** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- Language tag for the argument, e.g. `"shell"`.

### airflow.providers.common.ai.utils.tool_definition.build_args_validator(parameters_json_schema)

Build an argument validator from a tool's JSON parameters schema.
