---
name: using-skills
description: "Load at the start of any non-trivial task (new feature, bug fix, plan, review, integration) to pick the matching installed skill before starting work, instead of improvising a workflow."
---

# Using Skills

Using skill using-skills: route the task through the installed skills.

**Announce:** "Using skill using-skills."

## Steps

1. Check the task against the table below and load the matching skill
   BEFORE starting the work.

| Task phase | Skill |
|---|---|
| New feature or behavior change, design decision first | brainstorming |
| Spec or multi-step requirement → plan document | writing-plans |
| Executing a written plan in this session | executing-plans |
| Executing a plan via one subagent per task | subagent-driven-development |
| 3+ independent failures or parallelizable work | dispatching-parallel-agents |
| Implementing a feature or bug fix (code changes) | test-driven-development |
| A bug appeared and a fix is about to be attempted | systematic-debugging |
| Feature done, diff needs a review pass | requesting-code-review |
| Review feedback arrived and is about to be implemented | receiving-code-review |
| About to claim done, commit, or open a PR | verification-before-completion |
| Work must not disturb the current checkout | using-git-worktrees |
| Branch done and ready to integrate | finishing-a-development-branch |
| Creating or editing a skill | writing-skills |

2. No row matches the task → proceed normally. Do not force-fit a skill.
3. Two rows match → the earlier task phase wins (plan before execute,
   debug before fix).
4. A phase change mid-task (e.g. from planning to executing, from coding
   to reviewing) → re-check this table at the boundary.

## Rules

- Load the skill before the work, not after.
- One routing decision per phase; do not re-route for every message.
- Follow the loaded skill's steps as written; it overrides improvisation.
- Never mention or load a skill that is not in the table.
