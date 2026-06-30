# Documentation Standards

> Read on demand — not auto-loaded. Load this file before writing or restructuring a document.

## Every document has the same shape

Per `STANDARDS.md`, every doc in `docs/` (and anything built from `templates/`) contains, in order:

1. **Purpose** — why this document exists
2. **Background** — context needed to understand it
3. **Current State** — what's true today
4. **Recommendations** — what should happen
5. **Future Work** — what's deliberately deferred
6. **References** — links to related docs, external sources
7. **Revision History** — date, author, summary of changes

`docs/plans/` documents use a variant of this (see `templates/plan.md`) — they add Milestones/Status because, unlike a reference doc, a plan needs to track its own progress.

A doc missing one of these sections isn't automatically wrong (a short troubleshooting note may not need "Future Work"), but the default is to include all of them and trim deliberately, not to skip the structure because it feels like overhead for a short doc.

## Naming

`lowercase-hyphen-separated.md`, no dates or author initials in the filename — that's what Revision History and git blame are for.

## Where things live

| Content | Directory |
|---|---|
| Forward-looking plans | `docs/plans/` |
| Decision records (numbered) | `docs/decisions/` |
| Design docs | `docs/design/` |
| Architecture references | `docs/architecture/` |
| Background research | `docs/research/` |
| External reference material | `docs/references/` |
| Runbooks / operational procedures | `docs/operations/` |
| Known-issue write-ups | `docs/troubleshooting/` |
| Implementation notes | `docs/implementation/` |
| Per-phase detail | `docs/phases/` |
| Purchasing/sourcing notes | `docs/purchasing/` |
| Agent instruction modules (this file's directory) | `docs/agents/` |

If a doc doesn't obviously fit one of these, that's a signal to ask rather than guess — don't invent a new top-level `docs/` subdirectory without checking with the user first.

## Units

Metric first, imperial secondary where appropriate (relevant for hardware/garage docs — see [non-software-projects.md](non-software-projects.md)).
