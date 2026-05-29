# 09 — Control flow

## `if`

No parentheses around the condition:

```go
if threads <= 0 {
    threads = 5
}
```

`if-else`:

```go
if err != nil {
    log.Fatal(err)
} else {
    fmt.Println("success")
}
```

**Init statement** — declare a variable scoped to the `if` block:

```go
if err := doSomething(); err != nil {
    log.Fatal(err)
}
// err doesn't exist here
```

## `for` — Go's only loop

No `while`, no `do-while`. Everything is `for`:

**Classic loop:**
```go
for i := 0; i < 10; i++ {
    fmt.Println(i)
}
```

**While-style:**
```go
for count < 100 {
    count++
}
```

**Infinite loop:**
```go
for {
    // runs forever until break or return
}
```

## `range` — iterating over collections

Used with `for` to iterate slices, maps, strings:

```go
for i, row := range rows {
    fmt.Println(i, row.policyId)
}
```

Don't need the index:

```go
for _, row := range rows {
    fmt.Println(row.policyId)
}
```

Only need the index:

```go
for i := range rows {
    fmt.Println(i)
}
```

## `switch`

No `break` needed — Go stops after the matching case automatically:

```go
switch strings.ToLower(r.cloudType) {
case "aws":
    return "aws"
case "azure":
    return "azure"
default:
    return "unknown"
}
```

Switch without a value (acts like if-else chain):

```go
switch {
case threads > 10:
    fmt.Println("too many")
case threads > 5:
    fmt.Println("moderate")
default:
    fmt.Println("ok")
}
```

## `defer`

Schedules a function call to run when the current function returns:

```go
file, err := os.Open("data.csv")
if err != nil {
    log.Fatal(err)
}
defer file.Close()    // runs when this function exits

// ... use file ...
```

Multiple defers execute in LIFO order (last defer runs first).
