# Quality Requirements

> Read on demand — not auto-loaded. Load this file before making any code change. These rules are mandatory for every change, regardless of size.

This is the generic gate for software components built from this template. It assumes Go (see [golang-standards.md](golang-standards.md)) and the templated `Justfile` (`templates/golang/Justfile`), which runs every target inside Docker rather than against a local toolchain — see [containerization.md](containerization.md) if a `just` command fails with a daemon error before assuming the build is broken. Adapt the underlying commands if a project genuinely needs a different stack, but keep the target *names* (`build`, `test`, `lint`, `coverage`, `check`) so agent instructions stay portable across projects.

---

## After every change, you must:

1. **Build successfully** — `just build` (or `go build ./...`) must complete with no errors.
2. **Pass all tests** — `just test` (or `go test ./... -race`) must pass with zero failures. The race detector is always enabled; races are failures, not flakes to ignore.
3. **Write tests for new logic** — every new function or behavior in `internal/` must have a corresponding test. Do not add untested code.
4. **Never delete or weaken existing tests** — do not remove test cases, skip tests, or reduce assertions to make tests pass. Fix the code, not the tests.
5. **Check coverage after adding new logic** — run `just coverage-pkg <pkg>` on the affected package and verify new code is exercised. A meaningful coverage drop signals logic was added without tests. If the project has a `.testcoverage.yml`, `just coverage-check` must also pass.
6. **Keep business logic out of `cmd/`** — `cmd/<name>/main.go` is wiring only (flag/env parsing, dependency construction, starting the server/loop). Anything testable belongs in `internal/`. If something in `cmd/` can't be reached by a unit test, move it.
7. **Lint clean** — `just lint` (or `golangci-lint run`) must pass. Run `gofmt`/`goimports` before committing; don't hand-format.
8. **Keep docs current after structural changes** — after adding a new package or changing package layout, update the Repository Layout section of `README.md`. Don't wait until release time.
9. **Mark unreachable defensive guards** — error paths that cannot be triggered in practice must be annotated with `// coverage-ignore` on the if-block opening and `// unreachable: <reason>` on the error line:
   ```go
   if err != nil { // coverage-ignore
       return fmt.Errorf("doing thing: %w", err) // unreachable: thing never errors given prior validation
   }
   ```
   Use sparingly — this is for genuinely unreachable defensive code, not a way to skip writing a test.
10. **Run `just check` before committing** — `check` runs build → lint → test in sequence. Every commit should be preceded by a passing `just check`.

---

## Test count baseline

Never remove or skip tests without explicit justification recorded in the commit message. When adding a new `internal/` package, add a `_test.go` file with at least one table-driven test before considering the work done.

Use table-driven tests (`[]struct{ name string; ... }` with `t.Run`) for all non-trivial functions.

---

## Adapting this file per project

When a project has architecture-specific invariants (a layered locking model, a serialization boundary, an interface every implementation must satisfy), add them here as their own numbered/tabled section, the same way the rules above are structured — concrete, mandatory, and checkable, not aspirational prose. Keep the per-project additions in this file rather than scattering them across the codebase as comments only an archaeologist would find.
