# 19 — JSON

## Marshal — Go struct to JSON

```go
data, err := json.Marshal(myStruct)           // compact JSON
data, err := json.MarshalIndent(v, "", "  ")  // pretty-printed
```

Returns `[]byte`. Convert to string with `string(data)`.

## Unmarshal — JSON to Go struct

```go
var root map[string]interface{}
err := json.Unmarshal(respBytes, &root)
```

Pass a pointer (`&root`) — Unmarshal fills it with parsed data.

## Struct tags control JSON field names

```go
type recommendationOutput struct {
    PolicyId              string      `json:"policy_id"`
    ResourceType          string      `json:"resource_type"`
    CloudProvider         string      `json:"cloud_provider"`
    RecommendationVersion int         `json:"recommendation_version"`
    Recommendation        interface{} `json:"recommendation"`
    CreateAt              time.Time   `json:"create_at"`
}
```

Without tags, JSON keys match the Go field name exactly. Tags let you customize:
- `json:"policy_id"` — use `policy_id` as the JSON key
- `json:"name,omitempty"` — omit the field if it's the zero value
- `json:"-"` — never include in JSON

## Dynamic JSON with `interface{}`

When you don't know the JSON structure ahead of time:

```go
var root map[string]interface{}
json.Unmarshal(data, &root)

// Access nested fields with type assertions
if content, ok := root["content"]; ok {
    if contentMap, ok := content.(map[string]interface{}); ok {
        rec := contentMap["recommendation"]
    }
}
```

`interface{}` can hold any JSON value. You type-assert to get the concrete type.

## Writing JSON to a file

```go
func writeJSON(path string, v interface{}) error {
    data, err := json.MarshalIndent(v, "", "  ")
    if err != nil {
        return err
    }
    return os.WriteFile(path, data, 0644)
}
```

## Building JSON from maps

```go
bodyMap := map[string]interface{}{
    "complianceState":  "Non Compliant",
    "resourceLocation": row.resourceLocation,
}

bodyBytes, err := json.Marshal(bodyMap)
```

## JSON arrays

A JSON array maps to a Go slice:

```go
var policies []Policy
json.Unmarshal(fileBytes, &policies)
```

## `json.NewDecoder` — streaming JSON

For reading JSON from an `io.Reader` (like HTTP response body):

```go
decoder := json.NewDecoder(resp.Body)
var result MyStruct
err := decoder.Decode(&result)
```
