# 23 — Caching

## In-memory caching with `sync.Once`

The simplest caching pattern — compute once, return cached result on subsequent calls:

```go
type Loader struct {
    onceBuiltinDefs      sync.Once
    cachedBuiltinDefs    []BuiltinPolicyDefinition
    cachedBuiltinDefsErr error
}

func (l *Loader) getBuiltinPolicyDefinitions() ([]BuiltinPolicyDefinition, error) {
    l.onceBuiltinDefs.Do(func() {
        l.cachedBuiltinDefs, l.cachedBuiltinDefsErr = utils.ReadJsonFiles[BuiltinPolicyDefinition](l.cfg.BuiltinPolicyMetadataFilePath)
    })
    return l.cachedBuiltinDefs, l.cachedBuiltinDefsErr
}
```

The function inside `Do()` runs exactly once — all subsequent calls return the cached values immediately. Thread-safe by design.

## Caching pattern with a map

```go
type Cache struct {
    mu    sync.RWMutex
    items map[string]CacheItem
}

type CacheItem struct {
    value     interface{}
    expiresAt time.Time
}

func (c *Cache) Get(key string) (interface{}, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()
    item, ok := c.items[key]
    if !ok || time.Now().After(item.expiresAt) {
        return nil, false
    }
    return item.value, true
}

func (c *Cache) Set(key string, value interface{}, ttl time.Duration) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.items[key] = CacheItem{
        value:     value,
        expiresAt: time.Now().Add(ttl),
    }
}
```

## `sync.Map` — concurrent map without explicit locking

For caches with many goroutines reading/writing different keys:

```go
var cache sync.Map

// Store
cache.Store("key", value)

// Load
val, ok := cache.Load("key")
if ok {
    result := val.(MyType)    // type assertion needed
}

// LoadOrStore — get existing or store new
actual, loaded := cache.LoadOrStore("key", newValue)

// Delete
cache.Delete("key")
```

When to use `sync.Map` vs `map` + `sync.RWMutex`:
- `sync.Map`: keys are mostly stable, many goroutines read different keys, few writes
- `map` + `RWMutex`: general purpose, more control

## TTL (Time To Live) strategies

**Check on read (lazy expiry):**
```go
if time.Now().After(item.expiresAt) {
    delete(cache, key)
    return nil, false
}
```

**Background cleanup (active expiry):**
```go
go func() {
    ticker := time.NewTicker(1 * time.Minute)
    for range ticker.C {
        cleanExpiredEntries()
    }
}()
```

## Your codebase's approach

Your `Loader` uses `sync.Once` per data source — each JSON file is read at most once per run. This is the simplest and most effective pattern when data doesn't change during a run.
