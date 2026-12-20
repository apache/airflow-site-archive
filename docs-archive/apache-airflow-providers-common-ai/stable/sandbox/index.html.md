<a id="howto-sandbox"></a>

# Sandboxes

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../stability.html.md#howto-stability).

[`SandboxToolset`](../_api/airflow/providers/common/ai/toolsets/sandbox/index.html.md#airflow.providers.common.ai.toolsets.sandbox.SandboxToolset) gives an agent a
disposable workspace to run the code it writes. Without one, that code runs on the
Airflow worker: a skill script, a hand-written tool that shells out, or generated glue
in [code mode](../code_mode.html.md#code-mode) all execute on the host that holds your connections,
your filesystem and your network position, and the code was generated a moment ago
from inputs you do not control.

Use it when a model inside a running task writes code you cannot name in advance, and
that code needs a real shell, a real interpreter or packages: reading a vendor file
nobody has a schema for, pivoting query results with pandas, converting dbt models
between SQL dialects, or reproducing a failing task's traceback. Use something else when:

- **The model only calls operations you can name.** Use
  [`SQLToolset`](../_api/airflow/providers/common/ai/toolsets/sql/index.html.md#airflow.providers.common.ai.toolsets.sql.SQLToolset) or
  [`HookToolset`](../_api/airflow/providers/common/ai/toolsets/hook/index.html.md#airflow.providers.common.ai.toolsets.hook.HookToolset). They are narrower,
  their results are bounded, and the credential never reaches the model.
- **The model chains tools you registered with a little glue logic.** Use
  [code mode](../code_mode.html.md#code-mode). It needs no backend and nothing to provision.
- **The whole task, connections included, has to run off a shared worker.** Use
  `KubernetesExecutor`. It gives the task its own pod, and model-written code still
  runs in that pod with the task's credentials, so the two combine
  ([Choosing the boundary](security.html.md#sandbox-boundaries)).
- **You are launching a payload whose image and command are known when it starts.**
  Use `KubernetesPodOperator`.

* [Configure a sandbox](configuration.html.md)
* [Backends](backends/index.html.md)
* [Isolation and security](security.html.md)

<a id="sandbox-quick-start"></a>

## Quick start

The first example runs on Modal. Install the Modal extra, which also installs the Modal
provider, and create a `modal` connection with the Modal token id as its login and
the token secret as its password. The backend reads `modal_default` unless you pass
`modal_conn_id`; without that connection it uses the worker's own Modal credentials,
as the [Modal connection page](https://airflow.apache.org/docs/apache-airflow-providers-modal/stable/connections.html#howto-connection-modal) describes. Nothing is read
until the first sandbox is created, so a Dag file that constructs the backend parses
without credentials present:

```bash
pip install 'apache-airflow-providers-common-ai[modal]'
airflow connections add modal_default --conn-type modal \
    --conn-login "$MODAL_TOKEN_ID" --conn-password "$MODAL_TOKEN_SECRET"
```

An agent investigating a revenue anomaly. The warehouse is reached through a
[`SQLToolset`](../_api/airflow/providers/common/ai/toolsets/sql/index.html.md#airflow.providers.common.ai.toolsets.sql.SQLToolset), so the credential
stays in the task and the model only ever sees rows. The arithmetic happens in a
hosted sandbox with pandas baked into the image, so the sandbox needs no network,
and a bad pivot or a runaway loop costs a small sandbox rather than a worker slot:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_sandbox_toolset.py`](https://github.com/apache/airflow/blob/c88d955d0502b15c579e758ea8aeee773e9553f5/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_sandbox_toolset.py):

```python
    # Packages come from the image, so the sandbox needs no network at all. The
    # image is built by Modal the first time it is used and cached after that.
    ANALYSIS_IMAGE = modal.Image.from_registry("python:3.12-slim").pip_install("pandas")

    @dag(
        schedule=None,
        start_date=datetime(2024, 1, 1, tzinfo=UTC),
        catchup=False,
        tags=["example", "sandbox"],
    )
    def example_sandbox_agent_investigation():
        """Work out why daily revenue moved, with the warehouse and the workspace kept apart."""
        AgentOperator(
            task_id="investigate",
            prompt=(
                "Revenue for {{ ds }} moved more than 10% against the trailing seven-day "
                "average. Find out which region and channel explain the move, and how sure you are."
            ),
            system_prompt=(
                "You are a revenue analyst. Use the SQL tools to pull daily aggregates by region "
                "and channel for the two weeks up to and including the date in question. Write "
                "the rows into the sandbox as CSV and use pandas there for pivots and "
                "comparisons rather than doing arithmetic in your head. The sandbox has no "
                "network access and pandas is already installed; do not try to install anything. "
                "If a script fails, read the traceback, fix it and run it again."
            ),
            llm_conn_id="pydanticai_default",
            output_type=Findings,
            toolsets=[
                # The warehouse credential is held by the hook, in the task process. The
                # model calls named operations and sees rows; it never sees the password
                # and cannot pass it into the sandbox except by typing rows it was shown.
                SQLToolset(
                    db_conn_id="warehouse",
                    allowed_tables=["analytics.daily_revenue", "analytics.orders"],
                    max_rows=500,
                ),
                # Everything the model writes and runs happens here: off the worker, no
                # egress, nothing of Airflow's inside, destroyed when the run ends.
                SandboxToolset(
                    ModalSandboxBackend(image=ANALYSIS_IMAGE, cpu=1),
                    # The default spec already denies all egress and injects no
                    # environment. Stated here so the intent is visible in the Dag.
                    spec=SandboxSpec(block_network=True),
                ),
            ],
        )

```

Run against a test warehouse with two weeks of daily revenue, in which EMEA web revenue
was seeded to jump on the run date, the task log ends with a summary of the run and the
order of the agent's tool calls. Every `run_command` and `write_file` ran in the Modal
sandbox; every `query` ran in the task:

```text
LLM run complete: model=claude-sonnet-5, requests=27, tool_calls=27, input_tokens=273753, output_tokens=7137, total_tokens=280890
LLM run cost: $0.1557896 (USD, best-effort)
Tool call sequence: list_tables -> get_schema -> get_schema -> query -> write_file -> write_file -> run_command -> run_command -> query -> query -> query -> query -> write_file -> run_command -> query -> query -> query -> query -> run_command -> run_command -> run_command -> run_command -> run_command -> run_command -> run_command -> write_file -> run_command -> final_result
```

The `Findings` the task returned to XCom, with `summary` and `suspected_cause`
shortened here:

```json
{
  "summary": "Total revenue on 2026-10-05 was $24,864 vs a trailing-7-day average (09-28 to 10-04) of $21,522 — a +15.5% move, exceeding the 10% threshold. Breaking revenue down by region×channel, EMEA/web is the sole driver ...",
  "confidence": "high",
  "suspected_cause": "A step-change in average order value for EMEA/web orders on 2026-10-05 (order count stayed flat at 3, but per-order amount jumped from ~$1,600-$1,733 to $3,040, ~1.75x normal) ...",
  "affected_segments": ["EMEA / web"]
}
```

An open-ended investigation can take many model requests. With `usage_limits` unset,
pydantic-ai's own default of 50 requests still applies, and a run that needs more fails
the task with `UsageLimitExceeded: The next request would exceed the request_limit of
50`; one of the two runs of this Dag captured for this page did. Pass `usage_limits={"request_limit": 100}`, or
a `cost_limit`, to set the budget yourself.

The same toolset on the local `sbx` backend, for developing on a laptop. Here
the agent maps a vendor file whose columns drift onto a staging schema: it writes a
script, runs it, reads the traceback and fixes it. Swapping `SbxSandboxBackend` for `ModalSandboxBackend`
is the only change between this Dag and production:

Excerpt from [`providers/common/ai/src/airflow/providers/common/ai/example_dags/example_sandbox_toolset.py`](https://github.com/apache/airflow/blob/c88d955d0502b15c579e758ea8aeee773e9553f5/providers/common/ai/src/airflow/providers/common/ai/example_dags/example_sandbox_toolset.py):

```python
@dag(
    schedule=None,
    start_date=datetime(2024, 1, 1, tzinfo=UTC),
    catchup=False,
    tags=["example", "sandbox"],
)
def example_sandbox_agent_local():
    """Map a vendor's drifting columns onto the staging schema, developing against ``sbx``."""
    AgentOperator(
        task_id="map_columns",
        prompt=(
            "Here is a sample of this month's vendor export:\n\n"
            f"{VENDOR_SAMPLE}\n"
            "Our staging table has the columns order_id, customer_name, ordered_at (ISO "
            "date), amount_usd (decimal) and country_code. Write a Python script that reads "
            "the sample and produces a row for each order in the staging shape, run it, and "
            "fix it until every row parses. Then report the column mapping you settled on and "
            "anything you could not map."
        ),
        system_prompt=(
            "You have a sandbox with Python 3.12 and the standard library, no network, and "
            "an empty working directory. Write the sample to a file first, then iterate on a "
            "script until it runs cleanly. Read tracebacks and fix the code rather than "
            "guessing."
        ),
        llm_conn_id="pydanticai_default",
        output_type=ColumnMapping,
        toolsets=[
            # ``sbx`` runs a microVM on this machine and needs the ``sbx`` CLI, a Docker
            # login and KVM on Linux, which makes it a laptop and dev-host backend. Swap
            # it for ``ModalSandboxBackend()`` and nothing else in this Dag changes.
            SandboxToolset(SbxSandboxBackend(host_network_policy="deny-all")),
        ],
    )


```

`host_network_policy="deny-all"` is there because `sbx` cannot block egress per
sandbox. Leave it out and the backend refuses to provision the default spec, which
denies all egress, and the task fails
([a failed provisioning fails the task](configuration.html.md#sandbox-lifecycle)) with:

```text
airflow.providers.common.ai.sandbox.base.SandboxTerminalError: SandboxSpec asks for no network egress, but this backend cannot enforce that per sandbox and the host policy has not been declared. Run 'sbx policy init deny-all' on the worker host and pass host_network_policy='deny-all', or pass SandboxSpec(block_network=False) to acknowledge that egress is open.
```

<a id="sandbox-placement"></a>

## How it works

The toolset moves exactly four tools into the sandbox. Everything else on the agent
stays where the task runs:

```mermaid
flowchart TB
    model["Model provider"]
    db[("Warehouse")]
    subgraph host["Worker host or task pod"]
        subgraph task["Airflow task"]
            loop["Agent loop<br/>message history, LLM credential"]
            other["SQLToolset, HookToolset and every other toolset<br/>connection credentials stay here"]
            client["SandboxToolset<br/>backend credential stays here"]
        end
        sbx["sbx microVM<br/>local development only"]
    end
    remote["Modal, OpenSandbox, OpenShell, Boat or Islo sandbox<br/>run_command, read_file,<br/>write_file, list_directory"]
    model <--> loop
    db <--> other
    loop <--> other
    loop <--> client
    client <--> remote
    client <-.->|"or, on a laptop"| sbx
```

| Tool | What it does |
|---|---|
| `run_command` | Runs a shell command. Pipes, redirection, `&&` and globs work. A<br/>non-zero exit is reported as output, not raised, so the model reads<br/>`stderr` and corrects itself. |
| `read_file` | Reads a text file, head-first, and reports the next `offset` so the<br/>model can page through a long file. |
| `write_file` | Writes text to a file, creating parent directories. |
| `list_directory` | Lists a directory. Directories are shown with a trailing `/`. |

The backend provisions the sandbox on the model's first tool call and tears it down
when the agent run ends. Commands and files the model sends through these four tools
run inside the sandbox, with only what `SandboxSpec.env` puts there. No connection,
variable or worker environment variable goes in, and neither does the credential that
provisioned the sandbox. The agent loop, the model calls and every other toolset keep
the task's authority ([Security boundary](security.html.md#sandbox-security)).

**Whether this grants something new depends on what the agent already had.** An agent
with a skill script or a shell tool already ran generated code on the worker, and this
is where that code should run instead. An agent that only had named database
operations is being granted a general shell for the first time, in a workspace with
less authority than the worker, and you are choosing to grant it.

**With** [code mode](../code_mode.html.md#code-mode) **on as well**, the three file tools
fold into `run_code` as callables the generated code can loop over, and
`run_command` stays a tool the model calls directly, so a shell command is
written as a shell command rather than quoted inside generated Python. Both paths
reach the same sandbox: there is one per agent run whichever way a call arrives.

<a id="sandbox-choose-backend"></a>

## Choose a backend

Six backends ship. Swapping one for another means swapping the backend's constructor;
the tools the model sees stay the same:

| Backend | Where the sandbox runs | Credential that provisions it | Use it for |
|---|---|---|---|
| [Modal](backends/modal.html.md) | Modal's infrastructure (hosted) | A `modal` connection (`modal_conn_id`) | Production, including workers on Kubernetes |
| [Islo](backends/islo.html.md) | Islo's infrastructure (hosted) | `ISLO_API_KEY` | A hosted sandbox, including from workers on Kubernetes |
| [Boat](backends/boat.html.md) | Boat's infrastructure (hosted) | `boat_conn_id`, or `BOAT_API_KEY` | A hosted sandbox that may have open egress: Boat cannot restrict it |
| [OpenSandbox](backends/opensandbox.html.md) | Your OpenSandbox server, on Docker or Kubernetes (self-hosted) | `opensandbox_conn_id`, or `OPEN_SANDBOX_DOMAIN` and `OPEN_SANDBOX_API_KEY` | Production on infrastructure you run |
| [OpenShell](backends/openshell.html.md) | Your OpenShell gateway (self-hosted), verified with its Docker driver only | The worker's `openshell` CLI gateway registration | A self-hosted backend on one machine, with no account |
| [sbx](backends/sbx.html.md) | A Docker Sandboxes microVM on the worker host | The host's `sbx login` | Local development only |

An `sbx` microVM cannot run inside an unprivileged pod, so a worker on Kubernetes
needs one of the other five. How isolation, egress enforcement, command timeouts and
attaching differ between them is on [Sandbox backends](backends/index.html.md), and
[Bringing your own backend](backends/custom.html.md#sandbox-byo) covers plugging in a vendor that is not listed.

<a id="sandbox-limitations"></a>

## When to choose it

**Choose it when** the work is running code the model wrote, rather than calling a tool
you picked in advance; the opening of this page lists what to use instead.

**What it cannot do**

- **It does not contain the agent.** Pairing it with a credential-bearing toolset
  on the same agent leaves that credential within reach of a steered model
  ([Security boundary](security.html.md#sandbox-security)).
- **Nothing survives the run** in a sandbox the toolset provisions itself, including
  across task retries. On Modal, a task can provision a sandbox for the agent to attach
  to, and that one does ([Share a sandbox between tasks](configuration.html.md#sandbox-attach)).
- **A file the agent built leaves through** `exports` **or a task**, never through
  the model's context, which is text-only and capped ([Get a file out](configuration.html.md#sandbox-results)).
- **An agent's sandbox gets a credential from a connection only when a task provisions
  the sandbox and the agent attaches to it**, which needs Modal, and anything injected is
  readable by the model ([Give code in the sandbox a credential](configuration.html.md#sandbox-credentials)).
- **It cannot be combined with durable execution.** `durable=True` raises, and by
  default the operator turns durable execution off for that task and logs why. HITL
  review and per-tool approval work only when the toolset is attached to a sandbox
  another task created with `attach_to` ([What happens when something fails](configuration.html.md#sandbox-lifecycle)).
- **A run that outlives its sandbox's lifetime fails the task**: `sandbox_timeout`,
  or `ttl_seconds` on Boat ([What happens when something fails](configuration.html.md#sandbox-lifecycle)).
- **A backend refuses a network rule it cannot enforce.** It raises rather than
  provisioning a looser sandbox, so the same
  `SandboxSpec` can work on one backend and be refused on another
  ([What differs between the backends](backends/index.html.md#sandbox-backend-differences)).
- **A failed teardown is logged, not raised**, so a teardown blip cannot fail a
  finished run; reclaiming the sandbox is then the backend's lifetime or an
  operator's sweep ([Clean up and control cost](configuration.html.md#sandbox-cost)).

**A real example.** `example_sandbox_toolset.py` in this provider's example Dags
has the two agents in the quick start, a `@task` producing a file through a
sandbox, an agent attaching to a task-owned sandbox, and an agent exporting a file.
Each backend also has a system test, `example_sandbox_toolset_<backend>.py`, that runs
against the real service and is reachable from the System Tests entry in the sidebar.

**Credentials and where it runs.** Only what `SandboxSpec.env` names enters the
sandbox; the backend table above lists each backend's provisioning credential and where
its sandbox runs. Its tools run one at a time (`sequential=True`), so a slow command
holds up the model's other tool calls in that step ([Tool calls as barriers](../toolsets/index.html.md#toolset-call-barriers)).

<a id="sandbox-other-frameworks"></a>

## With another agent framework

A Strands, Google ADK or OpenAI Agents SDK agent, or a loop on the Anthropic SDK's tool
runner, can use the same sandbox through its adapter (see [Agent frameworks](../frameworks/index.html.md)). Outside a
Pydantic AI run nothing ends the run for the toolset, so the task owns the sandbox's
life: open the toolset with `with` (or `async with`) around the agent, and the
sandbox it provisions is destroyed when the block ends, however the agent finishes:

```python
from strands import Agent

from airflow.providers.common.ai.sandbox.modal import ModalSandboxBackend
from airflow.providers.common.ai.tools.strands import AirflowTools
from airflow.providers.common.ai.toolsets import SandboxToolset, SQLToolset
from airflow.sdk import task

warehouse = SQLToolset("warehouse", allowed_tables=["ledger"])


@task
def reconcile() -> str:
    with SandboxToolset(ModalSandboxBackend()) as sandbox:
        agent = Agent(plugins=[AirflowTools(warehouse, sandbox)])
        return str(agent("Reconcile the September ledger against the warehouse."))
```

A tool call made before the block or after it raises `SandboxTerminalError` saying
the toolset is not open and must be used inside `with sandbox:` or
`async with sandbox:`, rather than provisioning a sandbox nothing would destroy. The toolset's own error rules hold as well: a command
that fails is output the model reads, and a sandbox that cannot be provisioned ends the
agent run so the task fails.
