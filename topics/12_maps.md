# 12 — Maps

## What is a map?

A map is a key-value data structure — Go's built-in hash map.

## Declaring maps

```go
idx := map[string]int{}                          // empty map (literal)
builtinPoliciesMap := make(map[string]BuiltinPolicyDefinition)  // using make
```

## Adding entries

```go
idx[strings.TrimSpace(col)] = i
builtinPoliciesMap[key] = builtInPolicy
```

## Reading entries

```go
value := idx["policy_id"]
```

If the key doesn't exist, you get the **zero value** of the value type (0 for int, "" for string, nil for pointers).

## Checking if a key exists

```go
if _, ok := idx[required]; !ok {
    return nil, fmt.Errorf("missing column %q in CSV", required)
}
```

The second return value `ok` is a bool — `true` if key exists, `false` if not. This is called the "comma ok" idiom.

## Iterating

```go
for key, value := range frameworkMap {
    fmt.Println(key, value)
}
```

**Important:** Map iteration order is random in Go — not insertion order, not sorted.

## Map of slices

```go
providerSets := make(map[string]map[string]struct{})

index := make(map[string][]string)
index[d.Name()] = append(index[d.Name()], path)
```

## Deleting a key

```go
delete(myMap, "someKey")
```

## Zero value of a map

```go
var m map[string]int    // nil map
m["key"] = 1            // PANIC — cannot write to nil map
```

Always initialize with `make()` or a literal before writing:

```go
m := make(map[string]int)
m["key"] = 1    // fine
```

Reading from a nil map is safe (returns zero value), but writing panics.

## `struct{}` as map value (sets)

When you only care about keys (set behavior), use `struct{}{}` as value — it takes zero memory:

```go
seen := make(map[string]struct{})
seen["aws"] = struct{}{}

if _, exists := seen["aws"]; exists {
    // it's in the set
}
```
