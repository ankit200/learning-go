# 05 — Structs

## Defining a struct

```go
type policyRow struct {
    policyId         string
    resourceType     string
    cloudType        string
    resourceLocation string
}
```

Groups related data together. Each field has a name and a type.

## Creating an instance

```go
row := policyRow{
    policyId:     "POL-001",
    resourceType: "EC2",
    cloudType:    "aws",
    resourceLocation: "us-east-1",
}
```

This is a **struct literal**. Order doesn't matter when you use field names.

### Partial initialization

Yes — you can set only some fields. Unset fields get their zero values:

```go
row := policyRow{
    policyId:  "POL-001",
    cloudType: "aws",
}
// row.resourceType is ""
// row.resourceLocation is ""
```

## Accessing fields

```go
fmt.Println(row.policyId)
row.cloudType = "azure"
```

## Zero value of a struct

All fields get their zero values if not initialized:

```go
var row policyRow
// row.policyId is ""
// row.resourceType is ""
```

## JSON/YAML tags

Metadata attached to fields that tells libraries how to map them:

```go
type ApplicationConfig struct {
    DbHost string `yaml:"dbHost"`
    DbPort int    `yaml:"dbPort"`
}

type Policy struct {
    ID   string `json:"id"`
    Name string `json:"name"`
}
```

The backtick strings are tags — like Java's `@JsonProperty("id")` annotation.

## Nesting structs

Structs can contain other structs:

```go
type Address struct {
    City    string
    Country string
}

type Person struct {
    Name    string
    Address Address
}
```

Access nested fields: `person.Address.City`
