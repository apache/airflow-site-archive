# airflow.providers.common.ai.decorators.llm

TaskFlow decorator for general-purpose LLM calls.

The user writes a function that **returns the prompt string**. The decorator
handles hook creation, agent configuration, and the LLM call. When
`output_type` is a Pydantic `BaseModel` subclass, the model instance is
returned to XCom unchanged so downstream tasks can type-hint it directly, except
inside a list of types (`[MyModel, int]`), where it is returned as a `dict`.
The class must be defined at module scope.

## Functions

## Module Contents

### airflow.providers.common.ai.decorators.llm.llm_task(python_callable=None, \*\*kwargs)

Wrap a function that returns a prompt into a general-purpose LLM task.

The function body constructs the prompt (can use Airflow context, XCom, etc.).
The decorator handles hook creation, agent configuration, LLM call, and output
serialization.

Usage:

```default
@task.llm(
    llm_conn_id="openai_default",
    system_prompt="Summarize concisely.",
)
def summarize(text: str):
    return "Summarize this article: {{ text }}"
```

With structured output:

```default
@task.llm(
    llm_conn_id="openai_default",
    system_prompt="Extract named entities.",
    output_type=Entities,
)
def extract(text: str):
    return "Extract entities from: {{ text }}"
```

* **Parameters:**
  **python_callable** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *|* *None*) -- Function to decorate.
