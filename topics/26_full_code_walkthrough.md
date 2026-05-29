# 26 — Full code walkthrough

This topic connects all previous concepts by tracing through the two executables end-to-end.

## `cmd/policy_loader/main.go`

| Line | Concept | Topic |
|---|---|---|
| `package main` | Executable declaration | 01 |
| `import (...)` | Grouped imports, aliases | 02 |
| `func main()` | Entry point | 01 |
| `cfg := policyloader.NewApplicationConfig()` | Constructor pattern, short declaration | 03, 06 |
| `app, err := policyloader.NewApplication(cfg)` | Multiple return values, error handling | 10 |
| `if err != nil { log.Fatal(...) }` | Error check pattern | 10 |
| `app.Run()` | Method call on struct | 06 |

## `cmd/generate_recommendations/main.go`

| Line | Concept | Topic |
|---|---|---|
| `type policyRow struct {...}` | Struct definition, unexported | 05, 04 |
| `type recommendationOutput struct {...}` | JSON tags | 05, 19 |
| `func (r policyRow) cloudProvider()` | Value receiver method | 06 |
| `cfg.RecommendationApiThreads` | Config struct access | 22 |
| `rows, err := loadCsv(...)` | Error handling, CSV reading | 10, 18 |
| `os.MkdirAll(...)` | Directory creation | 18 |
| `sem := make(chan struct{}, threads)` | Semaphore channel | 17 |
| `var wg sync.WaitGroup` | WaitGroup | 16 |
| `var mu sync.Mutex` | Mutex for shared counters | 16 |
| `for _, row := range rows` | Range loop | 09 |
| `wg.Add(1)` | Increment WaitGroup | 16 |
| `sem <- struct{}{}` | Acquire semaphore slot | 17 |
| `go func(r policyRow) {...}(row)` | Goroutine with closure | 14 |
| `defer wg.Done()` | Defer + WaitGroup | 09, 16 |
| `defer func() { <-sem }()` | Release semaphore | 17 |
| `callV3Api(...)` | HTTP request, JSON parsing | 20, 19 |
| `mu.Lock(); successCount++; mu.Unlock()` | Protected counter | 16 |
| `writeJSON(outPath, out)` | Marshal + file write | 19, 18 |
| `wg.Wait()` | Wait for completion | 16 |

## `internal/policy_loader/loader.go`

| Concept | Topic |
|---|---|
| `type Loader struct {...}` | Struct with many fields | 05 |
| `sync.Once` fields | Lazy caching | 23 |
| `*sql.Tx` field | Database transaction | 21 |
| `func (l *Loader) BeginSyncTx()` | Pointer receiver method | 06 |
| `func NewLoader(...) (*Loader, error)` | Constructor pattern | 06 |
| `l.syncTx.Prepare(pq.CopyIn(...))` | Bulk insert | 21 |
| `filepath.WalkDir(...)` | Directory traversal | 18 |
| `json.Marshal / Unmarshal` | JSON handling | 19 |
| Semaphore + WaitGroup in `readCustomPoliciesFromDirs` | Parallel processing | 14, 16, 17 |
| `strings.ToLower`, `strings.Split`, etc. | String manipulation | 13 |
| Maps for lookups | Maps | 12 |
| Slices for collections | Slices | 11 |

## `internal/policy_loader/config.go`

| Concept | Topic |
|---|---|
| `yaml` struct tags | Configuration binding | 22 |
| `flag.StringVar` / `flag.Parse()` | Command-line flags | 22 |
| `const DefaultConfigPath = "..."` | Constants | 03 |
| Methods on config struct | Methods | 06 |
