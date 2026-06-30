# Planning

> Read on demand — not auto-loaded. Load this file before starting any multi-step, multi-session, or reviewable initiative.

## `docs/plans/` is the canonical home for future work

Before implementing anything nontrivial — multi-step, spans more than one session, or something the user should be able to review and redirect before code gets written — write a plan document in `docs/plans/` first. Use `templates/plan.md` as the starting scaffold. Name files `lowercase-hyphenated.md` per `STANDARDS.md`.

"Nontrivial" is a judgment call. A one-line bug fix doesn't need a plan doc. Anything that would otherwise live only as a back-and-forth in chat — and that a future agent or the user would want to find again without re-deriving it — does.

## How this relates to other planning artifacts

- **`ROADMAP.md`** is the phase-level index (Phase 0–4). It stays terse — a list of what each phase covers, not the detail.
- **`docs/plans/`** holds the actual plan documents: the "how" and "why" behind a specific initiative, written before execution.
- **`docs/phases/`** (if used) holds phase-specific implementation detail once a phase is underway — use `templates/phase.md`.
- **`DECISIONS.md` / `docs/decisions/`** record the choices made *during* execution of a plan that are hard to reverse — a plan doc says what you intend to do; a decision record says what you actually chose and why, once it's locked in. See [decisions.md](decisions.md).

## Lifecycle

A plan document is a living draft until execution starts, then a record of what was intended. When an initiative finishes (or is abandoned), update the plan's Status and Revision History rather than deleting it — it's the historical record of why the work happened. Reference it from `CHANGELOG.md` if the work produced a user-visible change.

## Claude Code specifics

Use Plan Mode to align with the user on approach before writing code for anything matching the "nontrivial" bar above. Once approved, write the plan into `docs/plans/` — don't leave it only in the conversation transcript, which won't survive context compaction or be visible to the next agent that picks up the work.
