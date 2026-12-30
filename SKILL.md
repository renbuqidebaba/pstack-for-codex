---
name: pstack
description: Use the pstack engineering system for non-trivial software work: investigate first, choose a bounded playbook, minimize the change, verify behavior on the real artifact, and report evidence. Use for feature work, bug fixes, refactors, performance investigations, reviews, planning, or when the right engineering workflow is unclear.
metadata:
  short-description: Codex-adapted engineering workflow with pstack principles and playbooks
---

# pstack for Codex

This is the Codex entrypoint for the complete pstack bundle. It preserves the
engineering ideas from the upstream Cursor plugin while replacing Cursor-only
commands and integrations with Codex-compatible behavior.

Read `CODEX-ADAPTATION.md` before using any bundled playbook. The original
resources are under `skills/`, `docs/`, and `agents/`.

## Default routing

1. Restate the user's goal and the smallest change that could satisfy it.
2. Identify whether the task is investigation, bug fix, feature, refactor,
   performance, prototype, review, documentation, or release preparation.
3. Read the matching playbook under `skills/poteto-mode/playbooks/`.
4. Read only the principle files that shape the decision. Useful defaults are
   `principle-laziness-protocol`, `principle-fix-root-causes`,
   `principle-prove-it-works`, and `principle-sequence-verifiable-units`.
5. Inspect the repository's `AGENTS.md` and local validation commands before
   editing.
6. Work in small, reviewable units. Verify each unit before starting the next.
7. Before declaring completion, inspect the real artifact and report the exact
   evidence. Use `VERIFIED`, `NOT VERIFIED`, or `INCONCLUSIVE` when the claim
   needs a verdict.

## Route by request

- Unknown behavior or design history: read `skills/how/SKILL.md` and/or
  `skills/why/SKILL.md`.
- Bug: read `skills/poteto-mode/playbooks/bug-fix.md`, then use
  `skills/blast-radius/SKILL.md` when the change crosses boundaries.
- New behavior: read `skills/poteto-mode/playbooks/feature.md`.
- Behavior-preserving cleanup: read `skills/poteto-mode/playbooks/refactoring.md`.
- Performance: read `skills/poteto-mode/playbooks/perf-issue.md` and
  `skills/benchmark-checklist/SKILL.md`.
- UI or visual change: read `skills/poteto-mode/playbooks/visual-parity.md`;
  use available local screenshots or preview tooling instead of Cursor Canvas.
- Testable bug: read `skills/tdd/SKILL.md`; skip forced TDD when no cheap,
  deterministic test path exists.
- Documentation or explanation: read `skills/technical-writing/SKILL.md` and,
  when useful, `skills/teach/SKILL.md`.
- Multi-phase work: read `skills/poteto-mode/playbooks/multi-phase-plan.md`.
- Review: read `skills/interrogate/SKILL.md` or the relevant review playbook;
  do not claim external review bots ran.
- Unsure which route fits: read `skills/poteto-help/SKILL.md` and choose a
  bounded path yourself.

## Delegation and external actions

The upstream bundle contains delegation, autonomous-run, PR, and Cursor cloud
workflows. In Codex, keep them bounded and visible. Use collaboration only when
the user explicitly asks for delegation or the active task's instructions
require it. Stop before push, deploy, merge, deletion, or external messages
until the user authorizes that specific action.

## What this skill does not imply

It does not grant permission to modify unrelated repositories, change global
configuration, install dependencies without need, push code, deploy a site, or
send messages. It does not make Cursor-only tools available.
