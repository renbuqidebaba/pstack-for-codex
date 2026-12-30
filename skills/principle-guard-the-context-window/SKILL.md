---
name: principle-guard-the-context-window
description: "Apply when context is filling up: large outputs, long files, repeated reads, fan-out planning. Route bulk to subagents; keep summaries in the main thread, not raw payloads."
disable-model-invocation: true
---
> **Codex host note:** Read `CODEX-ADAPTATION.md` at the bundle root before applying this resource. Cursor-only commands, model names, hooks, Canvas, Bugbot, cloud agents, and automatic external mutations are reference concepts only; use the Codex mapping and available tools instead.


# Guard the Context Window

**Why:** Context overflow degrades reasoning quality, creates compression artifacts, and halts progress.

**Pattern:**
- **Size phases and cap scope.** Limit files per phase, set turn budgets, account for mechanism costs.
