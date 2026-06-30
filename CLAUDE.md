# CLAUDE.md

@AGENTS.md

The above import is the canonical, tool-agnostic instruction set — it applies to you. Everything below is Claude Code-specific.

## Plan Mode

For any task that matches the "future plans live in `docs/plans/`" rule in AGENTS.md, use Plan Mode to align with the user before writing code. Once the plan is approved, persist it as a file in `docs/plans/` (use `templates/plan.md`) rather than letting it live only in conversation — it needs to survive context compaction and be reviewable by a human later.

## Task tracking

Use TodoWrite for multi-step work within a session. It's session-scoped working state, not a substitute for a `docs/plans/` document — the plan is what a human or a future agent reads later; the todo list is just how you track your own progress while executing it.

## Memory

This template's structure (where plans, decisions, and standards live) doesn't need to be re-learned per project — it's already documented in AGENTS.md and `docs/agents/`. Reserve persistent memory for things specific to *this* project instance: who the owner is, why specific tradeoffs were made, recurring feedback from this user.
