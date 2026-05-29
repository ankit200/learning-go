# 16 — sync.WaitGroup & Mutex

## `sync.WaitGroup` — waiting for goroutines to finish

A WaitGroup waits for a collection of goroutines to complete.

Three methods:
- `Add(n)` — increment the counter by n
- `Done()` — decrement the counter by 1
- `Wait()` — block until counter reaches 0

```go
var wg sync.WaitGroup

for _, row := range rows {
    wg.Add(1)
    go func(r policyRow) {
        defer wg.Done()
        // do work...
    }(row)
}

wg.Wait()    // blocks until all goroutines call Done()
```

**Rules:**
- Call `Add()` before starting the goroutine (not inside it)
- Call `Done()` inside the goroutine (usually with `defer`)
- Call `Wait()` in the main goroutine

## `sync.Mutex` — protecting shared data

When multiple goroutines read/write the same variable, you need a mutex to prevent race conditions:

```go
var mu sync.Mutex
successCount := 0

go func() {
    mu.Lock()
    successCount++
    mu.Unlock()
}()
```

From your code:

```go
var mu sync.Mutex
successCount, failCount := 0, 0

go func(r policyRow) {
    defer wg.Done()
    // ... do work ...

    mu.Lock()
    successCount++
    mu.Unlock()
}(row)
```

## `defer` with Lock

Common pattern — ensures unlock even if the function panics:

```go
mu.Lock()
defer mu.Unlock()
policies = append(policies, newPolicy)
```

## `sync.Once` — run something exactly once

Guarantees a function is executed only once, even if called from multiple goroutines:

```go
var once sync.Once

once.Do(func() {
    // this runs exactly once, no matter how many goroutines call it
    l.cachedBuiltinDefs, l.cachedBuiltinDefsErr = utils.ReadJsonFiles[BuiltinPolicyDefinition](path)
})
```

From your `loader.go` — used for lazy caching:

```go
func (l *Loader) getBuiltinPolicyDefinitions() ([]BuiltinPolicyDefinition, error) {
    l.onceBuiltinDefs.Do(func() {
        l.cachedBuiltinDefs, l.cachedBuiltinDefsErr = utils.ReadJsonFiles[BuiltinPolicyDefinition](l.cfg.BuiltinPolicyMetadataFilePath)
    })
    return l.cachedBuiltinDefs, l.cachedBuiltinDefsErr
}
```

## `sync.RWMutex` — multiple readers, single writer

When reads are far more frequent than writes:

```go
var rwMu sync.RWMutex

// Multiple goroutines can read simultaneously
rwMu.RLock()
value := sharedMap[key]
rwMu.RUnlock()

// Only one goroutine can write
rwMu.Lock()
sharedMap[key] = newValue
rwMu.Unlock()
```
