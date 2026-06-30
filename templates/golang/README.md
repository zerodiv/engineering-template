# Go Project Scaffold

Files to copy to the project root when a project built from this template includes Go code.

| File | Destination | Include when |
|---|---|---|
| `Justfile` | `/Justfile` | Always, for any Go component. Delete the `run`/`docker-build` targets if there's no deployable service. |
| `Dockerfile` | `/Dockerfile` | Only if the project ships a deployable service (server/daemon) — see [containerization.md](../../docs/agents/containerization.md). |
| `.testcoverage.yml` | `/.testcoverage.yml` | Recommended once `internal/` has real packages to set thresholds for. Pairs with `just coverage-check`. |

Replace every `__PLACEHOLDER__` token after copying (`__PROJECT_NAME__`, `__BINARY_NAME__`, `__CMD_PATH__`, `__PORT__`, `__MODULE_PATH__`). These use double-underscore tokens instead of `{{ }}` — `{{ }}` is Just's own variable-interpolation syntax, so reusing the markdown-template convention here would be ambiguous inside the Justfile itself.

See [docs/agents/golang-standards.md](../../docs/agents/golang-standards.md) and [docs/agents/containerization.md](../../docs/agents/containerization.md) for the rules these files implement.
