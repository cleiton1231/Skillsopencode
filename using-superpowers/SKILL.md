---
name: using-superpowers
description: "Load at the start of a NEW task — a feature, plan, bug, or review — to check which installed skill governs it. Not for small talk, clarifying questions, or single-file/simple git commands."
---

# Using Skills

Using skill using-superpowers: check for a governing skill before acting.

## The rule

At the start of a NEW task (feature, plan, bug, review), check whether one
of the installed skills applies. If there is even a 1% chance one applies,
invoke it via the `skill` tool. Announce once: "Using skill <name>."

Process skills (brainstorming, systematic-debugging, writing-plans) come
first — they set the approach. Implementation skills carry it out.

- "Build X" → brainstorming first
- "Fix this bug" → systematic-debugging first
- "Plan this" → writing-plans first

## Skills in this install

`~/.config/opencode/skills/<name>/SKILL.md` — discover with `glob` on
`*/SKILL.md`, read frontmatter only.

brainstorming · writing-plans · executing-plans · subagent-driven-development
test-driven-development · systematic-debugging · verification-before-completion
requesting-code-review · receiving-code-review · using-git-worktrees
finishing-a-development-branch · dispatching-parallel-agents · writing-skills

## Red flags

| Thought | Reality |
|---------|---------|
| "This is just a simple task" | Simple tasks are where the most wasted work happens. Check. |
| "I remember this skill" | Read the current version; skills change. |
| "The skill is overkill" | If it applies, use it. |
| "I'll do one thing first" | The skill check comes before ANY action. |

## Priority

User instructions (AGENTS.md, direct requests) override skills; skills
override default behavior. Skip a skill's workflow only on explicit user request.
