# 13 — Strings & string manipulation

## Strings are immutable

Once created, a string cannot be changed. Operations return new strings.

## The `strings` package

Most string operations live in the `strings` standard library package:

```go
import "strings"
```

**Common functions:**

```go
strings.ToLower("AWS")                    // "aws"
strings.TrimSpace("  hello  ")            // "hello"
strings.Contains(lower, "_aws_")          // true/false
strings.HasPrefix(token, "Bearer ")       // true/false
strings.HasSuffix(name, ".json")          // true/false
strings.Split(policyId, "/")              // []string{"a", "b", "c"}
strings.Join(parts[:i], "/")              // "a/b"
strings.ReplaceAll(resourceType, "/", "_") // replace all occurrences
strings.TrimSuffix(file.Name(), ".json")  // remove suffix
strings.EqualFold("AWS", "aws")           // case-insensitive equal
```

## `fmt.Sprintf` — formatted strings

Like Java's `String.format()`:

```go
url := fmt.Sprintf("%s/api/recommendation/v3/policy/%s?cloudprovider=%s",
    baseUrl, row.policyId, row.cloudProvider())

msg := fmt.Sprintf("HTTP %d: %s", resp.StatusCode, body)
```

Common verbs:
- `%s` — string
- `%d` — integer
- `%v` — default format (works for any type)
- `%w` — wrap error (only in `fmt.Errorf`)
- `%q` — quoted string

## `fmt.Errorf` — creating error messages

```go
return fmt.Errorf("missing column %q in CSV", required)
return fmt.Errorf("marshal request body: %w", err)
```

## String concatenation

**Simple `+` operator:**
```go
name := r.policyId + "_" + r.cloudProvider()
```

**`strings.Builder`** — efficient for building strings in a loop:
```go
var b strings.Builder
for _, item := range items {
    b.WriteString(item)
    b.WriteString(", ")
}
result := b.String()
```

## Converting between types

```go
import "strconv"

s := strconv.Itoa(42)        // int to string: "42"
n, err := strconv.Atoi("42") // string to int: 42
```

## String comparison

```go
if name == "aws" { ... }                    // exact match
if strings.EqualFold(parts[2], "custom") { ... }  // case-insensitive
```
