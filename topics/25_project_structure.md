# 25 — Project structure

## `go.mod` — the module file

Every Go project has a `go.mod` at its root:

```
module core42.ai/policy-db-sync

go 1.21

require (
    github.com/lib/pq v1.10.9
    go.uber.org/zap v1.27.0
    gopkg.in/yaml.v2 v2.4.0
)
```

- `module` — the module path (used as the base for all import paths in this project)
- `go` — minimum Go version
- `require` — dependencies and their versions

## `go.sum` — lockfile

Auto-generated. Contains checksums of all dependencies for reproducible builds. Never edit manually.

## Typical project layout

```
policy_db_sync/
├── go.mod
├── go.sum
├── cmd/
│   ├── policy_loader/
│   │   └── main.go              ← executable 1
│   └── generate_recommendations/
│       └── main.go              ← executable 2
└── internal/
    ├── policy_loader/
    │   ├── loader.go            ← business logic
    │   ├── config.go            ← configuration struct
    │   └── application.go       ← app wiring
    ├── postgres/
    │   └── connection.go        ← DB connection
    └── utils/
        └── utils.go             ← shared helpers
```

## `cmd/` — entry points

Each subdirectory is a separate executable with its own `package main` and `func main()`.

## `internal/` — private packages

Packages under `internal/` can only be imported by code within the same module. The Go compiler enforces this — external modules cannot import your internal packages.

This is Go's way of keeping implementation details private.

## `pkg/` (not in your project, but common)

Some projects use `pkg/` for packages meant to be imported by external projects. No compiler enforcement — just convention.

## Import paths follow directory structure

Your module is `core42.ai/policy-db-sync`. Import paths build on that:

```go
import "core42.ai/policy-db-sync/internal/policy_loader"
import "core42.ai/policy-db-sync/internal/postgres"
import "core42.ai/policy-db-sync/internal/utils"
```

## One package per directory

- All `.go` files in a directory must declare the same `package` name
- The package name is usually the last segment of the directory (`policy_loader`, `utils`, `postgres`)
- Exception: `cmd/` directories use `package main`

## Managing dependencies

```bash
go mod tidy          # add missing, remove unused dependencies
go mod download      # download all dependencies
go get github.com/lib/pq   # add a new dependency
```

## Building

```bash
go build ./cmd/policy_loader/          # build one executable
go build ./...                          # build everything
go test ./...                           # test everything
```

The `./...` pattern means "this directory and all subdirectories."
