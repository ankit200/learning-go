# 11 — Slices

## What is a slice?

A slice is Go's dynamic array. Unlike arrays (fixed size), slices can grow and shrink.

## Declaring slices

```go
var rows []policyRow                    // nil slice (zero value)
policies := []string{"aws", "azure"}   // slice literal
data := make([][]interface{}, 0, 100)  // empty slice with capacity 100
```

## `append` — adding elements

```go
rows = append(rows, policyRow{policyId: "POL-001"})
```

`append` returns a new slice — you must assign it back. The underlying array may be reallocated if capacity is exceeded.

## `len` and `cap`

- `len(rows)` — number of elements currently in the slice
- `cap(rows)` — total capacity before reallocation is needed

## Iterating

```go
for i, row := range rows {
    fmt.Println(i, row.policyId)
}
```

## Slice of structs

```go
var allCustomPolicyFiles []CustomPolicyFile

allCustomPolicyFiles = append(allCustomPolicyFiles, CustomPolicyFile{
    PolicyFile:      file,
    IsLatestVersion: cp.IsLatestVersion,
    Group:           cp.Group,
})
```

## Pre-allocating with `make`

When you know the approximate size, pre-allocate to avoid repeated reallocations:

```go
customPolicies := make([]Policy, 0, len(allCustomPolicyFiles))
```

- First arg: type
- Second arg: initial length (0 = empty)
- Third arg: capacity (pre-allocated space)

## Nil slice vs empty slice

```go
var s []string       // nil slice — len=0, cap=0, s == nil is true
s := []string{}      // empty slice — len=0, cap=0, s == nil is false
s := make([]string, 0)  // same as empty slice
```

All three have `len(s) == 0`. JSON marshaling: nil → `null`, empty → `[]`.

## Slicing (sub-slices)

```go
parts := strings.Split(policyId, "/")
name := parts[len(parts)-1]    // last element
```

```go
s := []int{1, 2, 3, 4, 5}
sub := s[1:3]    // [2, 3] — start inclusive, end exclusive
```
