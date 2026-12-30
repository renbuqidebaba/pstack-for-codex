---
name: setup-pstack
description: Configure how the Codex-adapted pstack workflow should behave for this user. Use when the user asks to set up pstack, choose its operating budget, or change its workflow preferences.
---

# Set up pstack for Codex

The upstream skill configures Cursor model slugs in `~/.cursor/rules`. Codex does
not use that file or those model names. This adaptation does not write model
configuration and does not change the host's global Codex settings.

When the user asks to set up pstack, confirm the workflow preferences that
matter here:

- bounded turns versus long autonomous runs;
- whether collaboration is allowed for this task;
- whether external mutations such as push, merge, deploy, deletion, or messages
  require a final explicit confirmation;
- the repository's actual validation commands.

Keep the current Codex model and available tools. Record project-specific rules
in the repository's `AGENTS.md` when the user asks for a durable project rule;
do not create Cursor rule files.

The normal Codex entrypoint is `$pstack`. It reads the bundle's
`CODEX-ADAPTATION.md` and routes to the relevant playbook. No setup file is
needed for ordinary use.
