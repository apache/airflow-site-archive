# airflow.providers.common.ai.utils.output_type

Helpers for handling pydantic-ai `output_type` shapes.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.utils.output_type.iter_pydantic_models *= None*

### airflow.providers.common.ai.utils.output_type.log

### airflow.providers.common.ai.utils.output_type.dump_output_for_xcom(output, output_type, \*, serialize_output)

Return the output as it is pushed to XCom.

With `serialize_output` a model output is dumped with `model_dump()`, as 1.0.0 does, so a `date`
or `Decimal` field keeps its type. Any other output is dumped, whole and to JSON values, only when it
holds a model the worker registers no class for, with field names rather than aliases, so a `HttpUrl`,
`Path` or `Enum` field is a string that XCom accepts. Registered models, in a container or not, are
left for the serde serializer.

### airflow.providers.common.ai.utils.output_type.dump_output_to_json(output)

Serialize an output as JSON that `rehydrate_pydantic_output` validates back, or `str()` if pydantic cannot.

### airflow.providers.common.ai.utils.output_type.dump_output_for_display(output)

Serialize an output as JSON for a reviewer to read, or `str()` if pydantic cannot.

### airflow.providers.common.ai.utils.output_type.rehydrate_pydantic_output(output_type, raw, \*, serialize_output, is_edited=True)

Turn the reviewed string back into `output_type`.

`raw` is JSON, or bare text for types pydantic builds from a string. A list of candidate types is validated as their union. `str` outputs, output
functions, pydantic-ai output markers such as `ToolOutput` and types pydantic has no schema for
return `raw` unchanged, and so does an unedited output that does not validate back (with a warning).

* **Parameters:**
  **is_edited** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- `False` when `raw` is the unmodified generated output.
* **Raises:**
  [**ReviewedOutputValidationError**](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.ReviewedOutputValidationError) -- If a reviewer's edit does not validate against `output_type`.
