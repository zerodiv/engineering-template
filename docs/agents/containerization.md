# Containerization

> Read on demand — not auto-loaded. Load this file before running build/test commands in a Go project, or before adding/editing a Dockerfile.

## Build and test run in Docker, not on the host

The templated Justfile (`templates/golang/Justfile`) wraps every `go` command in `docker run` against the official `golang` image, with named volumes for the module cache and build cache. This buys:

- No local Go toolchain required for agents or humans — only Docker Desktop and `just`.
- Reproducible builds regardless of host OS or whatever Go version happens to be installed locally.

Before running any `just` target in a Go project, make sure Docker is actually running (`docker info`). If `just` targets fail with a daemon-connection error, that's "start Docker Desktop," not "something is broken in the Go code" — check it first before debugging further.

## A Dockerfile is for services, not every Go project

A production `Dockerfile` (multi-stage build → distroless runtime, see `templates/golang/Dockerfile`) only applies when the project ships something that runs as a long-lived service (a server, a daemon). A CLI tool, a library, or a one-off script doesn't need one — don't add a Dockerfile just because the project happens to be Go.

When a Dockerfile is needed:

- Multi-stage: build in `golang:<version>-bookworm`, run in `gcr.io/distroless/static-debian12` (swap to the non-static distroless variant if cgo is required).
- `CGO_ENABLED=0` is what makes the static-distroless runtime stage work — don't drop it without also changing the runtime base image.
- Strip symbols with `-ldflags="-s -w"` for the production binary.
- The runtime image has no shell. Debugging happens by inspecting the builder stage or running locally — don't reach for `docker exec` against a distroless container expecting a shell to be there.

## Service-only Justfile targets

`run` (via `docker compose up --build`) and `docker-build` are service-only targets in the templated Justfile. Delete them from a project's Justfile if there's no deployable service, rather than leaving dead targets that reference a `Dockerfile`/`docker-compose.yml` that doesn't exist.
