# airflow.providers.common.ai.utils.logging

Logging utilities for pydantic-ai agent runs.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.utils.logging.log_run_summary(logger, result, \*, usage=None)

Log model name, token usage, and tool call sequence from an agent run.

* **Parameters:**
  **usage** (*pydantic_ai.usage.RunUsage* *|* *None*) -- Usage to log instead of `result.usage` -- e.g. this attempt's delta
  when `result.usage` would report the cross-attempt cumulative total instead.

### airflow.providers.common.ai.utils.logging.log_run_usage(logger, usage, \*, outcome)

Log token usage/cost for a run that never produced an `AgentRunResult` (the failure path).

### airflow.providers.common.ai.utils.logging.MODEL_NAME_XCOM_KEY *= '_\_AIRFLOW_\_COMMON_AI_MODEL_NAME_\_'*

### airflow.providers.common.ai.utils.logging.SKILLS_XCOM_KEY *= '_\_AIRFLOW_\_COMMON_AI_SKILLS_\_'*

### airflow.providers.common.ai.utils.logging.format_usage_for_xcom(usage)

Build the XCom `usage` payload -- shared by the success and failure paths.
