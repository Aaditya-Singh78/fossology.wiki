# Best Practices: Overwatch

## Consistent Code Formatting
- **Use Standard Formatting Tools**: Ensure your code is formatted using `go fmt` to maintain a consistent style across the project.
- **Indentation and Spacing**: Utilize tabs for indentation and maintain clear, logical spacing for improved readability.

**Example**:
```go
func ProcessTask(input string) string {
    result := strings.TrimSpace(input)
    return result
}
```
## Naming Conventions
- **Descriptive Naming**: Use clear, descriptive names for variables, functions, and structs that reflect their purpose.
- **Consistent Exported Names**: Capitalize the first letter for public functions or structs (e.g., Initialize Queue).
- **Avoid Single-Letter Names**: Except for counters like i, j in loops.

**Example**:
```go
// Enqueue adds a new task to the queue.
func Enqueue(task Task) error {
    // Implementation
}
```
## Error Handling
- **Early Returns**: Simplify code by returning errors early to prevent nested structures.
- **Use errors.Is and errors.As**: For proper error wrapping and handling.
- **Detailed Error Context**: Provide meaningful context in error messages.

**Example**:
```go
if err := storage.Save(data); err != nil {
    return fmt.Errorf("failed to save data: %w", err)
}
```

## Effective Testing
- **Table-Driven Tests**: Use table-driven tests for better test coverage and easier addition of test cases.
- **Mock External Dependencies**: For testing functions that interact with databases or APIs.
- **Test Naming**: Follow the `TestFunctionName` pattern.

**Examples**:
```go
func TestStorageSave(t *testing.T) {
    tests := []struct {
        name     string
        input    Data
        expected error
    }{
        {"Valid data", validData, nil},
        {"Empty data", emptyData, ErrEmptyData},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := storage.Save(tt.input)
            if err != tt.expected {
                t.Errorf("expected %v, got %v", tt.expected, err)
            }
        })
    }
}
```

## Concurrency Patterns
- **Use Goroutines Carefully**: Launch goroutines for concurrent tasks but handle lifecycle management to avoid leaks.
- **Buffered Channels**: Use buffered channels when appropriate to avoid deadlocks.
- **Sync Mechanisms**: Use sync.WaitGroup for coordinated task completion.

**Examples**:
```go
var wg sync.WaitGroup
for _, item := range items {
    wg.Add(1)
    go func(it Item) {
        defer wg.Done()
        processItem(it)
    }(item)
}
wg.Wait()
```

## Logging Practices
- **Structured Logging**: Use consistent logging practices to maintain traceability (e.g., log.Printf or structured loggers like logrus).
- **Error Logging**: Log errors with context for easier debugging.

**Examples**:
```go
log.Printf("[INFO] Processing task ID: %d", taskID)
if err != nil {
    log.Printf("[ERROR] Task failed: %v", err)
}
```

## Configuration Management
- **Centralize Configuration**: Use structs to store configurations and read from environment variables using os.Getenv.
- **Default Values**: Ensure default values are provided when reading configuration settings.

**Examples**:

```go
type Config struct {
    Port    int
    DBUser  string
    DBPass  string
}

func LoadConfig() Config {
    return Config{
        Port:    getEnvAsInt("PORT", 8080),
        DBUser:  os.Getenv("DB_USER"),
        DBPass:  os.Getenv("DB_PASS"),
    }
}
```
## Dependency Management
- **Use Go Modules**: Ensure all dependencies are properly tracked and versioned with go mod.
- **Pin Versions**: Lock dependency versions to avoid unexpected updates.

**Examples**:
```go
module github.com/overwatch/project

go 1.18

require (
    github.com/stretchr/testify v1.7.1
)
```

## Documentation and Comments
- **Document Exported Functions**: Use comments for all exported functions and structs.
- **Inline Comments**: Add inline comments to explain complex logic, but use them sparingly.

**Examples**:
```go 
// SaveData persists the given data to the storage.
func SaveData(data Data) error {
    return db.Store(data)
}
```
## Clean Code Principles
- **Avoid Magic Numbers**: Replace them with named constants for better readability.
- **Keep Functions Simple**: Limit function length to improve maintainability.

**Examples**:
```go
const MaxConnections = 10

func ConnectWithRetries(retries int) error {
    for i := 0; i < retries; i++ {
        if err := tryConnect(); err == nil {
            return nil
        }
    }
    return fmt.Errorf("connection failed after %d attempts", retries)
}
```