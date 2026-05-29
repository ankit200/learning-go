# 01 — Package, main & running a program

## `package`

Every Go file starts with a `package` declaration. It tells Go which package this file belongs to.

```go
package main
```

There are two kinds:
- `package main` — this is an **executable** program
- Any other name (e.g. `package policyloader`) — this is a **library**, importable by other code but not runnable on its own

## `func main()`

The entry point of your program. When you run the program, execution starts here.

```go
func main() {
    cfg := policyloader.NewApplicationConfig()
    app, err := policyloader.NewApplication(cfg)
    if err != nil {
        log.Fatal("Initialization failure", zap.Error(err))
    }
    app.Run()
}
```

Rules:
- Must be in a file with `package main`
- Takes no arguments — command-line args are handled separately via `os.Args` or the `flag` package
- No return value — to exit with a non-zero status, you call `os.Exit(1)`

> **Java note:** Similar to `public static void main(String[] args)`, but no class wrapping it — it's a standalone function at the package level.

## `go run` vs `go build`

- `go run main.go` — compiles and runs in one step. The binary is temporary and thrown away. Great for development.
- `go build -o myapp` — compiles to a **standalone native binary**. No runtime needed on the target machine — just copy and run.

## One `main()` per directory

In Go, one directory = one package. Since you can only have one `func main()` per package, multiple executables need separate directories:

```
policy_db_sync/cmd/
├── generate_recommendations/main.go   ← executable 1
└── policy_loader/main.go              ← executable 2
```

Both say `package main`, both have `func main()`. They work because they're in different directories.
