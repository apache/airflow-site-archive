# airflow.providers.common.ai.decorators.llm_branch

TaskFlow decorator for LLM-driven branching.

The user writes a function that **returns the prompt string**. The decorator
discovers downstream tasks from the DAG topology and asks the LLM to choose
which branch(es) to execute using pydantic-ai structured output.

## Functions

## Module Contents

### airflow.providers.common.ai.decorators.llm_branch.llm_branch_task(python_callable=None, \*\*kwargs)

Wrap a function that returns a prompt into an LLM-driven branching task.

The function body constructs the prompt. The decorator discovers downstream
tasks from the DAG topology and asks the LLM to choose which branch(es)
to execute.

Usage:

```default
@task.llm_branch(
    llm_conn_id="openai_default",
    system_prompt="Route support tickets to the right team.",
)
def route_ticket(message: str):
    return "Route this ticket: {{ message }}"
```

With multiple branches:

```default
@task.llm_branch(
    llm_conn_id="openai_default",
    system_prompt="Select all applicable categories.",
    allow_multiple_branches=True,
)
def classify(text: str):
    return "Classify this text: {{ text }}"
```

* **Parameters:**
  **python_callable** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *|* *None*) -- Function to decorate.
