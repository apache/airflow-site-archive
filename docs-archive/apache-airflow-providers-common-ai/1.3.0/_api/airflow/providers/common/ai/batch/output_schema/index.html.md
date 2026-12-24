# airflow.providers.common.ai.batch.output_schema

Provider-neutral structured-output layer for `@task.llm_batch`.

This module knows nothing about any provider -- it only knows Pydantic. It
turns `output_type` into a JSON Schema adapters can translate into their own
request shape ([`OutputSpec`](#airflow.providers.common.ai.batch.output_schema.OutputSpec)), and turns an adapter's extracted
response back into a validated value or an explicit failure
([`ValidationOutcome`](#airflow.providers.common.ai.batch.output_schema.ValidationOutcome)).

Deliberately does **not** call
[`rehydrate_pydantic_output()`](../../utils/output_type/index.html.md#airflow.providers.common.ai.utils.output_type.rehydrate_pydantic_output):
that helper raises when a reviewer's edit fails validation, which fails the whole
task. That is right for the HITL round-trip it was built for but wrong here -- a
batch item that fails validation must be recorded as failed
(`status: "invalid_output"`) while the rest of the batch carries on.

## Classes

## Functions

## Module Contents

### *class* airflow.providers.common.ai.batch.output_schema.OutputSpec

The translation of `output_type` into a provider-agnostic structured-output request.

Built once per task execution (the schema is identical for every request
in the batch), then passed to the adapter's
[`build_output_directive()`](../base/index.html.md#airflow.providers.common.ai.batch.base.BatchAdapter.build_output_directive)
and, on the way back, to [`validate_extracted_output()`](#airflow.providers.common.ai.batch.output_schema.validate_extracted_output).

#### output_type *: [type](https://docs.python.org/3/builtins/functions.html#type)*

#### is_structured *: [bool](https://docs.python.org/3/builtins/functions.html#bool)*

#### json_schema *: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), Any]*

#### schema_name *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### type_adapter *: pydantic.TypeAdapter[Any]*

#### wrapped *: [bool](https://docs.python.org/3/builtins/functions.html#bool)* *= False*

### airflow.providers.common.ai.batch.output_schema.build_output_spec(output_type)

Build the [`OutputSpec`](#airflow.providers.common.ai.batch.output_schema.OutputSpec) for a `@task.llm_batch` `output_type`.

`output_type is str` (the default) produces an unstructured spec: no
schema is generated and adapters skip `build_output_directive` /
`extract_output` validation entirely. Any other type -- a `BaseModel`
subclass, or another type `TypeAdapter` supports (`int`,
`list[str]`, ...), matching what `@task.llm`'s `output_type`
already accepts -- produces a JSON Schema.

* **Raises:**
  [**LLMBatchOutputTypeError**](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.LLMBatchOutputTypeError) -- `output_type` cannot produce a JSON
  Schema at all (e.g. a bare class with no Pydantic-compatible fields).
  Raised eagerly, before any request is built or submitted.

### *class* airflow.providers.common.ai.batch.output_schema.ValidationOutcome

The result of validating one item's `ExtractedOutput` against an [`OutputSpec`](#airflow.providers.common.ai.batch.output_schema.OutputSpec).

#### ok *: [bool](https://docs.python.org/3/builtins/functions.html#bool)*

#### value *: Any | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### raw_text *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### error_message *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

### airflow.providers.common.ai.batch.output_schema.validate_extracted_output(extracted, spec)

Validate one item's extracted output against `spec`, never raising.

"The model returned something that doesn't match `output_type`" is
batch *data*, not an exception -- the caller records `ok=False` items as
`status: "invalid_output"` and keeps processing the rest of the stream.

When `spec.is_structured` is `False` (`output_type is str`), the
text passes through unchanged with no validation at all.

Structured output is validated as JSON whichever `kind` it arrived as, because a
model response is a JSON document: a strict `output_type` takes a `date` or
`UUID` from a JSON string, and would reject that same string as a Python value.
