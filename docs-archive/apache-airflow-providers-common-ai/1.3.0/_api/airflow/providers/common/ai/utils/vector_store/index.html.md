# airflow.providers.common.ai.utils.vector_store

Open the LlamaIndex vector store that an embedding or retrieval operator is given.

## Functions

## Module Contents

### airflow.providers.common.ai.utils.vector_store.query_text_problem(value)

Say what in `value` a vector store could misread, or return `None` if nothing.

Some stores write a filter's value into their query text as it is, such as SQL built with
SQLAlchemy's `text()`, where a quote ends the value and a colon that starts a word is
read as a parameter.

### airflow.providers.common.ai.utils.vector_store.check_vector_store_factory(vector_store)

Refuse a `vector_store` that is not a function, such as a store built in the Dag file.

### airflow.providers.common.ai.utils.vector_store.open_vector_store(vector_store)

Call `vector_store` and check what it returns.

A function that returns something else, or a store that does not keep each chunk's text,
fails the task without retrying: a retry calls the same function.
