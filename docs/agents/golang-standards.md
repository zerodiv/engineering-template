# Golang Standards

> Read on demand — not auto-loaded. Load this file before writing or restructuring Go code in a project built from this template.

## Default language

Code in projects built from this template is Go unless there's a specific, documented reason otherwise (record the reason in `docs/decisions/` — see [decisions.md](decisions.md)). Reasons that count: a required platform SDK only ships bindings for another language, a one-off script genuinely belongs as shell/Python tooling in `scripts/`. "I'm more comfortable in X" doesn't count.

## Layout

- `cmd/<name>/main.go` — wiring only: flag/env parsing, dependency construction, starting the process. No logic that could be unit-tested directly.
- `internal/` — business logic, private to this module. This is the default home for new packages.
- `pkg/` — only for code explicitly intended for import by other modules/repos. Default to `internal/`; promote to `pkg/` deliberately, not preemptively.
- One package per directory, package name matches the directory name.

## Conventions

- Wrap errors with `%w` (`fmt.Errorf("doing thing: %w", err)`) so callers can `errors.Is`/`errors.As`. Don't swallow errors.
- No panics in library/`internal/` code for expected failure paths — return errors. Panics are reserved for programmer-error invariants (e.g. nil dependency that should be impossible to construct).
- Prefer table-driven tests (`[]struct{ name string; ... }` + `t.Run(tt.name, ...)`) over repeated near-duplicate test functions.
- Keep interfaces small and defined at the consumer, not the implementer, unless there's a genuine multi-implementation seam (in which case document it explicitly and treat every implementation as required to stay in sync — see the quality-requirements rule about architecture invariants).
- Run `gofmt`/`goimports` before committing; don't hand-format.

## Task runner

Don't hand-roll a Justfile per project. Bootstrap from `templates/golang/Justfile` (and `templates/golang/Dockerfile` / `.testcoverage.yml` as applicable — see `templates/golang/README.md` for which files apply when) so agent instructions don't need to change per project. Its commands run inside Docker rather than relying on a local Go toolchain — see [containerization.md](containerization.md) before running them for the first time in a project.

| Target | Does |
|---|---|
| `build` | `go build ./...` |
| `test` | `go test -race ./...` |
| `lint` | `go vet ./...` |
| `coverage` | full coverage report |
| `coverage-check` | enforce thresholds from `.testcoverage.yml` |
| `coverage-pkg <pkg>` | coverage for one package |
| `test-pkg <pkg>` / `check-pkg <pkg>` | test, or build+vet+test, a single package |
| `check` | build → lint → test, in sequence |
| `tidy` | `go mod tidy` |
| `run` / `docker-build` | service-only — delete if the project ships no deployable service |

See [quality-requirements.md](quality-requirements.md) for when each of these is mandatory.
