# 24 — Logging

## Standard `log` package

Go's built-in logging — simple but limited:

```go
import "log"

log.Println("server started")                    // with timestamp
log.Printf("Loaded %d rows from CSV", len(rows)) // formatted
log.Fatal("Initialization failure")              // logs + os.Exit(1)
log.Fatalf("failed to load CSV: %v", err)        // formatted + exit
```

`log.Fatal` and `log.Fatalf` log the message and immediately terminate the program.

## Structured logging with `zap`

Your codebase uses Uber's `zap` library — high-performance structured logging:

```go
import "go.uber.org/zap"

logger, _ := zap.NewProduction()
defer logger.Sync()

logger.Info("Loading tenant metadata",
    zap.String("filePath", tenantMetadataFilePath),
    zap.String("environment", environment),
)

logger.Error("failed to open policy file",
    zap.String("file", file.Name()),
    zap.Error(err),
)

logger.Warn("Some builtin policies were skipped",
    zap.Int("skipped", skippedCount),
    zap.Int("loaded", len(policies)),
)
```

## Log levels

```go
logger.Debug(...)   // detailed debugging
logger.Info(...)    // general information
logger.Warn(...)    // something unexpected but not fatal
logger.Error(...)   // something failed
logger.Fatal(...)   // something failed + os.Exit(1)
```

## Structured fields with `zap`

Instead of formatting strings, you attach typed fields:

```go
zap.String("key", value)       // string field
zap.Int("count", 42)           // integer field
zap.Duration("time", elapsed)  // duration field
zap.Error(err)                 // error field (key is automatically "error")
zap.Bool("enabled", true)      // boolean field
```

Output is JSON — great for log aggregation systems:
```json
{"level":"info","msg":"Loading tenant metadata","filePath":"/data/tenant.json","environment":"dev"}
```

## Timing operations

```go
s := time.Now()
err = l.saveAllPoliciesToDB(policies)
l.logger.Info("Time taken to save all policies to DB",
    zap.Duration("time", time.Since(s)),
)
```

## Logger as a struct field

Pass the logger when constructing objects — don't use globals:

```go
type Loader struct {
    logger *zap.Logger
    // ...
}

func NewLoader(logger *zap.Logger, ...) (*Loader, error) {
    return &Loader{
        logger: logger,
    }, nil
}
```

This makes testing easier — you can inject a no-op logger in tests.
