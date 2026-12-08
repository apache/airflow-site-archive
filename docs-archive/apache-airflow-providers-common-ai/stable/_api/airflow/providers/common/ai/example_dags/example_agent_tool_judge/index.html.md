# airflow.providers.common.ai.example_dags.example_agent_tool_judge

Example Dag: a decision model decides the agent's refunds, and a person decides the ones it is unsure of.

Prerequisites: Airflow 3.3 or later, `pydantic-ai-slim` 2.46.0 or later, a
`pydanticai_default` connection for the agent's text model, and a `decision_default`
connection whose model is a decision model, such as TypeSafe Jev: `password=<API key>`,
`extra='{"model": "typesafe:jev-1.13.0"}'`, and the provider's `typesafe` extra.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_agent_tool_judge.log

### airflow.providers.common.ai.example_dags.example_agent_tool_judge.ORDERS

### airflow.providers.common.ai.example_dags.example_agent_tool_judge.lookup_order(order_id)

Look up an order.

### airflow.providers.common.ai.example_dags.example_agent_tool_judge.refund_order(order_id, amount, reason)

Refund an order. Irreversible: the money leaves the account.

### airflow.providers.common.ai.example_dags.example_agent_tool_judge.within_order_total(ctx, order_id, amount, reason)

A rule, not a judgment: a refund it refuses never reaches the model or a person.

### airflow.providers.common.ai.example_dags.example_agent_tool_judge.shop

### airflow.providers.common.ai.example_dags.example_agent_tool_judge.TOOL_DESCRIPTIONS

### *class* airflow.providers.common.ai.example_dags.example_agent_tool_judge.Verdict

Bases: `pydantic_ai.UseEnumMemberDocstrings`, [`str`](https://docs.python.org/3/builtins/stdtypes.html#str), [`enum.Enum`](https://docs.python.org/3/library/enum.html#enum.Enum)

Whether a proposed tool call may run without a person checking it first.

#### allow *= 'allow'*

The call does what the request asks, on the right record, at a size the request supports.

#### review *= 'review'*

The call may be right, but a person should check it: an unusual amount, an irreversible step the request does not clearly ask for, or context that is missing.

#### deny *= 'deny'*

The call does not match the request: the wrong record, an amount far beyond what was asked, or an action nobody asked for.

### airflow.providers.common.ai.example_dags.example_agent_tool_judge.MIN_CONFIDENCE *= 0.7*

### airflow.providers.common.ai.example_dags.example_agent_tool_judge.customer_request(ctx)

The request the agent is working on. A run resumed after a pause has no prompt, only history.

### airflow.providers.common.ai.example_dags.example_agent_tool_judge.refused_earlier(ctx, tool_name)

Whether a person or the model refused a call to this tool earlier in the run.

### *async* airflow.providers.common.ai.example_dags.example_agent_tool_judge.judge_tool_calls(ctx, requests)

Approve or deny the calls the decision model is sure about; leave the rest for a person.

### airflow.providers.common.ai.example_dags.example_agent_tool_judge.example_agent_tool_judge()
