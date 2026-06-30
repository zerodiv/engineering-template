# syntax=docker/dockerfile:1
# Template Dockerfile for Go projects built from this template that ship a
# deployable service. Bootstrap: copy to the project root, replace
# __BINARY_NAME__, __CMD_PATH__, and __PORT__. Delete this file entirely if
# the project doesn't ship a long-running service (CLI tools/libraries don't
# need one). See docs/agents/containerization.md.

# ─── builder ──────────────────────────────────────────────────────────────────
FROM golang:1.22-bookworm AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /bin/__BINARY_NAME__ __CMD_PATH__

# ─── runtime ──────────────────────────────────────────────────────────────────
FROM gcr.io/distroless/static-debian12 AS runtime

COPY --from=builder /bin/__BINARY_NAME__ /__BINARY_NAME__
EXPOSE __PORT__
ENTRYPOINT ["/__BINARY_NAME__"]
