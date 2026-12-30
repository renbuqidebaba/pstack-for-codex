# Codex adaptation notes

This directory is a Codex adaptation of Cursor's public `pstack` skill bundle.
The original playbooks and principles are retained under `skills/`, `docs/`, and
`agents/`; this file defines the host-specific substitutions that apply when
using them in Codex.

## Host mappings

| Cursor concept | Codex use |
| --- | --- |
| `/add-plugin pstack` | Already installed as the `$pstack` Codex skill. |
| `/poteto-mode` | Invoke `$pstack` and name the desired mode, or ask Codex to route the task. |
| `/setup-pstack` and `~/.cursor/rules/pstack-models.mdc` | Use the current Codex model and available tools. Do not create Cursor rule files. |
| `poteto-agent`, `generalPurpose`, `run_in_background` | Use Codex collaboration only when delegation is explicitly requested or an applicable skill requires it. Otherwise work in the main thread. |
| Cursor `/loop` and unattended runs | Use bounded, user-visible iterations. Never create an unbounded loop or silently continue after a turn boundary. |
| Cursor Canvas | Use a Markdown/Mermaid artifact or the available Codex visualization surface. |
| Cursor Bugbot | Use the repository's tests, diff review, and explicit evidence; do not claim a Bugbot run. |
| Cursor Cloud Agents / Cursor SDK | Not available through this local skill. State the limitation and use local tools. |
| Cursor model slugs | Use the model currently assigned to this Codex session. Never invent a model name. |
| Automatic PR creation, merge, push, deployment, deletion, or messages | Prepare the concrete result, then require the user's explicit authorization immediately before the external mutation. |
| Cursor-only hooks and automations | Treat as reference material. Do not install or execute them automatically. |

## Codex operating rules

- Preserve the user's request and the repository's local `AGENTS.md` rules.
- Keep pstack's root-cause, smallest-change, behavior-verification, and
  decision-record principles.
- Use the smallest available local verification surface. For this blog, that
  usually means `npm test`, `npm run build`, generated-output inspection, and a
  local preview when the change affects pages, CSS, or JavaScript.
- Ask before irreversible or externally visible actions, even when an original
  playbook says to proceed autonomously.
- Do not claim a Cursor-only tool, background agent, Canvas, Bugbot, or cloud run
  was used when it was not.
- Treat all bundled Cursor-specific scripts as optional references unless they
  are independently adapted and validated for Codex.
