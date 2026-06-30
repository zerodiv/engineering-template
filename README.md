# Engineering Playbook Template

A reusable project template for long-lived engineering projects.

## Purpose
Provide a consistent structure for hardware, software, documentation, purchasing, and operational projects.

## Quick Links
- AGENTS.md / CLAUDE.md – instructions for AI agents working in this repo
- ROADMAP.md
- STANDARDS.md
- TODO.md
- docs/
- templates/

## Repository Layout

- `docs/` – Design and reference documentation (`docs/plans/` holds forward-looking plans; `docs/agents/` holds on-demand agent instructions)
- `playbooks/` – Repeatable procedures
- `checklists/` – Task-oriented checklists
- `inventory/` – Machine-readable inventories
- `assets/` – Images, diagrams, spreadsheets
- `scripts/` – Automation

## Working with AI agents

This repo is set up for Claude Code, Codex, and similar tools. `AGENTS.md` is the canonical, tool-agnostic instruction set; `CLAUDE.md` adds Claude Code-specific notes on top of it. Both follow progressive disclosure — the root files stay short and point into `docs/agents/` for situational detail, loaded only when relevant.

## Forking this template

This repo lives at `https://github.com/zerodiv/engineering-template.git`. Start a new project by cloning it directly — **not** GitHub's "Use this template" button, which discards git history and severs any way to port improvements back later.

```sh
git clone https://github.com/zerodiv/engineering-template.git my-new-project
cd my-new-project
git remote rename origin template
git remote add origin <new-project-remote-url>   # create the repo on GitHub/elsewhere first
git push -u origin main
```

The `template` remote stays attached permanently — it's the link that makes contribute-back actually work later, not just a documented intention. Then:

1. Edit `project.yaml`: set `name`, `status`, `phase`, `owner`, `categories`, and `template_source: https://github.com/zerodiv/engineering-template.git`.
2. Update `README.md`'s title/purpose and `ROADMAP.md`'s phases.
3. If the project has no code, delete the Go-specific scaffold (see `AGENTS.md`'s "When instantiating this template" section).

### Pulling template improvements into this project

```sh
git fetch template
git log HEAD..template/main --oneline   # see what's new upstream
git cherry-pick <hash>                  # or: git merge template/main for everything at once
```

### Pushing an improvement from this project back to the template

```sh
git push template HEAD:refs/heads/contrib/<short-description>
```

Then open a PR on the template repo from that branch. Never push directly to `template/main`. See [docs/agents/template-sync.md](docs/agents/template-sync.md) for when an agent should suggest this.

## Adopting this template in an existing project

For a project that already exists and didn't start from this template, don't try to reconcile entire repo structures in one pass — adopt the instruction-following layer first, then pull in deeper structure only as it's actually useful. There's no shared history to clone into, so this uses a remote-add + selective-checkout instead of `git clone`:

```sh
git remote add template https://github.com/zerodiv/engineering-template.git
git fetch template
git checkout template/main -- AGENTS.md CLAUDE.md docs/agents STANDARDS.md
```

This brings in just the instruction scaffold (`AGENTS.md`, `CLAUDE.md`, `docs/agents/`, `STANDARDS.md`) without touching anything else already in the repo. Because it's a real `template` remote and not a copy-paste, `git fetch template` + `git cherry-pick <hash>` still works for pulling in future improvements, and `git push template HEAD:refs/heads/contrib/<name>` for pushing them back — same mechanics as "Forking this template" above. (`git cherry-pick` applies a diff regardless of shared history, so it works here too, even though `git merge` would not without `--allow-unrelated-histories`.)

Then reconcile by hand — an existing project won't match the bare template's assumptions out of the box:

1. **If `CLAUDE.md` or `AGENTS.md` already existed**, merge rather than overwrite — keep the project-specific content that's already there and layer the template's hard-standards/index structure around it. Don't silently discard instructions someone already wrote.
2. **`docs/agents/quality-requirements.md` and `golang-standards.md` assume Go + a Justfile.** If the project is already a different language or already has its own build tooling, don't rewrite the project to match the template — rewrite `quality-requirements.md` to describe the project's *actual* gates (its real build/test/lint commands), using the template's structure (mandatory, numbered, checkable) as the model, not its content. `AGENTS.md`'s "code defaults to Go" rule governs new components going forward, never a retroactive rewrite of working code.
3. **Pull in `docs/plans/`, `docs/decisions/`, `templates/`, `playbooks/`, etc. opportunistically** (e.g. `git checkout template/main -- templates/`), the first time each is actually needed — not as a big-bang reorg of an established repo on day one.
4. **`project.yaml` is optional here.** Add one with `template_source` set if it's useful project metadata; don't force it on a project that already tracks that information elsewhere.
