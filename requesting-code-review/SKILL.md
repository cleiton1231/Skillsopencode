---
name: requesting-code-review
description: "Load after completing a major feature or task, or before merging, to have the diff reviewed. Dispatches a reviewer subagent (subagent tool) over the commit range and acts on findings by severity."
---

# Requesting Code Review

Using skill requesting-code-review: a fresh reviewer sees the diff, not your session.

**When mandatory:** after each task in subagent-driven-development; after a
major feature; before merge to main. **When valuable:** when stuck, before
refactoring, after fixing a complex bug.

## Steps

1. **Get the range**
   ```bash
   BASE_SHA=$(git rev-parse HEAD~1)   # or the merge-base for whole-branch review
   HEAD_SHA=$(git rev-parse HEAD)
   ```
2. **Dispatch the reviewer** (tool `subagent`, agent `general`) with:
   - DESCRIPTION: one-line summary of what was built
   - REQUIREMENTS: what it should do (task or spec text)
   - BASE_SHA / HEAD_SHA
   - Method: run `git log --oneline BASE..HEAD`, `git diff --stat`, `git diff BASE..HEAD`; use `read`/`grep` for full files; do NOT modify any file.
   - Output: strengths (1 line), issues by severity (Critical / Important / Minor, with `file:line`), final verdict (proceed yes/no).
   Never hand over your session history — hand requirements, not narrative.
3. **Act on findings**
   - Critical → fix immediately. Important → fix before proceeding. Minor → note for later.
   - Reviewer wrong → push back with code/tests that prove the point; never argue valid feedback.

## Red flags

Never: skip review because "it's simple" · ignore Critical findings · proceed
with unfixed Important findings. "I'll review the diff myself" — dispatch
instead: the review burns context you need for coordination.
