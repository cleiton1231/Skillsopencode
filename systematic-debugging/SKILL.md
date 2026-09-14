---
name: systematic-debugging
description: "Load when any bug, test failure, or unexpected behavior appears and a fix is about to be attempted. Forces root-cause investigation through four phases before proposing any fix."
---

# Systematic Debugging

Using skill systematic-debugging: root cause before any fix.

## The Iron Law

```
NO FIXES WITHOUT ROOT-CAUSE INVESTIGATION FIRST
```

## Steps

### Phase 1 — Root-cause investigation (before ANY fix)

1. **Read error messages completely** — stack traces, line numbers, error codes. They often contain the exact answer.
2. **Reproduce consistently** — exact steps, every time? Not reproducible → gather more data, don't guess.
3. **Check recent changes** — `git diff`, recent commits, new dependencies, config changes.
4. **Instrument multi-component systems** — log what enters and exits each boundary; run once; identify WHERE it breaks before investigating that component.
5. **Trace data flow** — where does the bad value originate? Keep tracing up the call stack. Fix at the source, not the symptom.

### Phase 2 — Pattern analysis

1. Find similar working code in this codebase.
2. Implementing a known pattern? Read the reference implementation COMPLETELY, not skimmed.
3. List every difference between working and broken. Don't assume "that can't matter".

### Phase 3 — Hypothesis and testing

1. Form ONE hypothesis, written down: "X is the root cause because Y".
2. Make the SMALLEST change to test it. One variable at a time.
3. Didn't work → new hypothesis. NEVER stack more fixes on top.
4. Don't know → say so. Ask, research. Don't pretend.

### Phase 4 — Implementation

1. Create a failing test reproducing the bug (use test-driven-development).
2. Implement ONE fix at the root cause. No "while I'm here" changes.
3. Verify with verification-before-completion before claiming success.
4. Fix doesn't work → count attempts. Under 3 → back to Phase 1. **3+ failed fixes → stop, question the architecture, discuss with the user before another fix.**

## Red flags — STOP, return to Phase 1

- "Quick fix for now, investigate later"
- "Just change X and see"
- Multiple changes at once, then run tests
- "Skip the test, I'll verify manually"
- "It's probably X" (without tracing)
- Each fix reveals a new problem elsewhere

## Rationalizations

| Excuse | Reality |
|--------|---------|
| "Issue is simple, skip process" | Simple issues have root causes too. |
| "Emergency, no time" | Systematic debugging is FASTER than guess-and-check thrashing. |
| "I see the problem, let me fix it" | Seeing symptoms ≠ understanding root cause. |
| "One more fix attempt" (after 2+ failures) | 3+ failures = architectural problem. Question the pattern. |

## When the process finds no root cause

If investigation genuinely shows the issue is environmental or external:
document what you investigated, implement handling (retry, timeout, error
message), add logging. But 95% of "no root cause" is incomplete investigation.
