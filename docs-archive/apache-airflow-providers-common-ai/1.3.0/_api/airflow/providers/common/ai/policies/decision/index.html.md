# airflow.providers.common.ai.policies.decision

The decision policy an LLM operator applies to the model's answer, and the branch options it chooses from.

`DecisionPolicy` says when the operator may act on the answer by itself and what happens when it
may not. `BranchOption` describes one branch of [`LLMBranchOperator`](../../operators/llm_branch/index.html.md#airflow.providers.common.ai.operators.llm_branch.LLMBranchOperator)
and lets it demand a different confidence than the policy's. Both are plain configuration: the operator
keeps them as attributes and builds the model-facing types at run time.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.policies.decision.UncertainAction

### airflow.providers.common.ai.policies.decision.UNCERTAIN_ACTIONS *: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[UncertainAction](#airflow.providers.common.ai.policies.decision.UncertainAction), ...]* *= ('review', 'fail')*

### airflow.providers.common.ai.policies.decision.check_bar(value, label)

Validate one confidence bar: a number from 0 to 1, returned as a float.

### *class* airflow.providers.common.ai.policies.decision.DecisionPolicy

When an LLM operator may act on the model's answer by itself, and what happens when it may not.

> **Note:**
> 
> Experimental: this can change or be removed in a minor release of this provider.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

* **Parameters:**
  * **min_confidence** -- The confidence, from 0 to 1, the answer needs for the operator to act
    without a person. `None` (default) is no gate: the operator behaves as it always has.
    Confidence comes from models that report one, such as a decision model, in
    `provider_details`. A model that reports none counts as under the bar, so swapping
    the connection to a text model does not silently switch off a control the author set.
  * **on_uncertain** -- What happens under the bar. `"review"` (default) sends the answer to
    human review through the same approval flow as `require_approval`, which needs Airflow
    3.1+; `"fail"` fails the task with
    [`LowConfidenceError`](../../exceptions/index.html.md#airflow.providers.common.ai.exceptions.LowConfidenceError). Inert without
    `min_confidence`. `require_approval=True` on the operator always wins and asks a
    person whatever the confidence.

#### min_confidence *: [float](https://docs.python.org/3/builtins/functions.html#float) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### on_uncertain *: [UncertainAction](#airflow.providers.common.ai.policies.decision.UncertainAction)* *= 'review'*

#### \_\_post_init_\_()

#### *property* gates *: [bool](https://docs.python.org/3/builtins/functions.html#bool)*

Whether a bar is set at all.

#### *property* reviews *: [bool](https://docs.python.org/3/builtins/functions.html#bool)*

Whether an uncertain answer opens a human review (as opposed to failing the task).

### *class* airflow.providers.common.ai.policies.decision.BranchOption

One branch the model may pick: what choosing it means, and the confidence it needs.

> **Note:**
> 
> Experimental: `min_confidence` can change or be removed in a minor release of this
> provider. `description` is stable.
> See [Stable and experimental features](../../../../../../../stability.html.md#howto-stability).

The value of [`LLMBranchOperator`](../../operators/llm_branch/index.html.md#airflow.providers.common.ai.operators.llm_branch.LLMBranchOperator)'s
`branches` mapping, keyed by downstream task ID. A bare string in that mapping is shorthand
for `BranchOption(description=...)`.

* **Parameters:**
  * **description** -- What selecting this branch means: its scope and its boundary cases. Sent
    to the model in the output schema next to the option, so the model reads the option
    together with its meaning rather than guessing from the task ID. Supports Jinja
    templating. `None` presents the branch by its task ID alone.
  * **min_confidence** -- A bar for this branch that differs from the [`DecisionPolicy`](#airflow.providers.common.ai.policies.decision.DecisionPolicy)'s,
    so a branch whose wrong pick costs more can demand more certainty. Needs a policy bar to
    differ from; `None` inherits it.

#### description *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### min_confidence *: [float](https://docs.python.org/3/builtins/functions.html#float) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### template_fields *: ClassVar[[collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]]* *= ('description',)*

#### \_\_post_init_\_()
