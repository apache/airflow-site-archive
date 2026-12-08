# airflow.providers.common.ai.sandbox.base

Vendor-neutral contract for running agent commands and file operations in an isolated sandbox.

## Attributes

## Exceptions

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.sandbox.base.log

### airflow.providers.common.ai.sandbox.base.OWNER_TAG *= 'airflow_owner'*

Who the sandbox was provisioned for: the value of [`SandboxSpec.owner`](#airflow.providers.common.ai.sandbox.base.SandboxSpec.owner).

### airflow.providers.common.ai.sandbox.base.HOLDER_TAG *= 'airflow_holder'*

The agent task currently holding the sandbox, set on attach and cleared on release.

### airflow.providers.common.ai.sandbox.base.EXPIRES_AT_TAG *= 'airflow_expires_at'*

Unix time, in whole seconds, at which the backend will end the sandbox.

### airflow.providers.common.ai.sandbox.base.NETWORK_TAG *= 'airflow_network'*

The network policy the sandbox was provisioned with, as [`encode_network_policy()`](#airflow.providers.common.ai.sandbox.base.encode_network_policy) writes it.

### airflow.providers.common.ai.sandbox.base.WORKDIR_TAG *= 'airflow_workdir'*

The working directory the sandbox was provisioned with, when the creator chose one.

### airflow.providers.common.ai.sandbox.base.is_sandbox_handle(value)

Whether `value` can name a sandbox at all.

A handle travels between tasks by XCom and template, so the shapes a missing one
takes are known: `None` from a missing XCom under native rendering, the string
`"None"` from the default Jinja environment, and the empty string.

### *exception* airflow.providers.common.ai.sandbox.base.SandboxError

Bases: [`Exception`](https://docs.python.org/3/builtins/exceptions.html#Exception)

A sandbox operation failed in a way the agent may be able to work around.

The toolset turns this into a `ModelRetry` so the model can adjust and try
again within the run (a bad path, a command the image cannot run). Raised
from [`SandboxBackend.create()`](#airflow.providers.common.ai.sandbox.base.SandboxBackend.create) it is treated as terminal instead, since
the model cannot influence provisioning.

### *exception* airflow.providers.common.ai.sandbox.base.SandboxTerminalError

Bases: [`SandboxError`](#airflow.providers.common.ai.sandbox.base.SandboxError)

The sandbox is unusable and retrying the same call cannot succeed.

Credentials were rejected, the daemon is unreachable, the sandbox is gone.
The toolset lets this propagate and fail the task, so Airflow's own retry
handles it rather than the model burning its retry budget.

### *exception* airflow.providers.common.ai.sandbox.base.SandboxFileTooLargeError(path, size_bytes, max_bytes)

Bases: [`SandboxError`](#airflow.providers.common.ai.sandbox.base.SandboxError)

A file is larger than the caller's read budget, so it was not transferred.

#### path

#### size_bytes

#### max_bytes

### *class* airflow.providers.common.ai.sandbox.base.SandboxSpec

What a single sandbox should be provisioned with.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

Passed to [`SandboxBackend.create()`](#airflow.providers.common.ai.sandbox.base.SandboxBackend.create). Every field is optional and a
backend may not be able to honor all of them; a backend that cannot enforce
a field it was given must raise rather than silently ignore it, so a DAG
author never believes a restriction is in force when it is not.

* **Parameters:**
  * **env** -- Environment variables to set inside the sandbox. Airflow never
    populates this itself -- the DAG author decides what, if anything, the
    sandbox is given. Anything placed here is visible to model-generated
    code, so scope it to what that code legitimately needs.
  * **block_network** -- Deny all outbound network access. Defaults to `True`:
    an isolated sandbox that cannot phone home is the safe starting point,
    and egress is opened deliberately.
  * **allow_egress_to** -- Hostnames the sandbox may reach when
    `block_network` is `True`. An empty or unset value with
    `block_network=True` means no egress at all.
  * **allow_egress_to_cidrs** -- IPv4 address ranges, in CIDR notation such as
    `"203.0.113.0/24"` or `"203.0.113.7/32"`, the sandbox may reach when
    `block_network` is `True`, on any port and protocol. This is the
    right field for one service at a fixed public address; it cannot serve
    a package registry behind a CDN, whose addresses rotate, and a hosted
    backend cannot reach private (RFC 1918) addresses at all. A backend that
    enforces it does so at the address layer, which is a stronger guarantee
    than a hostname list gives, so it needs no opt-in. Both lists may be set
    together; how a backend combines them, and what that costs, is the
    backend's to document.
  * **owner** -- Who the sandbox is for, when a task provisions it for an agent
    task to attach to later. A [`SandboxToolset`](../../toolsets/sandbox/index.html.md#airflow.providers.common.ai.toolsets.sandbox.SandboxToolset)
    attaching to the sandbox has to present the same value, and by default it
    presents the Dag run it is part of, so the provisioning task in the same
    run writes `owner=dag_run_owner(context)`. Unset for a sandbox nobody
    will attach to. A backend that cannot record it must refuse it.

#### env *: [collections.abc.Mapping](https://docs.python.org/3/library/collections.abc.html#collections.abc.Mapping)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [str](https://docs.python.org/3/builtins/stdtypes.html#str)] | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### block_network *: [bool](https://docs.python.org/3/builtins/functions.html#bool)* *= True*

#### allow_egress_to *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)] | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### allow_egress_to_cidrs *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)] | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### owner *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

### airflow.providers.common.ai.sandbox.base.dag_run_owner(context)

Return the owner token naming the Dag run a task is part of: `"<dag_id>/<run_id>"`.

This is what a `SandboxToolset` presents when it attaches to a sandbox
without an explicit `owner`, so a task provisioning a sandbox for an agent
task in the same Dag run stamps it with `SandboxSpec(owner=dag_run_owner(context))`.
The pair is unique across the deployment where a bare `run_id` is not: two
Dags on the same schedule share their run ids. `context` is the task context,
as a `@task` receives it in `**context` or `get_current_context` returns it.

### airflow.providers.common.ai.sandbox.base.encode_network_policy(spec)

Serialize a spec's network policy for a sandbox tag, so an attaching toolset can read it back.

The toolset tells the model what the sandbox can reach, because a model that has to
discover a denied network by failing wastes a turn, or a whole command budget. An
attached sandbox was provisioned under a spec the toolset never sees, so the backend
records the policy on the sandbox at create and [`decode_network_policy()`](#airflow.providers.common.ai.sandbox.base.decode_network_policy) turns
it back into a spec. Compact JSON with sorted keys, so the same policy always encodes
the same way.

### airflow.providers.common.ai.sandbox.base.decode_network_policy(value)

Read a [`NETWORK_TAG`](#airflow.providers.common.ai.sandbox.base.NETWORK_TAG) value back into a spec carrying only the network fields.

Raises [`ValueError`](https://docs.python.org/3/builtins/exceptions.html#ValueError) when the value is not what [`encode_network_policy()`](#airflow.providers.common.ai.sandbox.base.encode_network_policy)
writes, so the caller decides what a stamp written by something else means.

### *class* airflow.providers.common.ai.sandbox.base.AttachedSandbox

What [`AttachableSandboxBackend.attach()`](#airflow.providers.common.ai.sandbox.base.AttachableSandboxBackend.attach) reports about the sandbox it just claimed.

`remaining_lifetime` is in seconds, or `None` when the creator recorded no expiry,
in which case nothing is claimed about it. `network` is the policy the sandbox was
provisioned with and `workdir` its working directory, each `None` when the
creator recorded nothing.

#### remaining_lifetime *: [float](https://docs.python.org/3/builtins/functions.html#float) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### network *: [SandboxSpec](#airflow.providers.common.ai.sandbox.base.SandboxSpec) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### workdir *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)*

### *class* airflow.providers.common.ai.sandbox.base.SandboxExecResult

Outcome of one command executed inside a sandbox.

`timed_out` means the command hit the budget, so `exit_code` carries no
meaning. `stdout_truncated` / `stderr_truncated` mean the backend
dropped bytes while reading that stream, before any model-facing formatting.
`sandbox_terminated` means the backend destroyed the sandbox to stop the
command, so the toolset must provision a fresh one before the next call.

`applied_timeout` is the deadline the backend actually gave the command,
when that differs from the one it was asked for -- a backend may have to
shorten it, for instance to fit what is left of a sandbox's life. `None`
means the requested deadline was used as given. The toolset reports this
rather than the request, so a model that times out is told the budget it
really had and can ask for something that fits.

#### exit_code *: [int](https://docs.python.org/3/builtins/functions.html#int)*

#### stdout *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### stderr *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### timed_out *: [bool](https://docs.python.org/3/builtins/functions.html#bool)* *= False*

#### stdout_truncated *: [bool](https://docs.python.org/3/builtins/functions.html#bool)* *= False*

#### stderr_truncated *: [bool](https://docs.python.org/3/builtins/functions.html#bool)* *= False*

#### sandbox_terminated *: [bool](https://docs.python.org/3/builtins/functions.html#bool)* *= False*

#### applied_timeout *: [float](https://docs.python.org/3/builtins/functions.html#float) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

### *class* airflow.providers.common.ai.sandbox.base.SandboxBackend

Bases: [`abc.ABC`](https://docs.python.org/3/library/abc.html#abc.ABC)

Contract for running commands and file operations in an isolated sandbox.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

The lifecycle is create -> (any number of operations) -> destroy, driven by
[`SandboxToolset`](../../toolsets/sandbox/index.html.md#airflow.providers.common.ai.toolsets.sandbox.SandboxToolset).
The four operation methods are named after the four tools the toolset
exposes, so the mapping from a model-facing tool to the backend call behind
it is literal; `create` and `destroy` are lifecycle and have no tool, and
neither has `export_file`, which hands a finished file to the Dag author. A
backend whose sandboxes can be found again from another process implements
[`AttachableSandboxBackend`](#airflow.providers.common.ai.sandbox.base.AttachableSandboxBackend) instead, which adds the ownership rules a
task-provisioned sandbox needs.

Implementations must be cheap to construct, because constructors run at
Dag-parse time: resolve credentials and open connections lazily, on first
use. `destroy` must be idempotent -- destroying an already-gone sandbox is
not an error. All methods are synchronous; the toolset offloads them to a
thread, so a call may block for as long as its timeout allows.

Raise [`SandboxError`](#airflow.providers.common.ai.sandbox.base.SandboxError) for a failure the model could work around, and
[`SandboxTerminalError`](#airflow.providers.common.ai.sandbox.base.SandboxTerminalError) for one it cannot.

#### name *: ClassVar[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

Short backend identifier (e.g. `"sbx"`), used in the toolset id.

#### *abstractmethod* create(\*, spec=None)

Provision one sandbox and return its handle (name or id).

`spec` of `None` means "no requirements stated": the backend applies
its own defaults and makes no guarantee. It is not the same as a default
[`SandboxSpec`](#airflow.providers.common.ai.sandbox.base.SandboxSpec), which is an explicit request for an isolated
sandbox. The toolset always sends a concrete spec, so `None` only
reaches a backend a caller drives directly.

Raise [`SandboxTerminalError`](#airflow.providers.common.ai.sandbox.base.SandboxTerminalError) if `spec` asks for something this
backend cannot enforce, rather than provisioning something weaker than
was asked for. It is terminal rather than recoverable because it states
a configuration fact the model cannot see and cannot fix by retrying.

Every failure raised here is terminal, whichever class carries it. The
model has no input into provisioning, so a [`SandboxError`](#airflow.providers.common.ai.sandbox.base.SandboxError) from
`create` is not something it can work around; the toolset re-raises one
as [`SandboxTerminalError`](#airflow.providers.common.ai.sandbox.base.SandboxTerminalError) and fails the task, so Airflow's retry
attempts the provisioning again.

#### *abstractmethod* run_command(sandbox, command, \*, timeout, max_output_bytes)

Run `command` through a shell in the sandbox, bounded by `timeout` seconds.

`max_output_bytes` bounds what the backend retains *per stream* while
reading, so unbounded command output cannot exhaust worker memory before
the toolset gets a chance to format it.

#### read_file(sandbox, path, \*, max_bytes)

Read a file from the sandbox.

Raise [`SandboxFileTooLargeError`](#airflow.providers.common.ai.sandbox.base.SandboxFileTooLargeError) instead of transferring a file
larger than `max_bytes`.

#### write_file(sandbox, path, content)

Write `content` to `path` in the sandbox, creating parent directories.

The payload rides in the command itself, so this default is bounded by
the guest's command-line length. A backend that can stream stdin or
upload directly should override.

#### list_directory(sandbox, path)

Return `(name, is_dir)` for each entry in a sandbox directory.

#### export_file(sandbox, path, dest, \*, max_bytes)

Copy a regular file out of the sandbox into `dest` and return the bytes written.

`dest` is a writable binary stream, typically an object-storage file, and the
copy goes through it without the whole file ever being held in worker memory,
so a file far over [`read_file()`](#airflow.providers.common.ai.sandbox.base.SandboxBackend.read_file)'s budget can leave the sandbox. Only a
regular file is exported: a directory, a device, or a FIFO is refused, since
none of them has a size to promise a caller. Raise
[`SandboxFileTooLargeError`](#airflow.providers.common.ai.sandbox.base.SandboxFileTooLargeError) instead of copying a file larger than
`max_bytes`, and [`SandboxError`](#airflow.providers.common.ai.sandbox.base.SandboxError) when the file changed size while it
was being copied, which means a process in the sandbox is still writing it.

This default reads the file in slices through [`run_command()`](#airflow.providers.common.ai.sandbox.base.SandboxBackend.run_command), one
command per slice, and needs `stat`, `tail`, `head` and `base64` in the
guest. It relies on `run_command` returning each slice's output intact, or
setting `stdout_truncated` when it could not, and on nothing but the command's
own output reaching stdout. Override it when the vendor can stream a file out,
and bound the whole copy by `_export_deadline()` as this one does, since a
guest that keeps sending a byte now and then never trips a stall timeout.

#### *abstractmethod* destroy(sandbox)

Tear down the sandbox. Must be idempotent.

### *class* airflow.providers.common.ai.sandbox.base.AttachableSandboxBackend

Bases: [`SandboxBackend`](#airflow.providers.common.ai.sandbox.base.SandboxBackend)

A backend whose sandboxes outlive the process that created them and can be found again.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

This is what lets one task provision a sandbox and a later agent task use it:
the provisioning task stamps the sandbox with [`SandboxSpec.owner`](#airflow.providers.common.ai.sandbox.base.SandboxSpec.owner), the
[`SandboxToolset`](../../toolsets/sandbox/index.html.md#airflow.providers.common.ai.toolsets.sandbox.SandboxToolset) attaches
with `attach_to=<handle>`, and the task that created the sandbox destroys it.
A backend that has no way to reach a sandbox from another process, such as
`sbx`, stays a plain [`SandboxBackend`](#airflow.providers.common.ai.sandbox.base.SandboxBackend) and the toolset refuses
`attach_to` for it at construction.

Two primitives are the vendor's to implement: [`read_tags()`](#airflow.providers.common.ai.sandbox.base.AttachableSandboxBackend.read_tags) and
[`write_tags()`](#airflow.providers.common.ai.sandbox.base.AttachableSandboxBackend.write_tags). The rules are written once, here, on top of them:

* **Who may attach.** A sandbox is attached only if its [`OWNER_TAG`](#airflow.providers.common.ai.sandbox.base.OWNER_TAG)
  equals the owner the toolset presents. A bare handle is never enough, so a
  wrong handle from an upstream XCom is refused rather than used. This stops a
  run reaching the wrong sandbox by mistake and gives attribution; it is not a
  boundary between authors, since anyone holding the vendor credential can
  rewrite the tags or drive the sandbox without the toolset.
* **One holder at a time.** Attaching stamps [`HOLDER_TAG`](#airflow.providers.common.ai.sandbox.base.HOLDER_TAG) with the
  attaching task and releasing clears it. A second, different holder is refused
  while the first is attached. The same holder may attach again, so a retry of
  the agent task finds its files after an attempt that died without releasing.
  The claim is a plain read-then-write over the vendor's tags, re-read after the
  write to catch a competing writer, so two tasks attaching in the same instant
  can both pass; it stops the sequential mistakes, not a race, and a Dag that
  needs a workspace per task provisions one per task.
* **The lifetime is the creator's.** `create` stamps [`EXPIRES_AT_TAG`](#airflow.providers.common.ai.sandbox.base.EXPIRES_AT_TAG),
  and [`attach()`](#airflow.providers.common.ai.sandbox.base.AttachableSandboxBackend.attach) reports what is left so the toolset can bound its commands
  and tell the model the clock it is on. `create` also records the network
  policy under [`NETWORK_TAG`](#airflow.providers.common.ai.sandbox.base.NETWORK_TAG), so the toolset can tell the model what the
  sandbox reaches, and the working directory under [`WORKDIR_TAG`](#airflow.providers.common.ai.sandbox.base.WORKDIR_TAG), so the
  attaching backend resolves relative paths where the creator's shell does.

#### *abstractmethod* read_tags(sandbox)

Return the tags on a sandbox.

Raise [`SandboxTerminalError`](#airflow.providers.common.ai.sandbox.base.SandboxTerminalError) if the sandbox does not exist or has
ended: attaching to it can never succeed.

#### *abstractmethod* write_tags(sandbox, tags)

Replace the sandbox's tags with `tags`.

#### attach(sandbox, \*, owner, holder)

Claim `sandbox` for `holder` and report what the creator recorded about it.

Raises [`SandboxTerminalError`](#airflow.providers.common.ai.sandbox.base.SandboxTerminalError) if the sandbox is not owned by `owner`
or is held by someone else; either is a fact about the Dag that no retry of
the agent task can change.

#### release(sandbox, \*, holder)

Give up `holder`'s claim on `sandbox` so another run may attach.

Idempotent, and never destroys anything: the sandbox belongs to the task
that created it. A claim held by someone else is left alone.
