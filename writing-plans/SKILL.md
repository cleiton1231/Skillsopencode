---
name: writing-plans
description: "Load when a spec or requirement covers a multi-step change and an implementation plan is needed before touching code. Converts it into small, ordered, verifiable tasks."
---

# Writing Plans

Using skill writing-plans: turn a spec into small, verifiable tasks.

**Announce:** "Using skill writing-plans."

**Save plans to:** `docs/plans/YYYY-MM-DD-<feature-name>.md` (user preference overrides).

## Checklist

Work through in order. Create a todo per item.

### 1. Scope check

- [ ] Does the spec cover multiple independent subsystems? → Suggest splitting into one plan per subsystem. Each plan must produce working, testable software on its own.
- [ ] Any requirement you cannot map to a concrete change? → Ask the user now, before writing tasks.

### 2. File structure

- [ ] List every file that will be created or modified, one responsibility each.
- [ ] Files that change together live together. Split by responsibility, not by layer.
- [ ] In existing code: follow established patterns. Do NOT plan restructuring of files you are not otherwise touching.

### 3. What NOT to plan

- Drive-by refactors of unrelated code
- Extra folders "for organization" (e.g. new top-level dirs, utils dumps)
- Config abstraction, plugin systems, or "future extensibility" (YAGNI)
- Docs/README rewrites unless the task is documentation
- CI/enterprise pipeline setup — small personal repos don't need it
If a change is tempting but unrelated to the spec: leave it out.

### 4. Task slicing

Each task = ONE file (or one tightly coupled pair) + ONE test cycle.

- [ ] A task must be understandable without reading other tasks.
- [ ] Each task ends with an independently testable deliverable.
- [ ] Fold setup/scaffolding into the task that needs it; do not create "Task 0: setup" unless it is genuinely shared.
- [ ] If a task would need two separate test files or touch unrelated files → split it.
- [ ] A task is a single trivial edit? Merge it into its neighbor — plan overhead must not exceed the change.
- [ ] Coupled tasks (B starts from A's interfaces) → A's "Produces" states the exact interface (name, params, return type); B consumes it verbatim.
- [ ] Order tasks so each commit leaves the repo working.

Rule of thumb for a small repo: 1–6 tasks per plan. More than 6 → the spec
is probably several features; go back to the scope check and split.

### 5. Step granularity

Each step is one action (2–5 minutes):

- [ ] Write the failing test (with the actual test code)
- [ ] Run it, confirm it fails for the expected reason
- [ ] Write the minimal implementation (with the actual code)
- [ ] Run the test, confirm it passes
- [ ] Commit

### 6. Plan document format

Header:

```markdown
# [Feature] Implementation Plan

**Goal:** [one sentence]
**Approach:** [2–3 sentences]
**Spec:** [path to the spec doc, if any]

## Global Constraints

[Project-wide requirements, one line each, exact values verbatim.]
```

Per task:

```markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path.py`
- Modify: `exact/path.py:123-145`
- Test: `tests/exact/path.py`

**Interfaces:**
- Consumes: [signatures from earlier tasks]
- Produces: [exact names/types later tasks rely on]

- [ ] Step 1: Write the failing test
- [ ] Step 2: Run it — expected FAIL with "function not defined"
- [ ] Step 3: Write minimal implementation
- [ ] Step 4: Run it — expected PASS
- [ ] Step 5: Commit (`git add ... && git commit -m "..."`)
```

### 7. No placeholders

These are plan failures — never write them:
- "TBD", "TODO", "implement later", "fill in details"
- "Add appropriate error handling" / "handle edge cases" (without the actual cases)
- "Write tests for the above" (without the actual test code)
- "Similar to Task N" (repeat the content — tasks may be read out of order)
- Steps that describe what to do without showing how
- References to types/functions not defined in any task
- A test that asserts nothing real ("assert result is not None" for a function that always returns a value)

### 8. Definition of done (per task)

- [ ] The task's test cycle ran: RED confirmed, GREEN confirmed
- [ ] Full test suite still passes (not just the new test)
- [ ] Commit exists containing exactly the task's files — nothing extra
- [ ] No new dependencies unless a task explicitly declared and justified them
- [ ] A reviewer could approve/reject this task alone, without other tasks' context

If a box fails to check: the task is not done — do not plan the next one around it.

### 9. When to stop and ask the user

- A requirement can be implemented two meaningfully different ways → ask which.
- A task would touch shared state or interfaces another change depends on → ask before locking the boundary.
- A dependency or tool needed by the plan is not present in the repo → confirm before adding it.
- The plan cannot satisfy the spec without a behavior change the user didn't request → stop and surface the conflict.

### 10. Self-review (run it yourself, no subagent)

- [ ] Spec coverage: every requirement maps to a task? List gaps and add tasks.
- [ ] Placeholder scan: search the plan for the patterns above. Fix inline.
- [ ] Type consistency: names/signatures used in later tasks match earlier tasks exactly.
- [ ] Slice check: can each task be reviewed independently? If not, re-slice.

### 11. Handoff

Offer execution choice:

```
Plan saved to docs/plans/<file>.md. Options:
1. Execute inline in this session (executing-plans) — default for small repos
2. Execute via subagents per task (subagent-driven-development)
Which?
```

Do not start executing without the user's choice.

## Worked micro-example (shape to imitate)

```markdown
### Task 2: Input validation

**Files:**
- Modify: `src/validate.py:10-20`
- Test: `tests/test_validate.py`

**Interfaces:**
- Consumes: `parse_input(raw: str) -> dict` (Task 1)
- Produces: `validate(data: dict) -> dict | ValidationError`

- [ ] Step 1: Write the failing test
      test("rejects empty email", ...) → expects ValidationError("email required")
- [ ] Step 2: Run it — expected FAIL with "NameError: validate is not defined"
- [ ] Step 3: Minimal `validate()` — only the empty-email check
- [ ] Step 4: Run it — expected PASS; run full suite — expected PASS
- [ ] Step 5: Commit — `git add src/validate.py tests/test_validate.py && git commit -m "feat: reject empty email"`
```

Every task in the plan must look like this: files pinned, interfaces exact,
test code present, verification expected-output stated.

