---
name: brainstorming
description: "Load when starting a new feature, component, or behavior change that needs a design decision before any code. Turns the idea into a short design and gets user approval before implementation."
---

# Brainstorming Ideas Into Designs

Using skill brainstorming: turn the idea into a short, approved design.

<HARD-GATE>
Do NOT write code, scaffold, or invoke any implementation skill until the
user approves the design. This applies to every task, every time.
</HARD-GATE>

## Steps

1. **Classify the request out loud** and pick a path:
   - **Spike** — feasibility question ("can we..."); output is an answer, not kept code
   - **Bounded** — well-scoped change to code that already exists in this repo
   - **Architectural** — new project, new subsystem, or changes to interfaces others depend on
   In doubt between two paths? Take the heavier one.
2. **Explore project context** — files, docs, recent commits (`read`, `grep`, `glob`, `bash` with `git log`).
3. **Ask clarifying questions** — one at a time; focus on purpose, constraints, success criteria. Prefer multiple choice.
4. **Spike only:** present the question + probe plan in 2–3 sentences, get a nod, investigate as cheaply as correctness allows, report a recommendation. Label anything built as throwaway.
5. **Bounded only:** present a SHORT design in chat (a few sentences): approach, files touched, how it will be tested. STOP and wait for an explicit yes.
6. **Architectural only:**
   a. Propose 2–3 approaches with trade-offs; lead with your recommendation.
   b. Present the design in sections scaled to complexity; confirm after each section.
   c. Write the spec to `docs/plans/YYYY-MM-DD-<topic>-design.md`.
   d. Self-review the spec: placeholders, contradictions, ambiguity, scope. Fix inline.
   e. Ask the user to review the spec before proceeding.
   f. Then invoke the writing-plans skill.
7. **Implement** — after approval, use the normal workflow (TDD when applicable).

## Design principles

- YAGNI ruthlessly — cut features from every approach.
- Units: one clear purpose, defined interfaces, testable in isolation. Ask: what does it do, how do you use it, what does it depend on?
- In existing code: follow existing patterns. Include targeted fixes for problems blocking the work; no drive-by refactoring.

## Red flags

| Thought | Reality |
|---------|---------|
| "Too simple to need a design" | Simple means a short design, not no design. Two sentences, then approval. |
| "I'll call it bounded to skip the spec" | Label-shopping to skip work IS the doubt — take the heavier path. |
| "It's obvious — I'll start while they read" | The gate is approval, not design length. Present, then stop. |
| "I know this kind of app, so it's bounded" | Bounded measures the repo, not your familiarity. |
| "The spike worked, so I'll keep the code" | Keeping it is a new request — classify it. |
| "Almost done, no need to re-classify" | Hidden complexity upgrades the path mid-task. Stop and say so. |

## When to stop and ask

- The request hides multiple independent subsystems — propose decomposition instead of designing in one spec.
- Success criteria are unclear after two rounds of questions — state your best guess and ask.
- The design would touch interfaces other code depends on — this is architectural, not bounded.
