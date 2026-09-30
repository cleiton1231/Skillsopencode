---
name: dispatching-parallel-agents
description: "Load when 3+ test files or subsystems fail independently with no shared state and sequential fixing would be slow. Dispatches one subagent (subagent tool, agent general) per independent problem, in parallel."
---

# Dispatching Parallel Agents

Using skill dispatching-parallel-agents: one agent per independent problem, in parallel.

**Poor fit for most small-repo work:** only use when failures are truly
independent (different files, different root causes, no shared state) and
there are 3+ of them. One or two related failures — fix inline yourself.

## Steps

1. **Group failures into independent domains.** Fixing one must not affect the others.
2. **Write one focused prompt per domain**, containing:
   - Scope: one test file or subsystem
   - Goal: make these tests pass
   - Constraints: do not change other code
   - Expected return: summary of root cause and what was fixed
   - Context: paste the actual error messages and test names
3. **Dispatch all agents (tool `subagent`, agent type `general`) in ONE response** — same-response dispatches run in parallel.
4. **Integrate:** read each summary, check for conflicts, run the full test suite, spot-check the diff.

## Prompt rules

- ❌ "Fix all the tests" → agent gets lost. ✅ "Fix tool-abort.test.ts" → focused.
- ❌ No context → "fix the race condition" means nothing. ✅ Paste errors and test names.
- ❌ No constraints → agent refactors everything. ✅ "Tests only, do not change production code."
- ❌ Vague output → ✅ "Return: root cause + changes summary."

## Do not use when

- Failures are related (fixing one may fix the rest)
- Full-system understanding is required
- Agents would edit the same files

## After agents return

Verify with verification-before-completion: full suite output, then review
the diffs yourself — agents can make systematic errors.
