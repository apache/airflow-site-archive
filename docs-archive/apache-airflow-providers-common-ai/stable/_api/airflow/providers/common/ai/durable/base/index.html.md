# airflow.providers.common.ai.durable.base

Shared interface for durable execution storage backends.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.durable.base.DURABLE_KEY_PREFIX *= '_\_commonai_durable_\_'*

### airflow.providers.common.ai.durable.base.build_step_key(run, position)

Build the journal key for the step at `position` of the agent run `run`.

### airflow.providers.common.ai.durable.base.build_run_meta_key(run)

Build the journal key for what the agent run `run` keeps about itself across attempts.

### airflow.providers.common.ai.durable.base.RUN_ID_KEY *= '_\_commonai_durable_\_run_id'*

### airflow.providers.common.ai.durable.base.RUNS_KEY *= '_\_commonai_durable_\_runs'*

### airflow.providers.common.ai.durable.base.TOOL_CONFIG_KEY *= 'airflow'*

### *class* airflow.providers.common.ai.durable.base.DurableStorageProtocol

Bases: `Protocol`

Persistence contract shared by the durable execution storage backends.

Implemented by [`DurableStorage`](../storage/index.html.md#airflow.providers.common.ai.durable.storage.DurableStorage)
(ObjectStorage, Airflow < 3.3) and
[`TaskStateStoreDurableStorage`](../task_state_store/index.html.md#airflow.providers.common.ai.durable.task_state_store.TaskStateStoreDurableStorage)
(AIP-103 task state store, Airflow >= 3.3). The journal depends on this interface,
not a concrete backend.

An entry is a JSON-compatible dict. `save_step` returns whether the entry was
written: a backend may skip a write (a value it cannot store, a store write that
fails) without failing the step, which then runs again on retry.

#### save_step(key, entry)

#### load_step(key)

#### delete_steps(keys)

Delete these entries. Best-effort, so it must not raise.

It runs after the work succeeded, and before a task pauses for input to drop entries
the attempt replaced; there the caller reads the keys back to find any that survived.
