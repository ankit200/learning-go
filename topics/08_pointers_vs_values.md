# 08 — Passing data: pointers vs values

## The default: Go copies everything

When you pass a variable to a function, Go makes a **copy**:

```go
func modify(row policyRow) {
    row.cloudType = "azure"   // modifies the COPY
}

original := policyRow{cloudType: "aws"}
modify(original)
// original.cloudType is still "aws"
```

## Pointers — opting into references

A pointer holds the memory address of a value. Two operators:

- `&` — "give me the address of this value"
- `*` — "give me the value at this address"

```go
x := 42
p := &x          // p is a pointer to x (type: *int)
fmt.Println(*p)  // 42 — dereference to get the value
*p = 100         // modify x through the pointer
fmt.Println(x)   // 100
```

## Passing a pointer to a function

```go
func modify(row *policyRow) {
    row.cloudType = "azure"   // modifies the ORIGINAL
}

original := policyRow{cloudType: "aws"}
modify(&original)            // pass the address
// original.cloudType is now "azure"
```

Go automatically dereferences for struct field access — no need to write `(*row).cloudType`.

## `&` vs `*` in signatures

- `*policyRow` — the **type**: "a pointer to policyRow" (used in function signatures and type declarations)
- `&original` — the **operation**: "get the address of this variable" (used when calling)
- `*row` — the **operation**: "get the value this pointer points to"

`&` never appears in function signatures or type definitions — only when taking an address.

## When to use pointers

- Need to modify the original
- Struct is large (avoid expensive copies)
- Represent "no value" — a pointer can be `nil`
- Consistency — if some methods use pointer receivers, all should

## When values are fine

- Small structs (few fields)
- Don't need to modify the original
- Want guaranteed immutability

## `nil` pointers

A pointer that points to nothing:

```go
var p *policyRow    // p is nil

// Accessing fields on nil pointer → PANIC
p.cloudType         // runtime crash
```

Always check:

```go
if p != nil {
    fmt.Println(p.cloudType)
}
```

## Why `NewApplication` returns a pointer

```go
func NewApplication(cfg ApplicationConfig) (*Application, error) {
    return &Application{config: cfg}, nil
}
```

`&Application{...}` creates the struct and immediately returns its address. Caller gets a pointer — can call methods on it and share the same instance.
