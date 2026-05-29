# 21 — Database (Postgres)

## Connecting

```go
import "database/sql"
import _ "github.com/lib/pq"    // blank import — registers the postgres driver

db, err := sql.Open("postgres", connectionString)
if err != nil {
    log.Fatal(err)
}
defer db.Close()
```

The blank import (`_`) runs the driver's `init()` function which registers itself with `database/sql`.

## Transactions

```go
tx, err := db.Begin()
if err != nil {
    return err
}

// do work with tx...

err = tx.Commit()
if err != nil {
    tx.Rollback()
    return err
}
```

From your code — wrapping an entire sync in one transaction:

```go
func (l *Loader) BeginSyncTx() error {
    tx, err := l.pgConnection.DB.Begin()
    if err != nil {
        return fmt.Errorf("begin sync transaction: %w", err)
    }
    l.syncTx = tx
    return nil
}

func (l *Loader) CommitSyncTx() error {
    err := l.syncTx.Commit()
    l.syncTx = nil
    return err
}
```

## Querying a single row

```go
var exists bool
err := tx.QueryRow(`
    SELECT EXISTS (
        SELECT FROM information_schema.tables
        WHERE table_name = $1
    )`, tableName).Scan(&exists)
```

- `$1` — parameterized placeholder (prevents SQL injection)
- `.Scan(&exists)` — reads the result into the variable

## Executing statements (no result rows)

```go
_, err = tx.Exec(query)
```

## Bulk insert with COPY (PostgreSQL-specific)

Much faster than individual INSERTs for large datasets:

```go
import "github.com/lib/pq"

stmt, err := tx.Prepare(pq.CopyIn(table, columns...))
if err != nil {
    return err
}

for _, row := range data {
    _, err := stmt.Exec(row...)
    if err != nil {
        stmt.Close()
        return err
    }
}

// Flush buffered data
_, err = stmt.Exec()
stmt.Close()
```

From your code:

```go
func (l *Loader) CopyData(table string, columns []string, data [][]interface{}) error {
    stmt, err := l.syncTx.Prepare(pq.CopyIn(table, columns...))
    // ... exec each row ...
    // ... flush and close ...
}
```

## INSERT with ON CONFLICT (upsert)

```go
sqlStatement := `
    INSERT INTO terms_and_conditions (id, term_text, create_at)
    VALUES ($1, $2, $3)
    ON CONFLICT (id)
    DO UPDATE SET term_text = EXCLUDED.term_text, last_update_at = current_timestamp
    RETURNING id
`
var id string
err := tx.QueryRow(sqlStatement, item.Id, text, time.Now().UTC()).Scan(&id)
```

## The `...` (variadic spread)

```go
pq.CopyIn(table, columns...)    // spreads []string into individual args
stmt.Exec(row...)               // spreads []interface{} into individual args
```
