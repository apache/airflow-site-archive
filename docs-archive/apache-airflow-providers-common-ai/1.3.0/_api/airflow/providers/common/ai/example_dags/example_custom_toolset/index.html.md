# airflow.providers.common.ai.example_dags.example_custom_toolset

Example Dag: a toolset of your own, written by subclassing `AirflowToolset`.

## Attributes

## Classes

## Functions

## Module Contents

### *class* airflow.providers.common.ai.example_dags.example_custom_toolset.PackageArgs

Bases: `TypedDict`

The arguments of get_package.

#### name *: Annotated[[str](https://docs.python.org/3/builtins/stdtypes.html#str), Field(description='The distribution name, such as apache-airflow.', pattern='^[A-Za-z0-9]([A-Za-z0-9._-]\*[A-Za-z0-9])?$')]*

### *class* airflow.providers.common.ai.example_dags.example_custom_toolset.ReleaseArgs

Bases: [`PackageArgs`](#airflow.providers.common.ai.example_dags.example_custom_toolset.PackageArgs)

The arguments of get_release.

#### version *: Annotated[[str](https://docs.python.org/3/builtins/stdtypes.html#str), Field(description='An exact version, such as 3.1.0.', pattern='^[A-Za-z0-9][A-Za-z0-9.!+_-]\*$')]*

### airflow.providers.common.ai.example_dags.example_custom_toolset.TOOLS *: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), pydantic.TypeAdapter[Any]]]*

### *class* airflow.providers.common.ai.example_dags.example_custom_toolset.PyPIToolset(http_conn_id='pypi')

Bases: [`airflow.providers.common.ai.utils.toolset_base.AirflowToolset`](../../utils/toolset_base/index.html.md#airflow.providers.common.ai.utils.toolset_base.AirflowToolset)

Look packages up on PyPI, or a mirror of its JSON API, through an HTTP connection.

#### agent_template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('http_conn_id',)*

#### http_conn_id *= 'pypi'*

#### *property* id *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

An ID for the toolset that is unique among all toolsets registered with the same agent.

If you're implementing a concrete implementation that users can instantiate more than once, you should let them optionally pass a custom ID to the constructor and return that here.

A toolset needs to have an ID in order to be used in a durable execution environment like Temporal, in which case the ID will be used to identify the toolset's activities within the workflow.

IDs wrapped in angle brackets ('<agent>' for an agent's own function toolset, '<output>' for
its output tools) name a role the framework fills on the user's behalf rather than a registered
toolset. Don't return one from your own toolset.

#### *async* get_tools(ctx)

The tools that are available in this toolset.

#### *async* execute_tool(name, tool_args, \*, ctx, tool)

Run tool `name` with validated `tool_args` and return its result unmasked.

This is the method a subclass implements; `call_tool()` runs it and masks what it
returns. `ctx` and `tool` are keyword-only so that arguments can be added here later
without breaking subclasses.

### airflow.providers.common.ai.example_dags.example_custom_toolset.example_custom_toolset()
