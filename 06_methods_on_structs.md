# 06 — Methods on structs

## Defining a method

Methods are functions attached to a type, defined **outside** the struct:

```go
func (r policyRow) cloudProvider() string {
    switch strings.ToLower(r.cloudType) {
    case "aws":
        return "aws"
    case "azure":
        return "azure"
    default:
        return "unknown"
    }
}
```

The `(r policyRow)` part is the **receiver** — it says this method belongs to `policyRow`.

```go
row := policyRow{cloudType: "aws"}
provider := row.cloudProvider()   // "aws"
```

## Receiver — like `this` in Java

`r` is the instance the method is called on. Convention: short 1-2 letter abbreviation of the type.

## Value receiver vs pointer receiver

**Value receiver** — gets a copy. Cannot modify the original:

```go
func (r policyRow) cloudProvider() string { ... }
```

**Pointer receiver** — gets a reference. Can modify the original:

```go
func (a *Application) Run() { ... }
```

When to use which:
- **Pointer (`*Type`)** — method modifies the struct, or struct is large
- **Value (`Type`)** — method only reads data, struct is small

In practice, most methods use pointer receivers.

## Constructor pattern — `New...()`

Go has no constructors. Write a function that returns an initialized struct:

```go
func NewApplication(cfg ApplicationConfig) (*Application, error) {
    return &Application{config: cfg}, nil
}
```

Convention: `New` + type name.

## Why methods instead of plain functions?

`func (a *Application) Run()` vs `func Run(a *Application)` — both receive the same data, but methods give you:

1. **Interfaces** — a type satisfies an interface by having the right methods. Plain functions don't attach to a type, so they can't satisfy interfaces.

2. **Cleaner call syntax** — `app.Run()` groups behavior with the type. Editor can autocomplete `app.` to show available methods.

- `func Run(a *Application)` — standalone function that takes an Application
- `func (a *Application) Run()` — method that **belongs** to Application, enabling interfaces and dot-call syntax
