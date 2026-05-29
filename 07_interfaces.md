# 07 — Interfaces

## Defining an interface

An interface defines a set of method signatures:

```go
type Runner interface {
    Run()
}
```

Any type that has those methods automatically satisfies the interface.

## Implicit satisfaction

No `implements` keyword. Just have the methods:

```go
type Application struct {
    config ApplicationConfig
}

func (a *Application) Run() {
    // do stuff
}
```

`Application` satisfies `Runner` automatically because it has `Run()`.

## Why this matters

You can write functions that accept interfaces:

```go
func startService(r Runner) {
    r.Run()
}
```

Any type with a `Run()` method can be passed — loose coupling without inheritance.

## The empty interface — `interface{}` / `any`

An interface with zero methods. Every type satisfies it — can hold any value:

```go
var x interface{} = "hello"
var y interface{} = 42
```

`any` is an alias for `interface{}` (Go 1.18+):

```go
var x any = "hello"
```

## Type assertions

When you have an `interface{}` and need the actual type back, use a **type assertion**. It's not a method call — it's special syntax that says "unwrap the concrete value out of this interface."

```go
var x interface{} = "hello"

s := x.(string)    // extract the string out of the interface
fmt.Println(s)     // "hello"
```

If you're wrong about the type, it panics (crashes):

```go
var x interface{} = 42
s := x.(string)    // PANIC — x holds an int, not a string
```

Safe version — returns a bool instead of panicking:

```go
s, ok := x.(string)
if ok {
    fmt.Println(s)
} else {
    fmt.Println("not a string")
}
```

## Type switch

Check multiple possible types:

```go
switch v := x.(type) {
case string:
    fmt.Println("string:", v)
case int:
    fmt.Println("int:", v)
default:
    fmt.Println("unknown type")
}
```

## Common standard library interfaces

- `error` — one method: `Error() string`
- `io.Reader` — one method: `Read(p []byte) (n int, err error)`
- `io.Writer` — one method: `Write(p []byte) (n int, err error)`
- `fmt.Stringer` — one method: `String() string` (like Java's `toString()`)

Go convention: keep interfaces small (1-3 methods).
