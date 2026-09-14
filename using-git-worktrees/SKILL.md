---
name: using-git-worktrees
description: "Load before feature work that must not disturb the current checkout, or before executing a plan that will change many files. Detects existing isolation, then creates a git worktree with a clean test baseline."
---

# Using Git Worktrees

Using skill using-git-worktrees: isolate the work before changing code.

## Steps

1. **Detect existing isolation first**
   ```bash
   GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
   GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
   git rev-parse --show-superproject-working-tree 2>/dev/null   # submodule guard
   ```
   - `GIT_DIR != GIT_COMMON` and not a submodule → already in a linked worktree. Do NOT create another; report path + branch and skip to step 3.
2. **Ask consent, then create**
   - Normal repo → ask: "Set up an isolated worktree? It protects your current branch."
   - Declined → work in place, skip to step 3.
   - Accepted → use `.worktrees/` at the repo root if it exists (or `.worktrees/` as default), then:
     ```bash
     git check-ignore -q .worktrees || printf '.worktrees/\n' >> .gitignore   # must be ignored
     git worktree add ".worktrees/<branch-name>" -b <branch-name>
     ```
     Permission/sandbox error → report it and work in place instead.
3. **Setup and baseline**
   - Install deps if needed (`package.json` → `npm install`; `requirements.txt`/`pyproject.toml` → pip/poetry; `go.mod` → `go mod download`; `Cargo.toml` → `cargo build`).
   - Run the test suite. Failures → report and ask before proceeding. Passes → report: "Worktree ready at <path>, baseline green."
4. **Cleanup** is owned by finishing-a-development-branch — only remove worktrees under `.worktrees/`/`worktrees/`, never the host checkout.

## Rationalizations

| Excuse | Reality |
|--------|---------|
| "Obviously not in a worktree" | Run step 1 — detection commands settle it. |
| "Surely the dir is ignored" | Run `git check-ignore`; an unignored worktree dir commits the whole tree. |
| "Baseline tests can wait" | A dirty baseline makes every later failure ambiguous. |
