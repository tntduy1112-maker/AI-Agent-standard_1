# Go Conventions

> Go-specific coding standards and patterns. Follows [Effective Go](https://go.dev/doc/effective_go) and [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments).

---

## Naming Conventions

### Packages
```go
// Package names: short, lowercase, no underscores
package user       // ✅
package userservice // ❌ userService
package user_repo   // ❌ underscores
```

### Variables & Functions
```go
// camelCase for private, PascalCase for exported
var userCount int          // private
var UserCount int          // exported (public)

func getUserById() {}      // private
func GetUserById() {}      // exported (public)

// Acronyms: all caps
var userID int             // ✅
var userId int             // ❌
var httpClient *http.Client // ✅
```

### Interfaces
```go
// Single-method interfaces: method name + "er"
type Reader interface { Read(p []byte) (n int, err error) }
type Validator interface { Validate() error }

// Multi-method interfaces: descriptive noun
type UserRepository interface {
    FindById(id int) (*User, error)
    Create(user *User) error
}
```

### Constants
```go
// Use iota for enums
const (
    StatusPending = iota
    StatusActive
    StatusInactive
)

// Exported constants: PascalCase
const MaxRetries = 3
const DefaultTimeout = 30 * time.Second
```

---

## Error Handling

### Always Handle Errors
```go
// ✅ Handle error
result, err := doSomething()
if err != nil {
    return fmt.Errorf("doSomething failed: %w", err)
}

// ❌ Never ignore errors
result, _ := doSomething() // BAD
```

### Error Wrapping
```go
// Wrap errors with context
if err != nil {
    return fmt.Errorf("failed to create user %s: %w", email, err)
}

// Check specific errors
if errors.Is(err, sql.ErrNoRows) {
    return nil, ErrUserNotFound
}
```

### Custom Errors
```go
// Define sentinel errors
var (
    ErrUserNotFound = errors.New("user not found")
    ErrInvalidInput = errors.New("invalid input")
)

// Or use custom error types
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("%s: %s", e.Field, e.Message)
}
```

---

## Struct Design

### Field Order
```go
// Order: exported first, then private, grouped logically
type User struct {
    // Exported fields
    ID        int       `json:"id"`
    Email     string    `json:"email"`
    CreatedAt time.Time `json:"created_at"`

    // Private fields
    passwordHash string
    isDeleted    bool
}
```

### Struct Tags
```go
// JSON: snake_case
type User struct {
    ID        int    `json:"id"`
    Email     string `json:"email"`
    FullName  string `json:"full_name"`
    IsActive  bool   `json:"is_active"`
}

// Validation: binding tags for Gin
type LoginRequest struct {
    Email    string `json:"email" binding:"required,email,max=255"`
    Password string `json:"password" binding:"required,min=6,max=128"`
}
```

### Constructor Functions
```go
// Use New* functions for initialization
func NewUserService(repo UserRepository, cache *redis.Client) *UserService {
    return &UserService{
        repo:  repo,
        cache: cache,
    }
}
```

---

## Function Design

### Parameters
```go
// 2-3 parameters max; use struct for more
// ✅ Good
func CreateUser(email, password string) (*User, error)

// ✅ Use options struct for many params
type CreateUserOptions struct {
    Email    string
    Password string
    FullName string
    Phone    string
}
func CreateUser(opts CreateUserOptions) (*User, error)

// ❌ Too many params
func CreateUser(email, password, fullName, phone, avatar string) (*User, error)
```

### Return Values
```go
// Return (result, error) pattern
func GetUser(id int) (*User, error) {
    user, err := repo.FindById(id)
    if err != nil {
        return nil, err
    }
    return user, nil
}

// Named return values for documentation (not for naked returns)
func ParseConfig(path string) (config *Config, err error) {
    // ...
}
```

### Defer
```go
// Use defer for cleanup
func ProcessFile(path string) error {
    f, err := os.Open(path)
    if err != nil {
        return err
    }
    defer f.Close() // Always close

    // Process file...
    return nil
}
```

---

## Concurrency

### Goroutines
```go
// Always handle goroutine lifecycle
func StartWorker(ctx context.Context) {
    go func() {
        for {
            select {
            case <-ctx.Done():
                return // Clean exit
            case job := <-jobQueue:
                process(job)
            }
        }
    }()
}
```

### Channels
```go
// Prefer buffered channels for known capacity
jobs := make(chan Job, 100)

// Close channels from sender, not receiver
close(jobs)

// Use select with default for non-blocking
select {
case msg := <-ch:
    handle(msg)
default:
    // Non-blocking fallback
}
```

### Mutex
```go
// Embed mutex in struct
type SafeCounter struct {
    mu    sync.Mutex
    count int
}

func (c *SafeCounter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.count++
}
```

---

## Project Patterns

### Dependency Injection
```go
// Inject dependencies via constructor
type UserService struct {
    repo  UserRepository
    cache *redis.Client
    log   *slog.Logger
}

func NewUserService(repo UserRepository, cache *redis.Client, log *slog.Logger) *UserService {
    return &UserService{repo: repo, cache: cache, log: log}
}
```

### Repository Pattern
```go
// Define interface in consumer package
type UserRepository interface {
    FindById(ctx context.Context, id int) (*User, error)
    FindByEmail(ctx context.Context, email string) (*User, error)
    Create(ctx context.Context, user *User) error
    Update(ctx context.Context, user *User) error
    Delete(ctx context.Context, id int) error
}
```

### Context Usage
```go
// Pass context as first parameter
func (s *UserService) GetUser(ctx context.Context, id int) (*User, error) {
    return s.repo.FindById(ctx, id)
}

// Set timeouts
ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
defer cancel()
```

---

## Testing

### Test File Naming
```go
// Same package: user_test.go
// Black-box: user_external_test.go (package user_test)
```

### Table-Driven Tests
```go
func TestValidateEmail(t *testing.T) {
    tests := []struct {
        name    string
        email   string
        wantErr bool
    }{
        {"valid email", "test@example.com", false},
        {"missing @", "testexample.com", true},
        {"empty", "", true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := ValidateEmail(tt.email)
            if (err != nil) != tt.wantErr {
                t.Errorf("ValidateEmail(%q) error = %v, wantErr %v", tt.email, err, tt.wantErr)
            }
        })
    }
}
```

### Testify Assertions
```go
import "github.com/stretchr/testify/assert"

func TestGetUser(t *testing.T) {
    user, err := service.GetUser(ctx, 1)

    assert.NoError(t, err)
    assert.NotNil(t, user)
    assert.Equal(t, "test@example.com", user.Email)
}
```

---

## Logging (slog)

```go
import "log/slog"

// Structured logging
slog.Info("user created",
    "user_id", user.ID,
    "email", user.Email,
    "duration_ms", time.Since(start).Milliseconds(),
)

// Error logging with context
slog.Error("failed to create user",
    "error", err,
    "email", email,
)
```

---

## Common Anti-Patterns

| Anti-Pattern | Fix |
|-------------|-----|
| `interface{}` everywhere | Use generics or specific types |
| Global variables | Use dependency injection |
| Naked returns | Use explicit returns |
| `panic` for errors | Return errors |
| Ignoring `context` | Pass context through call chain |
| `init()` with side effects | Use explicit initialization |
| Giant functions | Extract to smaller functions |
