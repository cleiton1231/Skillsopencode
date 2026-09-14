---
name: test-driven-development
description: "Load when implementing a new feature, behavior change, or bug fix before writing implementation code. Enforces write-test-first, watch it fail, minimal code to pass."
---

# Test-Driven Development (TDD)

Using skill test-driven-development: test first, minimal code second.

## The Iron Law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

Wrote code before the test? Delete it. Start over. No keeping it "as
reference", no adapting it while writing tests.

**Exceptions (ask the user):** throwaway prototypes, generated code, config files.

## The Cycle

1. **RED** — write ONE minimal test: one behavior, clear name, real code (mocks only if unavoidable).
2. **Verify RED** — run the test file. Confirm it FAILS for the expected reason (feature missing, not a typo or setup error). Test passes? You are testing existing behavior — fix the test. Test errors? Fix the error, re-run.
3. **GREEN** — write the simplest code that passes. No features beyond the test, no refactoring other code, no "improvements".
4. **Verify GREEN** — re-run. Test passes, other tests still pass, output clean (no warnings).
5. **REFACTOR** — only after green: remove duplication, improve names, extract helpers. Keep tests green.
6. **Repeat** with the next failing test.

```bash
# Run only the relevant test file while cycling
npm test path/to/test.test.ts   # or pytest / cargo test / go test — match the repo
```

## Good vs bad tests

| Quality | Good | Bad |
|---------|------|-----|
| Minimal | One thing. "and" in the name? Split it. | `test('validates email and domain and whitespace')` |
| Clear | Name describes behavior | `test('test1')` |
| Honest | Asserts real behavior | Asserts mock calls instead of code |

Before writing any test: name the production change that would make it fail.

## Bug fixes

Found a bug? Write the failing test that reproduces it FIRST, then cycle.
The test proves the fix and prevents regression. Never fix bugs without a test.

## Rationalizations

| Excuse | Reality |
|--------|---------|
| "Too simple to test" | Simple code breaks. Test takes 30 seconds. |
| "I'll test after" | Tests written after pass immediately — which proves nothing. You never watched it fail. |
| "Already manually tested" | Manual testing is ad-hoc, not re-runnable. "Worked when I tried it" ≠ coverage. |
| "Keep code as reference, tests first" | You'll adapt it. That's test-after. Delete means delete. |
| "TDD slows me down" | TDD catches bugs before commit and makes refactoring safe. Shortcuts mean debugging later — slower. |

## When stuck

| Problem | Solution |
|---------|----------|
| Don't know how to test | Write the wished-for API and its assertion first; ask the user. |
| Test too complicated | Design too complicated. Simplify the interface. |
| Must mock everything | Code too coupled. Inject dependencies. |

## Final checklist

- [ ] Every new function has a test
- [ ] Watched each test fail for the expected reason
- [ ] Minimal code to pass, nothing extra
- [ ] All tests pass, output clean
- [ ] Edge cases and errors covered
