# 10 — Error handling

## No exceptions in Go

Go has no `try/catch`. Instead, functions return errors as values — typically as the last return value.

## Multiple return values

Functions can return more than one value:

```go
func loadCsv(path string) ([]policyRow, error) {
    f, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    // ...
    return rows, nil
}
```

The caller checks the error immediately:

```go
rows, err := loadCsv(cfg.PoliciesDataCsvPath)
if err != nil {
    log.Fatalf("failed to load CSV: %v", err)
}
```

This pattern — `result, err := someFunc()` followed by `if err != nil` — is the most common pattern in Go.

## The `error` interface

`error` is a built-in interface with one method:

```go
type error interface {
    Error() string
}
```

Any type with an `Error() string` method satisfies it.

## Creating errors

**Simple error:**
```go
return fmt.Errorf("domains not found")
```

**Wrapping errors** — adds context while preserving the original:
```go
return fmt.Errorf("read releases from file error: %w", err)
```

The `%w` verb wraps the original error. You can later unwrap it to check the root cause.

## `nil` means no error

```go
return result, nil    // success — no error
```

## Common patterns

**Fatal — stop the program:**
```go
if err != nil {
    log.Fatal("Initialization failure")
}
```

**Return the error — let the caller handle it:**
```go
if err != nil {
    return fmt.Errorf("marshal request body: %w", err)
}
```

**Log and continue:**
```go
if err != nil {
    log.Printf("ERROR [%s]: %v", r.policyId, err)
    return
}
```

## Named return values (less common)

```go
func divide(a, b float64) (result float64, err error) {
    if b == 0 {
        err = fmt.Errorf("division by zero")
        return
    }
    result = a / b
    return
}
```

The return values are named and pre-initialized to zero values. A bare `return` sends them back.
