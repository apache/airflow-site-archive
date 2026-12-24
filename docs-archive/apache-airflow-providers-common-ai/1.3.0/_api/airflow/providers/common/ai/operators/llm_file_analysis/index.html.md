# airflow.providers.common.ai.operators.llm_file_analysis

Operator for analyzing files with LLMs.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.operators.llm_file_analysis.LLMFileAnalysisOperator(\*, file_path, file_conn_id=None, multi_modal=False, max_files=20, max_file_size_bytes=5 \* 1024 \* 1024, max_total_size_bytes=20 \* 1024 \* 1024, max_text_chars=100000, sample_rows=10, \*\*kwargs)

Bases: [`airflow.providers.common.ai.operators.llm.LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator)

Analyze files from object storage or local storage using a single LLM call.

The operator resolves `file_path` via
[`ObjectStoragePath`](https://airflow.apache.org/docs/task-sdk/stable/api.html#airflow.sdk.ObjectStoragePath), normalizes
supported formats into text context, and optionally attaches images/PDFs as
multimodal inputs when `multi_modal=True`.

* **Parameters:**
  * **prompt** -- The analysis prompt for the LLM.
  * **llm_conn_id** -- Connection ID for the LLM provider.
  * **model_id** -- Model identifier (e.g. `"openai:gpt-6.1-sol"`).
    Overrides the model stored in the connection's extra field.
  * **fallback_conn_ids** -- Connection IDs to fail over to, in order, when
    the primary provider is unavailable. Overrides the `fallback_conn_ids`
    set in the connection's extra field. `None` (default) reads the
    connection's own extra field; an explicit `[]` disables a chain
    configured there. See
    [`PydanticAIHook`](../../hooks/pydantic_ai/index.html.md#airflow.providers.common.ai.hooks.pydantic_ai.PydanticAIHook)
    for how blank entries in the list are dropped.
  * **system_prompt** -- Additional instructions appended to the built-in
    file-analysis system prompt.
  * **model_settings** -- Pydantic AI `ModelSettings` for the model call, such as
    `temperature` or `max_tokens`. See [`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).
  * **output_retries** -- How many times the model is asked again when its output
    fails validation. See [`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).
  * **file_path** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- File or prefix to analyze.
  * **file_conn_id** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- Optional connection ID for the storage backend.
    Overrides a connection embedded in `file_path`.
  * **multi_modal** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Allow PNG/JPG/PDF inputs as binary attachments.
    Default `False`.
  * **max_files** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Maximum number of files to include from a prefix.
    Excess files are omitted and noted in the prompt. Default `20`.
  * **max_file_size_bytes** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Maximum size of any single input file.
    Default `5 MiB`.
  * **max_total_size_bytes** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Maximum cumulative size across all resolved
    files. Default `20 MiB`.
  * **max_text_chars** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Maximum normalized text context passed to the LLM
    after sampling/truncation. Default `100000`.
  * **sample_rows** ([*int*](https://docs.python.org/3/builtins/functions.html#int)) -- Maximum number of sampled rows or records included for
    CSV, Parquet, and Avro inputs. This limits structural preview depth,
    while `max_file_size_bytes` and `max_total_size_bytes` limit bytes
    read from storage and `max_text_chars` limits the final prompt text
    budget. Default `10`.

`usage_limits` is inherited from
[`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator).

Human-in-the-Loop approval parameters are inherited from
[`LLMOperator`](../llm/index.html.md#airflow.providers.common.ai.operators.llm.LLMOperator)
(`require_approval`, `approval_timeout`, `on_approval_timeout`,
`allow_modifications`, `approval_notifiers`, `approval_assigned_users`,
`fail_on_reject`, `ignore_downstream_trigger_rules`).
The task pauses after the file analysis and only returns the result once a
reviewer approves.

#### template_fields *: [collections.abc.Sequence](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= ('prompt', 'llm_conn_id', 'model_id', 'fallback_conn_ids', 'system_prompt', 'model_settings',...*

#### supports_decision_policy *: ClassVar[[bool](https://docs.python.org/3/builtins/functions.html#bool)]* *= False*

#### file_path

#### file_conn_id *= None*

#### multi_modal *= False*

#### max_files *= 20*

#### max_file_size_bytes *= 5242880*

#### max_total_size_bytes *= 20971520*

#### max_text_chars *= 100000*

#### sample_rows *= 10*

#### build_agent()

Build the agent this task runs, with the file analysis system prompt.

#### execute(context)

Derive when creating an operator.

The main method to execute the task. Context is the same dictionary used
as when rendering jinja templates.

Refer to get_template_context for more context.
