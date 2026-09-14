---
name: finishing-a-development-branch
description: "Load when implementation is done and tests pass, and the branch must be integrated (merge, PR, keep, or explicit discard). Verifies the suite, asks the user, executes the choice with safe cleanup."
---

# Finishing a Development Branch

Using skill finishing-a-development-branch: verify → ask → execute → clean up.

## Steps

1. **Verify tests** — run the full suite. Failures → report and stop; the menu comes after a green suite.
2. **Detect environment**
   ```bash
   GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
   GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
   WORKTREE_PATH=$(git rev-parse --show-toplevel)
   ```
   Same path → normal repo, no worktree cleanup. Different paths → worktree; cleanup applies later.
3. **Determine the base branch** — from the plan, the conversation, or the upstream. Unknown → ask: "This branch split from <guess> — correct?" Merging into the wrong base is expensive to undo.
4. **Present the menu exactly, then WAIT**
   ```
   1. Merge back to <base> locally
   2. Push and create a PR
   3. Keep the branch as-is
   ```
   Discard only on the user explicitly asking to throw the work away; require the typed word `discard` as confirmation.
5. **Execute the choice**
   - Merge: checkout base → merge → run tests on the merged result. Failing merged result → stop, leave everything in place (recoverable — nothing pushed). Green → remove the worktree (step 2 values; `git worktree remove`, `git worktree prune`), then `git branch -d`.
   - PR: `git push -u origin <branch>`, then create the PR with the forge's tooling and report the URL. KEEP the worktree — PR feedback iterates there.
   - Keep: report branch and worktree path. Done.
   - Discard (explicit request + `discard` typed): remove worktree, `git branch -D`.
6. **Worktree removal refused** ("contains modified or untracked files") → never `--force` on your own initiative. Show `git status --porcelain -uall` from inside it and ask: commit them, move them to the main root, or delete.

## Rationalizations

| Excuse | Reality |
|--------|---------|
| "Tests passed earlier this session" | Run the suite on the tree about to be integrated. |
| "They obviously want it merged" | Integration is the user's decision. Present and wait. |
| "That stale worktree looks cleanable too" | Only worktrees under `.worktrees/`/`worktrees/` are ours; leave the rest. |
| "Removal refused — force it" | Refusal means files exist only there; `--force` destroys them. Ask. |
| "The base is obviously main" | Confirm the fork point or ask. |
