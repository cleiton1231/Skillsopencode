---
name: receiving-code-review
description: "Load when review feedback arrives from the user or another reviewer and suggestions are about to be implemented. Verifies each item against the codebase before acting; pushes back with technical reasoning."
---

# Receiving Code Review

Using skill receiving-code-review: verify before implementing.

## The pattern

```
1. READ the full feedback without reacting
2. UNDERSTAND: restate each item in your own words
3. VERIFY against the codebase (read/grep — do not trust from memory)
4. EVALUATE: technically correct for THIS repo?
5. RESPOND: technical acknowledgment or reasoned pushback
6. IMPLEMENT one item at a time, test each
```

Any item unclear → STOP, ask about it before implementing anything. Partial
understanding = wrong implementation.

## Forbidden

- "You're absolutely right!" / "Great point!" / any performative agreement
- Any gratitude ("Thanks for catching that")
- Implementing before verifying

Correct feedback? Acknowledge with substance only: "Fixed — <what changed>,
<location>." If you pushed back and were wrong: state the correction
factually, no apology essay, move on.

## External reviewers

Before implementing: correct for this repo? breaks anything? does the current
code exist for a reason (compatibility, requirements)? does the reviewer have
full context? Conflicts with a prior user decision → stop and ask the user first.

## YAGNI check

Reviewer suggests "implementing properly"? `grep` for actual usage. Unused →
propose removing it (YAGNI) instead of expanding it.

## When to push back

Suggestion breaks existing functionality · reviewer lacks context · YAGNI ·
technically wrong for this stack · conflicts with the user's architecture.
Push back with technical reasoning and specific questions — never defensiveness.

## Order for multi-item feedback

1. Clarify everything unclear FIRST
2. Implement: blockers (breaks/security) → simple fixes → complex fixes
3. Test each fix individually; verify no regressions
