# Decisions

> Read on demand — not auto-loaded. Load this file before making (or documenting) a hard-to-reverse choice.

## What warrants a decision record

Anything hard to reverse or that the user would be annoyed to find out later was decided silently: architecture choices, vendor/tool/library selection, process changes, deviating from a default in this template (e.g. choosing a language other than Go — see [golang-standards.md](golang-standards.md)). Routine implementation choices that are easy to change later don't need one.

## Where they live

- `DECISIONS.md` (root) is the index/log — a short pointer list, not the content.
- Mature decisions get a numbered record in `docs/decisions/`, e.g. `docs/decisions/0001-use-go-for-server.md`, built from `templates/decision.md`.
- Numbering is sequential and zero-padded; never reuse or renumber a record once committed, even if it's later superseded — add a new record that references the old one instead.

## Format

Follow the standard doc shape ([documentation-standards.md](documentation-standards.md)): Purpose, Background, Current State, Recommendations, Future Work, References, Revision History. For a decision record, "Recommendations" is the decision itself and the alternatives considered; "Background" is the context that made it necessary.

## Relationship to plans

A plan document ([planning.md](planning.md)) describes intended work. A decision record captures a specific choice made — often during execution of a plan — that future readers need to understand without re-deriving the reasoning. Not every plan produces a decision record; not every decision record traces back to a plan.
