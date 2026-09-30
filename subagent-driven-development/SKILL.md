---
name: subagent-driven-development
description: "Load when executing a multi-task plan where tasks are mostly independent and per-task review is wanted. One implementer subagent per task (subagent tool) plus a task review after each. Skip for small plans — executing-plans is simpler."
---

# Subagent-Driven Development

Using skill subagent-driven-development: one fresh implementer per task, review after each.

**One line of caution:** for small personal repos, executing-plans inline is
usually better — this orchestration pays off only when tasks are independent
and the plan is long.

## Steps

1. **Setup**
   - Isolated workspace via using-git-worktrees (never main/master without user consent).
   - Ledger file: `<repo>/.superpowers/sdd/<plan-name>/progress.md`, first line `# SDD ledger — plan: <plan path>`. Tasks with `Task <N>: complete` are DONE — never re-dispatch. After context compaction, trust the ledger and `git log` over memory.
   - Read the plan once; note Global Constraints; one todo per task.
2. **Per task: dispatch the implementer** (tool `subagent`, agent `general`)
   - Record BASE = `git rev-parse HEAD` first.
   - Extract the task's full text to a brief file; dispatch references the brief path as requirements ("use values verbatim") plus: where the task fits, interfaces from earlier tasks, resolution of ambiguities, report-file path.
   - The implementer never dispatches its own subagents. Never run two implementers in parallel.
   - Implementer writes the full report to `<ledger>/task-N-report.md`; returns only status, commits, one-line test summary, concerns.
3. **Handle the report**
   - DONE → generate a review package: `git log --oneline BASE..HEAD; git diff --stat; git diff -U10 BASE..HEAD` redirected to a file, then dispatch the task reviewer.
   - DONE_WITH_CONCERNS → read concerns; address correctness/scope before review.
   - NEEDS_CONTEXT / BLOCKED → fix the cause (more context, stronger model, split task, or rule on a wrong plan); never retry unchanged.
4. **Task review (both verdicts required — never skip)**
   - Reviewer gets: brief file, report file, diff file, Global Constraints verbatim.
   - Verdicts required: spec compliance (✅/❌ per requirement) AND task quality.
   - Never instruct the reviewer to ignore a finding; adjudicate in the loop instead. Resolve "⚠️ not verifiable from diff" items yourself.
5. **Fix loop (max 5 rounds)**
   - Round = one fix dispatch + one scoped re-review of only the fix diff (`FIX_BASE..HEAD`).
   - Rounds 1–3: resume/re-dispatch the original implementer with findings verbatim. Rounds 4–5: fresh implementer, more capable model.
   - Minor findings → ledger as deferred; they never extend the loop.
   - After round 5 still open → adjudicate each finding yourself (reviewer wrong / real-but-deferred / real-and-blocking) and record a ledger ruling. Silent discards are forbidden.
6. **Complete:** ledger line `Task <N>: complete (commits <b>..<h>, review clean)`, mark todo, next task.
7. **Final review:** whole-branch diff package, most capable model, ONE fix dispatch for all findings, one scoped re-review. Then use finishing-a-development-branch. Report every ledger ruling to the user before cleanup.
