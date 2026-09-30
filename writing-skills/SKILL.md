---
name: writing-skills
description: "Load when creating a new skill or editing one installed under ~/.config/opencode/skills/. Covers SKILL.md structure, description rules, and the test-before-deploy loop."
---

# Writing Skills

Using skill writing-skills: write, test, then deploy a skill.

## Structure

```
~/.config/opencode/skills/
  <name>/
    SKILL.md              # required
    supporting-file.*     # only for heavy reference or reusable tools
```

Frontmatter: `name` (letters, numbers, hyphens only — keep the existing slug
when editing) and `description` (1–2 sentences: WHEN to load in OpenCode +
what it does; never summarize the workflow — agents then follow the
description instead of the body; must not trigger on small talk or trivial git).

Body: executable steps in English, tools = `read`, `write`, `edit`, `shell`,
`grep`, `glob`, `skill`, `subagent` (subagents). Flow: short plan → user approval
→ minimal diff → verify. Assume small personal repos. Reference other skills
by name, never with `@` (it force-loads and burns context).

## The loop (TDD for documentation)

```
IRON LAW: NO SKILL (OR EDIT) WITHOUT A FAILING TEST FIRST
```

1. **RED — baseline:** run a pressure scenario with a subagent (tool `subagent`,
   single-shot) WITHOUT the skill. Document verbatim what it does wrong and
   which rationalizations it uses. If the no-skill control doesn't fail, don't
   author the skill.
2. **GREEN — minimal skill:** write the skill addressing exactly those
   failures. Re-run the scenario WITH the skill; the agent should comply.
3. **REFACTOR — close loopholes:** new rationalization observed → add an
   explicit counter; re-test.
4. Micro-test wording before full scenarios: realistic full context as the
   system prompt, a temptation task as the user message, 5+ reps per variant,
   read every flagged match manually. Variance across reps = wording not binding.

## Form must match the failure

- Skips/violates a rule under pressure → prohibition + rationalization table + red flags.
- Complies but output has the wrong shape → positive recipe (state what the output IS, parts in order); prohibition lists backfire here.
- Omits a required element → REQUIRED field/slot in the template.
- Behavior should depend on a condition → conditional keyed to an observable predicate.
No nuance clauses ("don't X unless...") — they reopen negotiation.

## Anti-patterns

Narrative storytelling about one session · one example repeated in several
languages · code inside flowcharts · generic labels (step1, helper2) ·
untested batch-created skills.

## Checklist per skill

- [ ] Baseline scenario ran and failed without the skill
- [ ] `name`/`description` valid per rules above
- [ ] Steps are executable, PT-free, ≤ your size target
- [ ] Rationalization table + red flags list (for discipline skills)
- [ ] Scenario re-ran WITH the skill and passed
- [ ] STOP: test this skill before writing the next one
