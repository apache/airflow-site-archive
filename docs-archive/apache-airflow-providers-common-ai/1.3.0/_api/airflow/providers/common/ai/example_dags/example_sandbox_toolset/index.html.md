# airflow.providers.common.ai.example_dags.example_sandbox_toolset

Example Dags for `SandboxToolset`.

Six shapes, each a job a data team actually runs:

1. An agent investigates a revenue anomaly. It queries the warehouse through a
   `SQLToolset` (the credential stays in the task, the model only sees rows) and
   does the arithmetic in a Modal sandbox with pandas baked into the image, so a
   bad pivot or a runaway loop costs a 0.125-core sandbox rather than a worker slot.
2. An agent normalizes a vendor CSV whose columns drift every month, on the local
   `sbx` backend. Same toolset, same prompt, one constructor argument different,
   which is how the same Dag moves from a laptop to production.
3. A plain `@task` drives a backend directly to convert a file the Dag already
   knows how to convert. No model is involved. This is the shape for producing an
   artifact when the Dag knows the job.
4. A `@task` provisions the sandbox, an agent attaches to it, and another
   `@task` reads the report the agent wrote and destroys the sandbox. The task
   that creates the sandbox decides what goes in, in ordinary Python at run time,
   and a file the agent built comes out without crossing the model's context.
5. An agent writes a file and the toolset exports it to object storage when the
   run ends, for a downstream task to load. No task has to own the sandbox, so
   this is the shorter shape whenever the file is all that must come out.
6. The vendor file again, on a self-hosted OpenSandbox server, with PyPI on the
   sandbox's egress allowlist so the agent can install a parser it needs.
7. The vendor file on Modal, with the parser baked into the image so the sandbox
   needs no network at all.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.SQLToolset *= None*

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.modal *= None*

### *class* airflow.providers.common.ai.example_dags.example_sandbox_toolset.Findings(/, \*\*data)

Bases: `pydantic.BaseModel`

What the investigation concluded, in a shape a downstream task can act on.

#### summary *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### suspected_cause *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### affected_segments *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

#### confidence *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

### *class* airflow.providers.common.ai.example_dags.example_sandbox_toolset.ColumnPair(/, \*\*data)

Bases: `pydantic.BaseModel`

One vendor column and the staging column it maps onto.

#### vendor_column *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### staging_column *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

### *class* airflow.providers.common.ai.example_dags.example_sandbox_toolset.ColumnMapping(/, \*\*data)

Bases: `pydantic.BaseModel`

How the vendor's columns map onto the staging schema.

#### mapped *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[ColumnPair](#airflow.providers.common.ai.example_dags.example_sandbox_toolset.ColumnPair)]*

#### unmapped *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

#### notes *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.ANALYSIS_IMAGE

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.VENDOR_SAMPLE *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""Order Ref,Customer,Order Dt,Amt (USD),Ship Country
A-1001,Acme Ltd,2026-03-01,1250.00,GB
A-1002,Globex,03/02/2026,980.50,US
A-1003,Initech,2 Mar 2026,"1,100.00",DE
"""
```

</details>

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.example_sandbox_agent_local()

Map a vendor's drifting columns onto the staging schema, developing against `sbx`.

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.MIB *= 1048576*

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.CONVERT_SCRIPT *= Multiline-String*

<details><summary>Show Value</summary>
```python
"""import sys
import pandas as pd

frame = pd.read_csv(sys.argv[1])
frame.columns = [c.strip().lower().replace(" ", "_") for c in frame.columns]
frame = frame.drop_duplicates()
frame.to_parquet(sys.argv[2], index=False)
print(f"{len(frame)} rows, {len(frame.columns)} columns")
"""
```

</details>

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.example_sandbox_task_artifact()

Convert a CSV to parquet inside a sandbox and land the result in object storage.

No agent is involved. The Dag knows exactly what to run, so a model would add
nothing. Driving the backend from a task also gives the caller the sandbox's
whole lifetime: it puts the input in, runs the conversion, and reads the result
out, with the bytes moving through the worker. When an agent has to produce the
file instead, see example 5.

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.example_sandbox_attach()

An agent writes a report file inside a sandbox a task created, and a task reads it out.

The toolset's own sandbox is provisioned on the first tool call from a spec fixed
in the Dag file, and destroyed when the run ends. Here the sandbox belongs to the
Dag instead: `provision` creates it at run time, so anything it needs can come
from a connection or object storage, `analyse` attaches to it, and `collect`
reads the file the agent wrote after the run has ended, then destroys it.

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.STAGING_URI *= 'file:///tmp/airflow-sandbox-example/{{ run_id }}/staging.csv'*

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.example_sandbox_agent_export()

Have an agent normalize a vendor file, export the result, and load it downstream.

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.example_sandbox_agent_opensandbox()

Map a vendor's drifting columns in a sandbox on your own OpenSandbox server.

### airflow.providers.common.ai.example_dags.example_sandbox_toolset.PARSER_IMAGE
