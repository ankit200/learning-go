# 14 — Goroutines

## What is a goroutine?

A goroutine is a lightweight thread managed by the Go runtime. They're extremely cheap — you can spawn thousands without issues.

## Starting a goroutine

Add `go` before a function call:

```go
go func(r policyRow) {
    // this runs concurrently
    recommendation, err := callV3Api(baseUrl, token, r)
    // ...
}(row)
```

The `go` keyword launches the function in a new goroutine. Execution continues immediately in the calling code — it doesn't wait.

## Goroutines with closures

The function passed to `go` can be an anonymous function (closure):

```go
for _, row := range rows {
    go func(r policyRow) {
        // r is a copy, safe to use
        fmt.Println(r.policyId)
    }(row)   // pass row as argument to avoid closure capture issues
}
```

**Important:** Pass loop variables as function arguments. If you capture `row` directly from the loop, all goroutines may see the same (last) value.

## Goroutines are not OS threads

- OS threads: heavy (~1MB stack), limited by OS
- Goroutines: lightweight (~2KB stack), managed by Go's scheduler, can have millions

The Go runtime multiplexes goroutines onto a smaller number of OS threads.

## The problem: `main` doesn't wait

```go
func main() {
    go doWork()
    // main exits immediately — goroutine may not finish!
}
```

If `main()` returns, all goroutines are killed. You need synchronization (WaitGroup, channels) to wait for them — covered in Topics 15 and 16.

## `runtime.NumCPU()`

Get the number of available CPU cores (useful for tuning parallelism):

```go
sem := make(chan struct{}, runtime.NumCPU())
```
