# 22 — Configuration

## YAML config bound to a struct

Define a struct with `yaml` tags:

```go
type ApplicationConfig struct {
    LoggerConfig                        common.LoggerConfig `yaml:"loggerConfig,omitempty"`
    PostgresConfig                      postgres.Config     `yaml:"postgresConfig,omitempty"`
    ReleaseMetadataDirPath              string              `yaml:"releaseMetadataDirPath,omitempty"`
    PolicyDefinitionsDirPaths           []string            `yaml:"policyDefinitionsDirPaths,omitempty"`
    RecommendationApiBaseUrl            string              `yaml:"recommendationApiBaseUrl,omitempty"`
    RecommendationApiThreads            int                 `yaml:"recommendationApiThreads,omitempty"`
}
```

The YAML file maps directly to this struct:

```yaml
loggerConfig:
  level: info
postgresConfig:
  host: localhost
  port: 5432
releaseMetadataDirPath: "./data/releases"
policyDefinitionsDirPaths:
  - "./policies/azure"
  - "./policies/aws"
recommendationApiThreads: 5
```

## Reading the config

```go
func NewApplicationConfig() ApplicationConfig {
    var configPath string
    flag.StringVar(&configPath, "config", DefaultConfigPath, "path to config file")
    flag.Parse()

    var config ApplicationConfig
    err := common.ReadYamlConfig(configPath, &config)
    if err != nil {
        log.Fatalf("Error reading YAML config: %v", err)
    }
    return config
}
```

## Command-line flags with `flag` package

```go
import "flag"

var configPath string
flag.StringVar(&configPath, "config", DefaultConfigPath, "path to config file")
flag.Parse()
```

- `"config"` — the flag name (used as `-config path/to/file`)
- `DefaultConfigPath` — default value if flag not provided
- `"path to config file"` — help text

Run with: `go run main.go -config my_config.yaml`

## `os.Args` — raw command-line arguments

```go
args := os.Args        // []string, first element is the program name
fmt.Println(args[0])   // "./my-program"
fmt.Println(args[1])   // first argument
```

`flag` package is preferred over raw `os.Args` for structured argument parsing.

## Constants for defaults

```go
const (
    DefaultConfigPath = "internal/config_files/policy_loader.yaml"
)
```

## Nested config structs

Configs can embed other config structs for organization:

```go
type ApplicationConfig struct {
    LoggerConfig   common.LoggerConfig `yaml:"loggerConfig,omitempty"`
    PostgresConfig postgres.Config     `yaml:"postgresConfig,omitempty"`
}
```

Each nested struct has its own yaml tags.

## `omitempty` tag option

```go
`yaml:"dbHost,omitempty"`
```

When marshaling: omits the field if it's the zero value.
When unmarshaling: if the key is missing from YAML, the field keeps its zero value.
