# AGENTS.md

Canonical, tool-agnostic instructions for any AI agent (Claude Code, Codex, Cursor, etc.) working in a project built from this template. This file is always loaded — keep it short. Deeper, situational rules live under `docs/agents/` and are loaded **on demand**: read the linked file before doing the kind of work it covers, not before.

## What this repo is

A reusable template for long-lived projects that mix software, hardware, and operational work — anything from a backend service to managing tools and consumables in a garage. Every project instantiated from this template keeps the same skeleton so an agent dropped into any of them already knows where things live.

Start by reading `project.yaml` (name, status, phase, owner, categories) and `README.md` to orient yourself. Keep `project.yaml`'s `status`/`phase` current as work progresses.

## Hard standards (apply everywhere, no exceptions)

1. **Future plans live in `docs/plans/`.** Any nontrivial initiative — multi-step, multi-session, or anything the user should review before execution — gets a plan document there before implementation starts, not after. See [docs/agents/planning.md](docs/agents/planning.md).
2. **Code defaults to Go.** If a project component involves writing code, use Go unless there's a specific, documented reason not to (record that reason in `docs/decisions/`). See [docs/agents/golang-standards.md](docs/agents/golang-standards.md).
3. **Software changes are gated.** Before considering a code change done, satisfy the build/test/lint requirements in [docs/agents/quality-requirements.md](docs/agents/quality-requirements.md).
4. **Documents follow the standard shape.** Purpose, Background, Current State, Recommendations, Future Work, References, Revision History — see [docs/agents/documentation-standards.md](docs/agents/documentation-standards.md) and `STANDARDS.md`.
5. **Hard-to-reverse choices get a decision record.** Architecture, vendor/tool selection, process changes — see [docs/agents/decisions.md](docs/agents/decisions.md).
6. **Surface template-level improvements.** If you change a scaffold-originated file (`AGENTS.md`, `CLAUDE.md`, `docs/agents/`, `templates/`, `STANDARDS.md`) in a way that isn't specific to this project, say so at the end of your turn and suggest porting it back to the template (location in `project.yaml`'s `template_source`). Never push to the template repo yourself — surface it, don't act on it. See [docs/agents/template-sync.md](docs/agents/template-sync.md).

## Repository layout

| Path | Purpose |
|---|---|
| `docs/plans/` | Forward-looking plans, written before execution |
| `docs/decisions/` | Numbered architecture/decision records (ADR-style) |
| `docs/design/`, `docs/architecture/` | Design docs and architecture references |
| `docs/research/`, `docs/references/` | Background research and external reference material |
| `docs/operations/`, `docs/troubleshooting/` | Runbooks and known-issue write-ups |
| `docs/implementation/`, `docs/phases/` | Implementation notes and per-phase detail |
| `docs/purchasing/` | Purchasing decisions and sourcing notes (hardware/garage projects) |
| `docs/agents/` | On-demand instruction modules for AI agents (this index) |
| `playbooks/` | Repeatable step-by-step procedures |
| `checklists/` | Task-oriented checklists |
| `inventory/` | Machine-readable inventories (tools, consumables, parts) |
| `assets/` | Images, diagrams, renders, spreadsheets |
| `scripts/` | Automation |
| `templates/` | Fill-in-the-blank scaffolds for each doc type above, plus `templates/golang/` for a Go project's `Justfile`/`Dockerfile`/`.testcoverage.yml` |
| `ROADMAP.md` | Phase-level index (Phase 0–4); detail lives in `docs/plans/` |
| `DECISIONS.md` | Decision log/index; full records live in `docs/decisions/` |
| `STANDARDS.md` | Human-facing naming/units/documentation conventions |

For a project with no code component (e.g. garage tool management), skip the Go/quality-gate rules and read [docs/agents/non-software-projects.md](docs/agents/non-software-projects.md) instead.

## On-demand modules (`docs/agents/`)

Read these only when the task in front of you matches — don't preload them.

| Module | Read before... |
|---|---|
| [planning.md](docs/agents/planning.md) | Starting any multi-step or reviewable initiative |
| [golang-standards.md](docs/agents/golang-standards.md) | Writing or restructuring Go code |
| [quality-requirements.md](docs/agents/quality-requirements.md) | Making any code change |
| [containerization.md](docs/agents/containerization.md) | Running `just`/build commands in a Go project, or touching a Dockerfile |
| [documentation-standards.md](docs/agents/documentation-standards.md) | Writing or restructuring a doc |
| [decisions.md](docs/agents/decisions.md) | Making a hard-to-reverse choice |
| [non-software-projects.md](docs/agents/non-software-projects.md) | Working a hardware/garage/inventory project with no code |
| [template-sync.md](docs/agents/template-sync.md) | Right after changing a scaffold-originated file, to judge whether it's worth suggesting upstream |

## When instantiating this template for a new project

Update `project.yaml`, `README.md`'s title/purpose, and `ROADMAP.md`'s phases. If the project will never contain code, the Go-specific material is inert and can be deleted (or just left — nothing forces an agent to read it): `docs/agents/golang-standards.md`, `quality-requirements.md`, `containerization.md`, and `templates/golang/`. Read [non-software-projects.md](docs/agents/non-software-projects.md) instead in that case. Don't delete the rest of the structure; empty directories with `.gitkeep` are intentional placeholders, not clutter.

For an already-started project adopting this instruction set rather than starting fresh, see the README's "Adopting this template in an existing project" instead — bring in `AGENTS.md`/`CLAUDE.md`/`docs/agents/`/`STANDARDS.md` first, reconcile by hand against whatever already exists, and pull in the rest only as it's actually needed rather than forcing the full structure on day one.
