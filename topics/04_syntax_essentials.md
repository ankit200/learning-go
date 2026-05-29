# 04 — Syntax essentials

## No semicolons

Go doesn't use semicolons. The compiler inserts them automatically.

```go
name := "policy"
fmt.Println(name)
```

## Braces rule — opening brace must be on the same line

This is enforced — won't compile otherwise:

```go
// Correct
func main() {
    // ...
}

// COMPILE ERROR
func main()
{
}
```

Applies to `if`, `for`, `func`, everything. No choice — Go has one style.

## Exported vs unexported (visibility)

The first letter of the name decides visibility. No keywords needed:

- **Uppercase** = exported (visible outside the package)
- **Lowercase** = unexported (only visible within the package)

```go
type Application struct { ... }   // exported
type policyRow struct { ... }     // unexported

func NewApplication() { ... }     // exported
func loadCsv() { ... }            // unexported
```

## Naming style

Go uses **camelCase**, not snake_case:

- Variables: `maxRetries`, `baseURL`, `policyId`
- Functions: `NewApplication`, `loadCsv`

## Formatting — `gofmt`

One official formatter. Handles tabs, spacing, alignment. No debates — everyone's code looks the same.

## Unused variables are compile errors

If you declare a variable and never use it, Go won't compile:

```go
x := 5    // COMPILE ERROR if x is never used
```

Use `_` to intentionally discard a value:

```go
_, err := someFunction()   // discard first return value
```
