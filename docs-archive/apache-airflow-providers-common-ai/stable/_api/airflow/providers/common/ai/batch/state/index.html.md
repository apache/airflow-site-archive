# airflow.providers.common.ai.batch.state

Run-stable idempotency state for `@task.llm_batch`, persisted outside XCom.

XCom is cleared at the start of every retry attempt (unlike a deferral
resume), so a `batch_id` pushed to XCom on submit is gone by the time a
retry's `execute()` runs -- the recovery this module exists for cannot rely
on XCom at all. State lives as a small JSON file on the same
[`ObjectStoragePath`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.ObjectStoragePath) as the batch's results, at
`{result_path}/_airflow_batch_state/{key}.json`, following the durable-cache
pattern in `durable/storage.py`.

Two invariants that must not be relaxed:

- The identity key never includes `try_number` -- that is the entire point
  of "run-stable": a retry must compute the *same* key as the attempt before
  it, so it can find and re-attach to that attempt's in-flight batch.
- The input fingerprint *does* include the output schema (see
  [`compute_fingerprint()`](#airflow.providers.common.ai.batch.state.compute_fingerprint)) -- changing `output_type` without changing
  the prompts must still be treated as a different batch, since the schema is
  part of what gets sent to the provider.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.batch.state.SCHEMA_VERSION *= 2*

### airflow.providers.common.ai.batch.state.compute_identity_key(\*, dag_id, task_id, run_id, map_index, loop_region_id=None, loop_index=None)

Return the run-stable identity key for one task instance (excluding `try_number`).

Uses `\x00` rather than `_` to join the components -- a plain
`_`-joined string collides (Dag `etl` + task `load_data` and Dag
`etl_load` + task `data` both yield `etl_load_data`), which would
let one task instance read or overwrite another's batch state. Outside a
task loop the key matches `durable/storage.py`'s `DurableStorage`
identity hash, which joins the same four fields for the same reason.
`DurableStorage` does not need the loop fields: task loops need Airflow
3.4, where the durable journal uses the task state store instead.

Inside a task loop, every iteration of a task has the same Dag, task and run ids and
`map_index`, so `loop_region_id` (the loop's trajectory) and `loop_index` (the
iteration) keep iterations apart, while retries of one iteration still share a key.
Outside a loop they are `None` and the key is unchanged.

### airflow.providers.common.ai.batch.state.compute_identity_key_for_context(context)

Return [`compute_identity_key()`](#airflow.providers.common.ai.batch.state.compute_identity_key) for the task instance `context` belongs to.

### airflow.providers.common.ai.batch.state.key16(key)

Return the short form of an identity key, used as the `custom_id` prefix and result filename stem.

16 hex characters is 64 bits of the full SHA-256 digest -- collision risk across the
(at most tens of thousands of requests in) a single batch, or across the
handful of concurrent task instances writing under the same `result_path`,
is astronomically below the odds of a provider-side outage; a shorter,
more manageable id is worth that trade for something humans read in
filenames and provider dashboards.

### airflow.providers.common.ai.batch.state.compute_output_schema_digest(output_schema)

Hash the output schema material on its own.

Stored alongside the combined input fingerprint so a stale-state error
message can say *which* part changed (prompts vs. the `output_type`
schema) instead of only "something changed".

### airflow.providers.common.ai.batch.state.compute_fingerprint(\*, requests, llm_conn_id, model_id, system_prompt, max_tokens, request_params, output_schema)

Hash everything that determines the request content and which account it is billed to.

`output_schema` is caller-supplied (the literal string `"str"` for an
unstructured batch, or an `OutputSpec.json_schema` dict otherwise) --
this module does not know how to derive a schema from `output_type`
itself; that logic lives in `batch/output_schema.py`, which this module
does not import.

Schema is included deliberately: it is sent to the provider as part of
every request body (OpenAI's `response_format`, Anthropic's
`tools[0].input_schema`), so a change to it -- an added field, an
edited description -- is a change to the request content, not just to how
the response gets parsed. Without this, clearing a task after editing its
Pydantic `output_type` would silently re-attach to a batch whose results
were produced under the *old* schema.

`llm_conn_id` is included for a different but equally serious reason:
two `pydanticai` connections can point at two different accounts (or
even two different providers' API keys entirely). Without it, switching
`llm_conn_id` and rerunning would silently re-attach to -- and return
the results of -- a batch submitted under a completely different
account than the one the current run is configured to use.

### *class* airflow.providers.common.ai.batch.state.BatchStateRecord

The on-disk record at `{result_path}/_airflow_batch_state/{key}.json`.

Written in two phases (see [`write_intent()`](#airflow.providers.common.ai.batch.state.write_intent) / [`write_submitted()`](#airflow.providers.common.ai.batch.state.write_submitted))
so a crash between "submit request sent" and "submit response received"
leaves a trace the next attempt can act on (see
[`find_orphaned_batch()`](../base/index.html.md#airflow.providers.common.ai.batch.base.BatchAdapter.find_orphaned_batch)).

Re-attach eligibility is decided by comparing `input_fingerprint`, never
`output_type_ref` -- the ref is a human-readable label only and can
stay identical while the schema underneath it changes.

#### schema_version *: [int](https://docs.python.org/3/builtins/functions.html#int)*

#### key *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### input_fingerprint *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### output_schema_digest *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### intent_at *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### adapter *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### llm_conn_id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### model_id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### output_type_ref *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### batch_id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### provider_input_ref *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### request_count *: [int](https://docs.python.org/3/builtins/functions.html#int) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### submitted_at *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### provider_handle *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### to_dict()

#### *classmethod* from_dict(data)

### airflow.providers.common.ai.batch.state.write_intent(result_path, \*, key, input_fingerprint, output_schema_digest, intent_at)

Phase A: record intent to submit, before any network call.

`batch_id` is `null`; this record exists so a crash between "submit
sent" and "submit response received" leaves a trace. Overwritten by
[`write_submitted()`](#airflow.providers.common.ai.batch.state.write_submitted) once the provider responds. `intent_at` feeds
orphan recovery's `not_before` check.

### airflow.providers.common.ai.batch.state.write_submitted(result_path, \*, key, input_fingerprint, output_schema_digest, intent_at, adapter, llm_conn_id, model_id, output_type_ref, batch_id, provider_input_ref, request_count, submitted_at, provider_handle=None)

Phase B: overwrite the intent record with the full record, once the provider has accepted the batch.

### airflow.providers.common.ai.batch.state.read_state(result_path, key)

Return the recorded state for `key`, or `None` if no record exists.

Only a genuine not-found reads as "no recorded batch". Any other failure
(a transient object-storage error, a corrupt file, a record written by a
different schema version) raises
[`LLMBatchStateReadError`](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.LLMBatchStateReadError)
instead of degrading to `None`, because "could not read the state" and
"there is no state" are different facts and conflating them turns an I/O
blip into a duplicate, billable submission.

### airflow.providers.common.ai.batch.state.delete_state(result_path, key)

Delete the recorded state for `key` so the next attempt submits a fresh batch.

Only two outcomes call this: a provider-side `failed` (nothing ran) and a
cancellation that lost requests. Every path where the batch is still alive
or its results are still worth re-landing leaves the file in place.
