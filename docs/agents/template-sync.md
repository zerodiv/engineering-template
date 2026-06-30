# Template Sync

> Read on demand — not auto-loaded. Load this file right after you've changed a file that originated from this project's template scaffold, to decide whether it's worth suggesting upstream.

## Why this matters

Every project built from this template starts from the same scaffold. Over time, downstream projects fix bugs in the Justfile, sharpen the wording of an agents doc, or add a genuinely reusable `docs/agents/` module. None of that benefits the template — or any other project forked from it — unless someone notices and ports it back. Templates rot when improvements only flow in one direction.

## Where the template lives

A `template` git remote should point at it — confirm with `git remote -v`. It gets set up either by cloning the template directly (README's "Forking this template") or, for a project that adopted the instruction set into an already-existing repo, by `git remote add template <url>` (README's "Adopting this template in an existing project"). `project.yaml`'s `template_source` field, if present, records the same URL for reference. If the remote is missing, ask the user once rather than guessing; don't fabricate a URL.

## Scaffold-level vs. project-specific

Only surface a suggestion for changes that improve the scaffold itself, not changes that encode this project's specifics. Rule of thumb: **would a brand-new project instantiated from the template benefit from this exact change too?**

Likely scaffold-level (worth suggesting upstream):
- A correction to a `docs/agents/*.md` rule that was wrong, incomplete, or confusing for any project — not just this one.
- A bug fix or improvement to `templates/golang/Justfile`, `Dockerfile`, `.testcoverage.yml`, or any `templates/*.md` scaffold.
- A new `docs/agents/*.md` module covering a recurring situation that isn't specific to this project's domain.
- A clarification to `AGENTS.md`, `CLAUDE.md`, `STANDARDS.md`, or `README.md` about the template's own conventions.

Likely project-specific (don't suggest upstream):
- Filled-in `__PLACEHOLDER__` values — this project's module path, binary name, port.
- Package-specific `.testcoverage.yml` overrides, or architecture-specific invariants appended to this project's `quality-requirements.md` (per its own "Adapting this file per project" section).
- Anything under `docs/plans/`, `docs/decisions/`, `docs/design/`, `inventory/`, etc. — domain content, not scaffold.

## How to surface it

At the end of the turn where you made the change, add one line noting that it looks like a template-level improvement and naming the file. That's the default — just surface it, don't act on it.

If the user agrees and wants it pushed, the mechanism is:

```sh
git push template HEAD:refs/heads/contrib/<short-description>
```

then open a PR on the template repo from that branch. Never push directly to `template/main`, and treat `git push template ...` like any other push to a remote others rely on — it's a cross-repo, visible-to-others action, so confirm with the user before running it even if they've already said "yes, port it back" in general terms. Confirming once doesn't authorize every future push without asking.
