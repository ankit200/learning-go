# 18 — File I/O

## Opening and reading a file

```go
f, err := os.Open(path)
if err != nil {
    return nil, err
}
defer f.Close()
```

`os.Open` returns a file handle. Always `defer f.Close()` immediately after opening.

## Reading entire file into memory

```go
byteValue, err := io.ReadAll(f)
// or
byteValue, err := os.ReadFile(path)    // opens, reads, closes in one call
```

`os.ReadFile` is a convenience — it handles open/close for you.

## Writing a file

```go
err := os.WriteFile(path, data, 0644)
```

- First arg: file path
- Second arg: `[]byte` content
- Third arg: file permissions (0644 = owner read/write, others read)

## Creating directories

```go
if err := os.MkdirAll(outputDir, 0755); err != nil {
    log.Fatalf("failed to create output dir: %v", err)
}
```

`MkdirAll` creates the directory and all parents (like `mkdir -p`).

## Reading a CSV file

```go
f, err := os.Open(path)
if err != nil {
    return nil, err
}
defer f.Close()

r := csv.NewReader(f)
header, err := r.Read()    // first row

for {
    rec, err := r.Read()
    if err == io.EOF {
        break
    }
    if err != nil {
        return nil, err
    }
    // process rec ([]string)
}
```

## Reading directory contents

```go
files, err := os.ReadDir(dirPath)
if err != nil {
    return nil, err
}

for _, file := range files {
    fmt.Println(file.Name())       // filename
    fmt.Println(file.IsDir())      // is it a directory?
}
```

## Walking a directory tree

```go
filepath.WalkDir(basePath, func(path string, d os.DirEntry, err error) error {
    if err != nil || d.IsDir() {
        return nil
    }
    if strings.HasSuffix(d.Name(), ".rego") {
        // process file
    }
    return nil
})
```

Recursively visits every file and directory. The callback is called for each entry.

## `filepath` package

Path manipulation that works cross-platform:

```go
filepath.Join(outputDir, fileName)     // joins with correct separator
filepath.Base(dirPath)                 // last element of path
filepath.Ext(fileName)                 // ".json"
filepath.ToSlash(dirPath)              // converts \ to / (for Windows)
```

## Environment variables

```go
value := os.Getenv("CI_JOB_NAME")     // read env var (empty string if not set)
```
