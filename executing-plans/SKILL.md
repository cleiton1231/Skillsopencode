---
name: executing-plans
description: "Load when there is a written implementation plan to execute task by task in this session. Reviews the plan, executes task by task with verification, stops when blocked instead of guessing."
---

# Executing Plans

Using skill executing-plans: load the plan, review, execute, report.

## Steps

1. **Load and review the plan**
   - Read the plan file.
   - Review critically: raise questions or concerns with the user BEFORE starting.
   - Create a todo per plan task.
2. **Execute each task in order**
   - Mark in_progress → follow each step exactly → run the specified verifications → mark completed.
   - Reference other skills when the plan names them (e.g. TDD steps).
3. **Finish**
   - All tasks complete and verified → use the finishing-a-development-branch skill to integrate.

## When to stop and ask

- Blocker: missing dependency, failing test, unclear instruction.
- Plan has critical gaps preventing a start.
- Verification fails repeatedly.
**Ask rather than guess.** Return to review if the user revises the plan.

## Rules

- Follow plan steps exactly; don't skip verifications.
- Never start implementation on main/master without explicit user consent.
- Small repo? Execute inline in this session; skip subagent orchestration unless the plan or user asks for it.
