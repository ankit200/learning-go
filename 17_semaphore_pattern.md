# 17 — Semaphore pattern

## The problem

You have 100 tasks to run concurrently, but you don't want to hit an API or database with all 100 at once. You need to limit to N concurrent goroutines.

## The pattern: buffered channel as semaphore

A buffered channel with capacity N acts as a semaphore — it only allows N goroutines to proceed at once:

```go
threads := 5
sem := make(chan struct{}, threads)
var wg sync.WaitGroup

for _, row := range rows {
    wg.Add(1)
    sem <- struct{}{}    // acquire — blocks if 5 goroutines are already running
    go func(r policyRow) {
        defer wg.Done()
        defer func() { <-sem }()    // release — frees a slot

        // do work...
    }(row)
}

wg.Wait()
```

## How it works

1. `sem <- struct{}{}` — tries to put a value into the channel. If the channel is full (5 items), it **blocks** until a slot opens.
2. `<-sem` — removes a value from the channel, freeing a slot for the next goroutine.

The channel buffer acts as a pool of permits — exactly like Java's `Semaphore`.

## `struct{}{}` — the empty value

`struct{}` is a type that takes zero bytes of memory. `struct{}{}` is its literal value. We use it because we don't care about the value — only the act of sending/receiving matters.

## Full example from your code

```go
sem := make(chan struct{}, threads)
var wg sync.WaitGroup
var mu sync.Mutex
successCount, failCount := 0, 0

for _, row := range rows {
    wg.Add(1)
    sem <- struct{}{}    // acquire slot
    go func(r policyRow) {
        defer wg.Done()
        defer func() { <-sem }()    // release slot

        recommendation, err := callV3Api(baseUrl, token, r)
        if err != nil {
            mu.Lock()
            failCount++
            mu.Unlock()
            return
        }

        mu.Lock()
        successCount++
        mu.Unlock()
    }(row)
}

wg.Wait()
```

## The three pieces working together

| Component | Purpose |
|---|---|
| `sem` (buffered channel) | Limits max concurrency to N |
| `wg` (WaitGroup) | Waits for all goroutines to finish |
| `mu` (Mutex) | Protects shared counters from race conditions |

## Alternative: semaphore inside the goroutine

Some code acquires inside the goroutine instead of before it:

```go
for _, item := range items {
    wg.Add(1)
    go func(item Item) {
        defer wg.Done()
        sem <- struct{}{}        // acquire inside
        defer func() { <-sem }()

        // do work...
    }(item)
}
```

Difference: this spawns all goroutines immediately (they wait on the semaphore), while the first approach blocks the loop from spawning new goroutines. Both limit concurrency to N.
