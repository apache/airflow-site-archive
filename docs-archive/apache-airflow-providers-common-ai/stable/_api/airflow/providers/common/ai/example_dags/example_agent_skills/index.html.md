# airflow.providers.common.ai.example_dags.example_agent_skills

Example DAGs demonstrating Agent Skills with `AgentOperator`.

[Agent Skills](https://agentskills.io) are `SKILL.md` bundles the model
discovers and loads on demand (progressive disclosure). They are passed to the
agent as an `AgentSkills` capability in the operator's `capabilities=` list. Skill
sources are resolved when the task runs, on the worker (not while the DAG
processor parses the file), so a Git token resolved from an Airflow connection
is never baked into the serialized DAG.

These DAGs need the optional `skills` extra:

```default
pip install "apache-airflow-providers-common-ai[skills]"
```

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.example_agent_skills.SQLToolset *= None*

### airflow.providers.common.ai.example_dags.example_agent_skills.SKILLS_DIR

### airflow.providers.common.ai.example_dags.example_agent_skills.example_agent_skills_local()

### airflow.providers.common.ai.example_dags.example_agent_skills.example_agent_skills_git()

### airflow.providers.common.ai.example_dags.example_agent_skills.example_agent_skills_restricted()
