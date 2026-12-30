---
name: poteto-help
description: Explain the Codex-adapted pstack workflow and choose an appropriate bundled skill or playbook without starting the requested work.
---

# pstack help for Codex

This bundle is available through the `$pstack` Codex skill. It retains the
upstream pstack principles and resources while replacing Cursor-only commands,
model routing, hooks, Canvas, Bugbot, and cloud-agent steps with Codex-compatible
bounded work.

Use these routes:

- understand current behavior: `skills/how/SKILL.md`
- understand design history: `skills/why/SKILL.md`
- investigate a question: `skills/poteto-mode/playbooks/investigation.md`
- fix a bug: `skills/poteto-mode/playbooks/bug-fix.md`
- add behavior: `skills/poteto-mode/playbooks/feature.md`
- refactor safely: `skills/poteto-mode/playbooks/refactoring.md`
- assess risk outside a diff: `skills/blast-radius/SKILL.md`
- verify the real artifact: `skills/principle-prove-it-works/SKILL.md`
- use test-first only when cheap: `skills/tdd/SKILL.md`
- write technical documentation: `skills/technical-writing/SKILL.md`
- record a decision trail: `skills/show-me-your-work/SKILL.md`

Do not invoke Cursor slash commands. Ask Codex to use `$pstack` with the goal
and the completion check instead. Keep external actions bounded and request
explicit authorization before push, merge, deploy, deletion, or messages.
