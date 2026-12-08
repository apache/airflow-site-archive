# airflow.providers.common.ai.mixins.usage_budget

## Classes

## Module Contents

### *class* airflow.providers.common.ai.mixins.usage_budget.UsageBudgetHostProtocol

Bases: `Protocol`

Protocol for the operator attributes and methods [`UsageBudgetMixin`](#airflow.providers.common.ai.mixins.usage_budget.UsageBudgetMixin) relies on.

#### log *: [logging.Logger](https://docs.python.org/3/library/logging.html#logging.Logger)*

#### usage_limits *: pydantic_ai.usage.UsageLimits | [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), Any] | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### run_agent_sync(agent, user_prompt, \*\*run_kwargs)

### *class* airflow.providers.common.ai.mixins.usage_budget.UsageBudgetMixin

Mixin that bounds `usage_limits` across every attempt of a task instance.

On Airflow >= 3.3 with `usage_limits` set, cumulative usage is persisted in the
task state store (see [`TaskStateStoreUsageBudget`](../../utils/usage_budget/index.html.md#airflow.providers.common.ai.utils.usage_budget.TaskStateStoreUsageBudget))
so a task retry resumes from the usage earlier attempts already spent instead of starting a
fresh count.

Operators that use this mixin must provide `usage_limits`, `log` and
`run_agent_sync` (see [`CancellableAgentRunMixin`](../cancellable_run/index.html.md#airflow.providers.common.ai.mixins.cancellable_run.CancellableAgentRunMixin)).
