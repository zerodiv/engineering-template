# Non-Software Projects

> Read on demand — not auto-loaded. Load this file when the project has no code component — e.g. managing tools, parts, and procedures for a garage or workshop rather than building software.

This template is shared between engineering projects and physical/operational ones. The Go and quality-gate rules in [golang-standards.md](golang-standards.md) and [quality-requirements.md](quality-requirements.md) don't apply here — "quality" instead means checklists are complete, inventory is accurate, and procedures are repeatable by someone other than the person who wrote them.

## Directories specific to this kind of project

- **`inventory/`** — machine-readable inventories: `tools.csv`, `consumables.csv`, `parts.csv`. Keep these current as items are acquired, used up, or retired — an inventory that's known to be stale is worse than no inventory, because it's trusted by default. Note quantity, location, and condition where it matters.
- **`checklists/`** — task-oriented checklists (maintenance, setup, safety pre-checks). Use `templates/checklist.md`. A checklist should be usable by someone unfamiliar with the task; if a step assumes tribal knowledge, write it down instead.
- **`playbooks/`** — repeatable, multi-step procedures (e.g. "resharpen lathe tool," "winterize the compressor"). Use `templates/playbook.md`. Distinguish from a checklist: a playbook explains *how* to do each step; a checklist just confirms *whether* each step was done.
- **`docs/purchasing/`** — sourcing notes, vendor comparisons, and purchase decisions. Significant purchases (cost, irreversibility, or recurring spend) are decision-record-worthy — see [decisions.md](decisions.md).
- **`assets/`** — photos, diagrams, and renders documenting physical setups; reference them from the relevant checklist/playbook/inventory entry rather than letting them sit orphaned.

## Units and conventions

Metric first, imperial secondary where appropriate (per `STANDARDS.md`) — write both when a measurement matters for sourcing a replacement part (e.g. "10mm (3/8\")").

## Plans still apply

A non-software project still uses [planning.md](planning.md) — "build a dust collection system for the shop" is exactly the kind of multi-step, reviewable initiative that belongs in `docs/plans/` before work starts, the same as a software feature would.
