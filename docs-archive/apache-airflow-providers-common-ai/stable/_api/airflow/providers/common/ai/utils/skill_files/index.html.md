# airflow.providers.common.ai.utils.skill_files

File tools for [`AgentSkills`](../../skills/index.html.md#airflow.providers.common.ai.skills.AgentSkills).

`read_skill_resource` reads a file bundled with a skill and `run_skill_script` runs one of its
scripts on the worker. Both resolve the skill through the run's own table of skill directories,
so one toolset instance, built once with a stable id, serves every run.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.utils.skill_files.TOOLSET_ID *= 'agent_skills'*

### airflow.providers.common.ai.utils.skill_files.DEFAULT_RESOURCE_EXCLUDES *= ('_\_pycache_\_', '\*.pyc', '\*.pyo', '.DS_Store', '.git')*

### airflow.providers.common.ai.utils.skill_files.get_loaded_skill_name(call)

Return the skill a `load_skill` call names, whether or not it succeeded, or `None` for any other call.

Any tool with this exact name counts; pydantic-ai refuses a second tool with the same name, so it can
only be another toolset's `load_skill` when the harness offers none.

### airflow.providers.common.ai.utils.skill_files.build_skill_files_toolset(\*, runs, loaded, resources, scripts, exclude_resources, inherit_env, max_retries)

Build the toolset serving *runs*, or `None` when both tools are switched off.

Build it once and keep it: durable execution identifies a toolset by its id, and a run finds its
skill directories in *runs* by `ctx.run_id`.
