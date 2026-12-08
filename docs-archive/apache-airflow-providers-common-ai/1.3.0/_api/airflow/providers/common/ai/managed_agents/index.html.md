# airflow.providers.common.ai.managed_agents

The vendor-neutral contract for managed agents, and the consumers written once over it.

Vendor providers import [`base`](base/index.html.md#module-airflow.providers.common.ai.managed_agents.base); it pulls
in nothing from pydantic-ai. The toolset that presents a managed agent to a calling model lives
in [`airflow.providers.common.ai.toolsets.managed_agent`](../toolsets/managed_agent/index.html.md#module-airflow.providers.common.ai.toolsets.managed_agent).

## Submodules

* [airflow.providers.common.ai.managed_agents.base](base/index.html.md)
* [airflow.providers.common.ai.managed_agents.failover](failover/index.html.md)
