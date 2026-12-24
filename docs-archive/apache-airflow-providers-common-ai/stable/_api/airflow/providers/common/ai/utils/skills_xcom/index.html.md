# airflow.providers.common.ai.utils.skills_xcom

The skills XCom that `AgentSkills` and `AgentSkillsToolset` both publish for the AI Model tab.

## Attributes

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.utils.skills_xcom.log

### *class* airflow.providers.common.ai.utils.skills_xcom.OfferedSkill

Bases: `NamedTuple`

A skill an agent was offered: its name, its description, and the directory it was read from.

#### name *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### description *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### directory *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

### airflow.providers.common.ai.utils.skills_xcom.describe_skill_source(skill_dir, locations)

Name where a discovered skill came from: its local path, or its repository, path and commit.

### airflow.providers.common.ai.utils.skills_xcom.iter_successful_calls(messages)

Yield each tool call that completed successfully, with the message that holds its return.

A call approved after a pause was made in the paused run, so calls are matched to returns across
the whole transcript. A denied, failed or interrupted call never ran its tool to completion, and a
call with no return yet is not yielded.

### airflow.providers.common.ai.utils.skills_xcom.count_skill_calls(messages, run_id, attribute)

Count, per skill, the skill-tool calls that succeeded in the agent run `run_id`.

`attribute` names the skill a call belongs to and the tool it is counted under, or returns `None`
for a call that is not a skill call. Only this run's returns are counted.

### airflow.providers.common.ai.utils.skills_xcom.publish_skills_xcom(\*, run_id, messages, attribute, list_offered, locations)

Publish the skills offered to the agent and the skill tools it called, for the AI Model tab.
