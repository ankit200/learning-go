# 02 — Imports

## Syntax

Single import — no parentheses needed:

```go
import "fmt"
```

Multiple imports — use parentheses (not curly braces):

```go
import (
    "fmt"
    "log"
    "net/http"
)
```

## What you're importing — a directory, not a file

In Go, a package = a directory. When you write `import "net/http"`, you're importing all `.go` files in that directory collectively. Every exported function/type from any file in that directory becomes available.

```go
policyloader "core42.ai/policy-db-sync/internal/policy_loader"
```

This imports everything from the `policy_loader/` directory and gives it the alias `policyloader`.

## Standard library vs internal/third-party

- Standard library: plain strings like `"fmt"`, `"log"`, `"net/http"` — ships with Go, no installation needed.
- Internal/third-party: full module path like `"core42.ai/policy-db-sync/internal/policy_loader"`

Convention: standard library first, blank line, then third-party/internal.

## Aliases

You can give a package a custom name:

```go
policyloader "core42.ai/policy-db-sync/internal/policy_loader"
```

Now you use `policyloader.NewApplication()` instead of the long path.

## Key rules

1. **Unused imports are a compile error** — not a warning, a hard error.
2. **No circular imports** — if A imports B, B cannot import A.
3. **Blank import** (`import _ "pkg"`) — imports for side effects only (runs `init()` but you don't call anything from it).

## Browsing source code

- In VS Code with the Go extension: Cmd+click on any function/type jumps to its source (works for standard library too).
- Online: https://pkg.go.dev — official package documentation and source browser.
