# airflow.providers.common.ai.decorators.agent

TaskFlow decorator for agentic LLM workflows.

The user writes a function that **returns the prompt string**. The decorator
handles hook creation, agent configuration with toolsets, multi-turn reasoning,
and output serialization.

## Functions

## Module Contents

### airflow.providers.common.ai.decorators.agent.agent_task(python_callable=None, \*\*kwargs)

Wrap a function that returns a prompt into an agentic LLM task.

The function body constructs the prompt (can use Airflow context, XCom, etc.).
The decorator handles hook creation, agent configuration with toolsets,
multi-turn reasoning, and output serialization.

Usage:

```default
@task.agent(
    llm_conn_id="pydanticai_default",
    system_prompt="You are a data analyst.",
    toolsets=[SQLToolset(db_conn_id="postgres_default")],
)
def analyze(question: str):
    return "Answer: {{ question }}"
```

* **Parameters:**
  **python_callable** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *|* *None*) -- Function to decorate.
