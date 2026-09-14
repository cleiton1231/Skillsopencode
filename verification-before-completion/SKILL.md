---
name: verification-before-completion
description: "Load before claiming work is complete, fixed, or passing — and before committing or opening a PR. Requires fresh verification command output as evidence before any success claim."
---

# Verification Before Completion

Using skill verification-before-completion: evidence before claims.

## The Iron Law

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

If you haven't run the verification command in this turn, you cannot claim it passes.

## The gate

```
1. IDENTIFY: what command proves this claim?
2. RUN: execute the FULL command (fresh, complete)
3. READ: full output, exit code, failure count
4. VERIFY: does the output confirm the claim?
   - NO → state actual status with evidence
   - YES → state the claim WITH evidence
5. ONLY THEN make the claim
```

Skipping a step = lying, not verifying.

## What each claim requires

| Claim | Requires | Not sufficient |
|-------|----------|----------------|
| Tests pass | Test output: 0 failures | Previous run, "should pass" |
| Build succeeds | Build command: exit 0 | Linter passing, logs look good |
| Bug fixed | Original symptom now passes | Code changed, assumed fixed |
| Regression test works | Red-green cycle verified | Test passes once |
| Requirements met | Line-by-line checklist | Tests passing |

## Red flags — STOP

- Using "should", "probably", "seems to"
- Expressing satisfaction before verification ("Perfect!", "Done!")
- About to commit/push without verification
- Trusting an agent's success report
- Thinking "just this once"

## Rationalizations

| Excuse | Reality |
|--------|---------|
| "Should work now" | RUN the verification |
| "I'm confident" | Confidence ≠ evidence |
| "Linter passed" | Linter ≠ compiler |
| "The agent said success" | Verify independently (check the diff) |
| "Partial check is enough" | Partial proves nothing |

## When to apply

ALWAYS before: any success claim, any satisfaction expression, committing,
finishing a task, moving to the next task, trusting a delegated agent.
The rule covers exact phrases, paraphrases, and implications of success.
