# 03 — Variables, types & zero values

## Declaring variables

**Short declaration (`:=`)** — most common inside functions:

```go
threads := 5
cfg := policyloader.NewApplicationConfig()
```

Type is inferred from the right side.

**`var` declaration** — used at package level or when declaring without assigning:

```go
var err error
var name string = "hello"
```

You cannot use `:=` outside a function — only `var` works at package level.

## Basic types

| Type | Example | Zero value |
|---|---|---|
| `string` | `"hello"` | `""` (empty string) |
| `int` | `42` | `0` |
| `float64` | `3.14` | `0.0` |
| `bool` | `true` | `false` |

## Zero values

Every variable has a default value if not explicitly assigned. No `null` for basic types.

- `string` → `""`
- `int` → `0`
- `bool` → `false`
- pointers, slices, maps, interfaces → `nil`

```go
var count int      // count is 0
var name string    // name is ""
```

Zero values apply everywhere — including local variables.

## Type inference

Go figures out the type from the value:

```go
threads := 5              // int
name := "policy"          // string
active := true            // bool
ratio := 3.14             // float64
```

## Multiple assignment

Functions can return multiple values, captured like this:

```go
app, err := policyloader.NewApplication(cfg)
rows, err := loadCsv(cfg.PoliciesDataCsvPath)
```

## Constants

Declared with `const` — value must be known at compile time:

```go
const maxRetries = 3
const baseURL = "https://api.example.com"
```
