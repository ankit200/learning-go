# 20 — Calling REST APIs

## The `net/http` package

Go's standard library includes a full HTTP client — no external libraries needed.

## Building a request

```go
req, err := http.NewRequest(http.MethodPost, url, bytes.NewReader(bodyBytes))
if err != nil {
    return nil, fmt.Errorf("create request: %w", err)
}
```

Arguments:
- Method: `http.MethodPost`, `http.MethodGet`, etc.
- URL: string
- Body: an `io.Reader` (or `nil` for GET)

## Setting headers

```go
req.Header.Set("Content-Type", "application/json")
req.Header.Set("Authorization", "Bearer " + token)
```

## Sending the request

```go
client := &http.Client{Timeout: 300 * time.Second}
resp, err := client.Do(req)
if err != nil {
    return nil, fmt.Errorf("http call: %w", err)
}
defer resp.Body.Close()
```

**Always** `defer resp.Body.Close()` — otherwise you leak connections.

## Reading the response

```go
respBytes, err := io.ReadAll(resp.Body)
if err != nil {
    return nil, fmt.Errorf("read response: %w", err)
}
```

## Checking status code

```go
if resp.StatusCode != http.StatusOK && resp.StatusCode != http.StatusCreated {
    return nil, fmt.Errorf("HTTP %d: %s", resp.StatusCode, string(respBytes))
}
```

Common status constants: `http.StatusOK` (200), `http.StatusCreated` (201), `http.StatusNotFound` (404).

## Parsing JSON response

```go
var root map[string]interface{}
if err := json.Unmarshal(respBytes, &root); err != nil {
    return nil, fmt.Errorf("parse response JSON: %w", err)
}
```

## Building URLs with parameters

```go
url := fmt.Sprintf("%s/api/recommendation/v3/policy/%s?cloudprovider=%s&persist=false",
    baseUrl, row.policyId, row.cloudProvider())
```

## Timeouts

```go
client := &http.Client{Timeout: 300 * time.Second}
```

Without a timeout, the client will wait forever. Always set one.

## Full pattern

```go
func callAPI(baseUrl, token string) (interface{}, error) {
    // 1. Build request body
    bodyBytes, _ := json.Marshal(requestData)

    // 2. Create request
    req, err := http.NewRequest(http.MethodPost, url, bytes.NewReader(bodyBytes))
    if err != nil {
        return nil, fmt.Errorf("create request: %w", err)
    }

    // 3. Set headers
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("Authorization", "Bearer " + token)

    // 4. Send with timeout
    client := &http.Client{Timeout: 30 * time.Second}
    resp, err := client.Do(req)
    if err != nil {
        return nil, fmt.Errorf("http call: %w", err)
    }
    defer resp.Body.Close()

    // 5. Read response
    respBytes, _ := io.ReadAll(resp.Body)

    // 6. Check status
    if resp.StatusCode != http.StatusOK {
        return nil, fmt.Errorf("HTTP %d: %s", resp.StatusCode, string(respBytes))
    }

    // 7. Parse JSON
    var result map[string]interface{}
    json.Unmarshal(respBytes, &result)
    return result, nil
}
```
