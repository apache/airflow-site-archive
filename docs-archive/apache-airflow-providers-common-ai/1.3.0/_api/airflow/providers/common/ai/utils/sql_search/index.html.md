# airflow.providers.common.ai.utils.sql_search

Table search for [`SQLToolset`](../../toolsets/sql/index.html.md#airflow.providers.common.ai.toolsets.sql.SQLToolset).

## Attributes

## Classes

## Module Contents

### airflow.providers.common.ai.utils.sql_search.TableEntry

### *class* airflow.providers.common.ai.utils.sql_search.SQLTableSearchBackend

Bases: `Protocol`

Finds tables relevant to a free-text query, for the `search_tables` tool.

The toolset filters whatever a backend returns through `allowed_tables` before the agent
sees it, so a backend that knows about more tables than the agent may use cannot widen access.
It can still waste its own `limit`, so an index built for the agent should cover only the
tables the agent may use.

#### search_tables(query, limit, \*, get_catalog)

Return up to `limit` tables, best match first.

* **Parameters:**
  * **query** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- The agent's free-text query.
  * **limit** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Maximum number of results wanted.
  * **get_catalog** ([*collections.abc.Callable*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable) *[* *[* *]* *,* [*collections.abc.Sequence*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence) *[*[*TableEntry*](#airflow.providers.common.ai.utils.sql_search.TableEntry) *]* *]*) -- Lists the tables the toolset exposes, introspected with the same
    connection the agent queries with and cached for the toolset's lifetime. Comments
    are the full text, not cut to the length the agent sees, with the secrets Airflow has
    registered already masked as `***`; the toolset cuts comments when it returns them
    to the agent. A backend with its own index (a vector store, a search service)
    ignores it.

### *class* airflow.providers.common.ai.utils.sql_search.KeywordTableSearchBackend

Default backend: case-insensitive substring match of each query word against table names (without their schema) and comments.

Query words are split on whitespace. A table's score is the number of words found in its table name
(the part after any schema) weighted at `_NAME_WEIGHT` plus the number found in its comment; tables scoring zero are
dropped, and ties are broken by name.

#### search_tables(query, limit, \*, get_catalog)
