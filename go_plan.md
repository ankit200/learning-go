# Go Learning Plan

> Learning Go through real code: `generate_recommendations/main.go` and `load_recommendations/main.go`

---

## How We Work

1. I introduce the topic with examples from our code
2. You ask questions — as many as you want
3. Once satisfied, I write `XX_topic_name.md` with all learnings + examples
4. We move to the next topic

---

## Topics

### Phase 1 — Basics (Entry Point & Structure)

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 01 | **Package, main & running a program** | `package main`, `func main()`, `go run`, `go build`, passing flags like `-config` |
| 02 | **Imports** | Standard library vs internal packages, import paths, aliases |
| 03 | **Variables, types & zero values** | `:=`, `var`, type system, string/int/bool, type inference |
| 04 | **Syntax essentials** | No semicolons, braces rules, naming conventions, exported vs unexported (Capital vs lowercase) |

### Phase 2 — Data & Behavior (OOP Equivalent)

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 05 | **Structs (Go's "class")** | Defining data models, struct literals, nesting, JSON tags |
| 06 | **Methods on structs** | Receiver functions, pointer vs value receiver, chaining |
| 07 | **Interfaces** | Implicit implementation, polymorphism, `interface{}` (any), type assertions |
| 08 | **Passing data — pointers vs values** | When Go copies, when it references, `*` and `&` |

### Phase 3 — Control Flow & Error Handling

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 09 | **Control flow** | `if`, `for` (Go's only loop), `switch`, `defer`, `range` |
| 10 | **Error handling** | Multiple return values, `error` interface, `fmt.Errorf`, wrapping errors |

### Phase 4 — Data Structures

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 11 | **Slices** | Dynamic arrays, `append`, `len`, `cap`, slice of structs |
| 12 | **Maps** | Key-value store, checking existence, iterating |
| 13 | **Strings & string manipulation** | `strings` package, `fmt.Sprintf`, builders |

### Phase 5 — Concurrency (Multithreading)

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 14 | **Goroutines** | `go func()`, lightweight threads, closures in goroutines |
| 15 | **Channels** | Communication between goroutines, buffered vs unbuffered |
| 16 | **sync.WaitGroup & Mutex** | Waiting for goroutines, protecting shared data |
| 17 | **Semaphore pattern** | Controlling max parallelism (our 5-thread pattern) |

### Phase 6 — I/O & External Systems

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 18 | **File I/O** | Reading CSV, writing JSON files, `os`, `filepath` |
| 19 | **JSON** | Marshal/Unmarshal, struct tags, `interface{}` for dynamic JSON |
| 20 | **Calling REST APIs** | `net/http`, building requests, headers, reading responses, timeouts |
| 21 | **Database — Postgres** | Connection, transactions, bulk insert (COPY), query/exec |
| 22 | **Configuration** | YAML binding to structs, config files, `os.Args` / flags |

### Phase 7 — Advanced & Production

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 23 | **Caching** | In-memory caching patterns, `sync.Map`, TTL strategies |
| 24 | **Logging** | `log` package, structured logging with `zap` |
| 25 | **Project structure** | `go.mod`, `internal/`, `cmd/`, how Go organizes code |
| 26 | **Full code walkthrough** | Read both main.go files end-to-end connecting all topics |

---

## Reference Files
- `policy_db_sync/cmd/generate_recommendations/main.go` — parallel HTTP, CSV, file writing
- `policy_db_sync/cmd/load_recommendations/main.go` — DB connection, transactions, bulk insert
- `policy_db_sync/internal/policy_loader/loader.go` — struct methods, interfaces, DB operations
- `policy_db_sync/internal/policy_loader/config.go` — YAML config struct

---

**Say "Topic 01" whenever you're ready to start.**
