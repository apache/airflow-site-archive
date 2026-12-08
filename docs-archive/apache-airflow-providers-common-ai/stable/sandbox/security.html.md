<a id="sandbox-isolation"></a>

# Isolation and security

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../stability.html.md#howto-stability).

<a id="sandbox-security"></a>

## Security boundary

**The sandbox does not contain the agent.** The agent loop, the model calls and
every other toolset on the same agent still run in the worker process with the
worker's credentials. An agent that has `SandboxToolset` *and* a toolset that
can reach connections has a contained code tool sitting beside a credential path
that is not contained: a prompt injection arriving in a queried row can steer the
model into calling the credentialed tool, and that call executes from the worker
with the connection's full grants. Moving the sandbox to a hosted backend changes
none of this.

The controls for that risk are different controls. Give the agent only the
toolsets it needs. Point every connection at a least-privilege role. Prefer a
capability toolset, which lets the model *use* a connection without ever holding
it, over a credential in `SandboxSpec.env`, which the model can read. And treat
a table allowlist as a check on which tables the model asks for, not a limit on what
the connection can reach.

Isolation is one of several controls an agent needs, and each has a limit:

| Protection | Question it answers | Where it stops | What provides it |
|---|---|---|---|
| Tool selection and argument checks | Which actions can the model request? | An allowed action can still be harmful. | The toolsets you register, `allowed_methods` on `HookToolset`,<br/>`allowed_tables` on `SQLToolset`. |
| Restricted interpreter | What can generated glue execute directly? | Tools it calls keep their full authority. | [Code mode](../code_mode.html.md#code-mode). |
| Process, container or sandbox isolation | Which filesystem, processes and host resources can code reach? | A credential injected into the sandbox is readable inside it. | `SandboxToolset`; for the whole task, `KubernetesExecutor` from the<br/>`cncf.kubernetes` provider. |
| Identity and entitlement | Which data and operations may this workload use? | Hiding a password does not remove the power to use it. | Least-privilege roles on the connections you pass. Nothing in this<br/>provider enforces them. |
| Network policy | Which destinations can each component contact? | A sandbox's egress policy does not govern worker-side tools or model<br/>requests. | `SandboxSpec` network fields, for the sandbox only. |
| Approval | Which effects need sign-off before they happen? | Reviewing the final answer does not undo writes made during the run. | Keep writes out of the agent and gate the task that makes them.<br/>`AgentOperator` refuses `enable_hitl_review` beside a<br/>`SandboxToolset` that provisions its own sandbox; see<br/>[Lifecycle](configuration.html.md#sandbox-lifecycle). |
| Deadlines, resource limits, cleanup | What bounds runaway work and orphaned resources? | A resource request or a cost report is not an enforced ceiling. | Command timeouts, `sandbox_timeout`, `usage_limits`. |
| Audit | Can you establish what happened afterwards? | A record does not prevent the action. | [ToolLoggingCapability](../toolsets/logging.html.md) and<br/>[tracing](../observability.html.md). |

A sandbox with no egress can still leak data. A secret printed inside comes back
through the tool result to the worker and the model's context, and from there it
can reach the agent's output, its message history and any traces you record.
Keeping a credential out of the prompt does not limit its use either. A
`SQLToolset` never shows the model its password, yet every query the toolset lets
through runs with the connection's grants. Its read-only default and
`allowed_tables` narrow what reaches the database; the connection's role sets the
limit.
[Defense layers](../agent_security.html.md#toolset-defense-layers) covers the same controls toolset by toolset.

What the sandbox does contain, verified against a live worker environment carrying
sentinel credentials: nothing Airflow-shaped reaches it. No connection, variable,
Fernet key or cloud credential appeared in the guest's environment, in any process
environment or on its filesystem, and the provisioning token is not usable from
inside even when the vendor's API is on the egress allowlist. Sandboxes cannot reach each
other, so two sandboxes on one agent are isolated from one another as well as from
the worker.

<a id="sandbox-boundaries"></a>

## Choosing the boundary

"Sandboxed" means different things at different layers, and picking the wrong
layer leaves you with less protection than you think. From smallest to largest:

| Boundary | What moves inside it | What that protects you from |
|---|---|---|
| **A tool call** | What `run_command` and the file tools do. **This toolset.** | Model-written code damaging the worker host, reading its files, or<br/>reaching the network from it. |
| **The glue between tools** | Generated orchestration code, via [code mode](../code_mode.html.md#code-mode) and the<br/>Monty interpreter. | Generated code touching anything other than the tools you registered.<br/>Monty runs it in a worker subprocess on the worker host, a language-level<br/>sandbox rather than an OS one, and every tool it calls executes in the<br/>task process with the task's authority. |
| **The agent process** | The whole agent loop, its LLM credentials and its message history. | The agent's own credentials leaking, and any *other* toolset on the same<br/>agent. Not available today. |
| **The whole task** | The complete Airflow task, supervisor included, as<br/>`KubernetesExecutor` does. | Everything outside the task. Not the task from its own code: the<br/>agent and what it runs are both inside this boundary. |

`SandboxToolset` is the first row. Boundary size is not a security level on its
own: the image, the credentials you inject, the network policy and the resource
limits decide the actual isolation. Choose the smallest boundary that fits, then
configure it. Two needs are not a boundary at all. A large file for a downstream task
leaves through `exports` or through a task that owns the sandbox
([Get a file out](configuration.html.md#sandbox-results)). Keeping Airflow's own credentials away from the agent is done
by scoping the connections the task can see and the toolsets the agent gets
([Security boundary](#sandbox-security)).

### Why not `KubernetesPodOperator` or the `KubernetesExecutor`?

Because they answer a different question. Both isolate a task from the rest of
your platform. Neither puts a boundary between an agent and the code that agent
writes.

Run an `AgentOperator` under the `KubernetesExecutor` and the whole task,
agent loop included, gets its own pod. Model-written code still executes inside
that pod, with its service account, its mounted secrets, its connections and its
network position. From the pod's point of view that code is the task.

`KubernetesPodOperator` does contain the work, and its image, command, arguments
and environment are all templated, so it can launch a different payload per run,
and that payload can be a complete agent. The difference is what each one is. The
pod is the environment that hosts the workload, and everything inside it runs with
the pod's authority. `SandboxToolset` is a separate workspace that an
already-running workload reaches into repeatedly, with less authority than the
workload itself. Expressing the workspace as a pod means one pod per turn, with
scheduling latency and a lost filesystem between each, or letting the model run
whatever it wants inside the pod that also holds your credentials.

|  | `KubernetesExecutor` / `KubernetesPodOperator` | `SandboxToolset` |
|---|---|---|
| Protects | The cluster, from the task | The task and its credentials, from the model's output |
| Boundary sits | Around the whole task, agent included | Between the agent and the code it writes |
| What runs inside is decided | Before the process starts | By the model, mid-run |
| Credentials inside | The task's own: service account, secrets, connections | Only what `SandboxSpec.env` names, which is nothing by default |

Running an agent in a pod *and* giving it a sandbox is the setup a Kubernetes
deployment usually wants, with Modal, OpenSandbox, Boat or Islo as the backend.
