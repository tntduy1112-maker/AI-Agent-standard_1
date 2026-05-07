# Testing Standards

## Testing Pyramid
```
         [E2E Tests]         ← Few, slow, catch integration issues
       [Integration Tests]   ← Some, test component interaction
     [Unit Tests]            ← Many, fast, test isolated logic
```

## Requirements

| Requirement | Details |
|-------------|---------|
| **Unit test coverage** | Minimum 80% (Backend), 70% (Frontend) |
| **New features** | Must have tests before merge |
| **Bug fixes** | Must have regression test |
| **CI gate** | Tests must pass before any merge |
| **Pre-commit** | Tests run on every commit |

---

## Test File Organization

### Backend (Go)
```
Backend/
├── internal/
│   ├── services/
│   │   ├── auth_service.go
│   │   └── auth_service_test.go      # Unit tests (same package)
│   ├── controllers/
│   │   ├── auth_controller.go
│   │   └── auth_controller_test.go   # Handler tests
│   └── repo/
│       ├── user_repo.go
│       └── user_repo_test.go         # Repo tests
├── tests/
│   ├── integration/                   # Integration tests
│   │   ├── auth_test.go
│   │   └── setup_test.go             # Test DB setup
│   └── fixtures/                      # Test data
│       └── users.sql
└── Makefile                          # Test commands
```

### Frontend (React + TypeScript)
```
Frontend/
├── src/
│   ├── components/
│   │   ├── Button.tsx
│   │   └── Button.test.tsx           # Component tests
│   ├── pages/
│   │   ├── Login.tsx
│   │   └── Login.test.tsx            # Page tests
│   ├── stores/
│   │   ├── auth.ts
│   │   └── auth.test.ts              # Store tests
│   └── lib/
│       ├── api.ts
│       └── api.test.ts               # Utility tests
├── tests/
│   └── e2e/                          # E2E tests
│       ├── auth.spec.ts
│       └── playwright.config.ts
└── vitest.config.ts                  # Test config
```

---

## Go Unit Test Example

```go
// internal/services/auth_service_test.go
package services

import (
    "context"
    "testing"

    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/mock"
)

// Mock repository
type MockUserRepo struct {
    mock.Mock
}

func (m *MockUserRepo) GetByEmail(ctx context.Context, email string) (*models.User, error) {
    args := m.Called(ctx, email)
    if args.Get(0) == nil {
        return nil, args.Error(1)
    }
    return args.Get(0).(*models.User), args.Error(1)
}

func TestAuthService_Login(t *testing.T) {
    tests := []struct {
        name      string
        email     string
        password  string
        mockUser  *models.User
        mockErr   error
        wantErr   bool
        errType   error
    }{
        {
            name:     "successful login",
            email:    "test@example.com",
            password: "password123",
            mockUser: &models.User{
                ID:           1,
                Email:        "test@example.com",
                PasswordHash: "$2a$12$...", // bcrypt hash of "password123"
                IsActive:     true,
            },
            wantErr: false,
        },
        {
            name:     "user not found",
            email:    "notfound@example.com",
            password: "password123",
            mockUser: nil,
            mockErr:  repo.ErrUserNotFound,
            wantErr:  true,
            errType:  ErrInvalidCredentials,
        },
        {
            name:     "account deactivated",
            email:    "inactive@example.com",
            password: "password123",
            mockUser: &models.User{
                ID:       2,
                Email:    "inactive@example.com",
                IsActive: false,
            },
            wantErr: true,
            errType: ErrAccountDeactivated,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            mockRepo := new(MockUserRepo)
            mockRepo.On("GetByEmail", mock.Anything, tt.email).Return(tt.mockUser, tt.mockErr)

            service := NewAuthService(mockRepo, jwtHelper)
            result, err := service.Login(context.Background(), tt.email, tt.password, "127.0.0.1", "device1")

            if tt.wantErr {
                assert.Error(t, err)
                if tt.errType != nil {
                    assert.ErrorIs(t, err, tt.errType)
                }
            } else {
                assert.NoError(t, err)
                assert.NotEmpty(t, result.AccessToken)
            }
        })
    }
}
```

---

## Go Integration Test Example

```go
// tests/integration/auth_test.go
//go:build integration

package integration

import (
    "bytes"
    "encoding/json"
    "net/http"
    "net/http/httptest"
    "testing"

    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/suite"
)

type AuthTestSuite struct {
    suite.Suite
    router *gin.Engine
    db     *sql.DB
}

func (s *AuthTestSuite) SetupSuite() {
    s.db = setupTestDB()
    s.router = setupRouter(s.db)
}

func (s *AuthTestSuite) TearDownSuite() {
    s.db.Close()
}

func (s *AuthTestSuite) SetupTest() {
    // Reset DB state before each test
    seedTestData(s.db)
}

func (s *AuthTestSuite) TestLogin_Success() {
    body := map[string]string{
        "email":    "test@example.com",
        "password": "password123",
    }
    jsonBody, _ := json.Marshal(body)

    req := httptest.NewRequest("POST", "/api/v1/auth/login", bytes.NewBuffer(jsonBody))
    req.Header.Set("Content-Type", "application/json")
    rec := httptest.NewRecorder()

    s.router.ServeHTTP(rec, req)

    assert.Equal(s.T(), http.StatusOK, rec.Code)

    var response map[string]interface{}
    json.Unmarshal(rec.Body.Bytes(), &response)
    assert.True(s.T(), response["success"].(bool))
    assert.NotEmpty(s.T(), response["data"].(map[string]interface{})["access_token"])
}

func (s *AuthTestSuite) TestLogin_InvalidCredentials() {
    body := map[string]string{
        "email":    "test@example.com",
        "password": "wrongpassword",
    }
    jsonBody, _ := json.Marshal(body)

    req := httptest.NewRequest("POST", "/api/v1/auth/login", bytes.NewBuffer(jsonBody))
    req.Header.Set("Content-Type", "application/json")
    rec := httptest.NewRecorder()

    s.router.ServeHTTP(rec, req)

    assert.Equal(s.T(), http.StatusUnauthorized, rec.Code)
}

func TestAuthSuite(t *testing.T) {
    suite.Run(t, new(AuthTestSuite))
}
```

---

## React Component Test Example (Vitest)

```tsx
// src/components/Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { Button } from './Button';

describe('Button', () => {
  it('renders with text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  it('calls onClick when clicked', () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    
    fireEvent.click(screen.getByText('Click me'));
    
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  it('is disabled when loading', () => {
    render(<Button isLoading>Submit</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });

  it('shows spinner when loading', () => {
    render(<Button isLoading>Submit</Button>);
    expect(screen.getByTestId('spinner')).toBeInTheDocument();
  });
});
```

---

## React Store Test Example (Zustand)

```tsx
// src/stores/auth.test.ts
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { act, renderHook } from '@testing-library/react';
import { useAuthStore } from './auth';
import api from '../lib/api';

vi.mock('../lib/api');

describe('useAuthStore', () => {
  beforeEach(() => {
    // Reset store state
    useAuthStore.setState({
      user: null,
      accessToken: null,
      isAuthenticated: false,
      isLoading: false,
      error: null,
    });
    vi.clearAllMocks();
  });

  it('initial state is not authenticated', () => {
    const { result } = renderHook(() => useAuthStore());
    expect(result.current.isAuthenticated).toBe(false);
    expect(result.current.user).toBeNull();
  });

  it('login sets user and tokens', async () => {
    const mockResponse = {
      data: {
        data: {
          access_token: 'token123',
          refresh_token: 'refresh123',
          user: { id: 1, email: 'test@example.com' },
        },
      },
    };
    vi.mocked(api.post).mockResolvedValue(mockResponse);

    const { result } = renderHook(() => useAuthStore());

    await act(async () => {
      await result.current.login('test@example.com', 'password123');
    });

    expect(result.current.isAuthenticated).toBe(true);
    expect(result.current.user?.email).toBe('test@example.com');
    expect(result.current.accessToken).toBe('token123');
  });

  it('logout clears state', async () => {
    // Set initial authenticated state
    useAuthStore.setState({
      user: { id: 1, email: 'test@example.com' },
      accessToken: 'token123',
      isAuthenticated: true,
    });

    const { result } = renderHook(() => useAuthStore());

    await act(async () => {
      await result.current.logout();
    });

    expect(result.current.isAuthenticated).toBe(false);
    expect(result.current.user).toBeNull();
  });
});
```

---

## Makefile Test Commands

```makefile
# Backend
.PHONY: test test-unit test-int coverage

test: ## Run all tests
	cd Backend && go test ./... -v

test-unit: ## Run unit tests only
	cd Backend && go test ./internal/... -v

test-int: ## Run integration tests
	cd Backend && go test -tags=integration ./tests/integration/... -v

coverage: ## Generate coverage report
	cd Backend && go test -coverprofile=coverage.out ./...
	cd Backend && go tool cover -html=coverage.out -o coverage.html
	@echo "Coverage report: Backend/coverage.html"

coverage-check: ## Check coverage meets threshold (80%)
	cd Backend && go test -coverprofile=coverage.out ./...
	@cd Backend && go tool cover -func=coverage.out | grep total | awk '{if ($$3 < 80.0) { print "Coverage", $$3, "is below 80%"; exit 1 }}'

# Frontend
.PHONY: test-fe test-fe-watch test-e2e coverage-fe

test-fe: ## Run frontend tests
	cd Frontend && npm run test

test-fe-watch: ## Run frontend tests in watch mode
	cd Frontend && npm run test:watch

test-e2e: ## Run E2E tests
	cd Frontend && npx playwright test

coverage-fe: ## Generate frontend coverage
	cd Frontend && npm run test:coverage
```

---

## Test Naming Conventions

### Go
- Test files: `*_test.go` (same directory as source)
- Test functions: `Test<Function>_<Scenario>`
- Table-driven tests preferred

```go
func TestLogin_Success(t *testing.T) {}
func TestLogin_InvalidCredentials(t *testing.T) {}
func TestLogin_AccountDeactivated(t *testing.T) {}
```

### TypeScript/React
- Test files: `*.test.ts` or `*.test.tsx`
- Describe blocks: Match component/function name
- It blocks: `should [behavior] when [condition]`

```typescript
describe('LoginPage', () => {
  it('should redirect to dashboard when login succeeds', () => {});
  it('should show error when credentials are invalid', () => {});
});
```

---

## Pre-commit Test Hook

Tests MUST pass before commit:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: go-test
        name: Go Tests
        entry: bash -c 'cd Backend && go test ./...'
        language: system
        files: \.go$
        pass_filenames: false
        
      - id: vitest
        name: Frontend Tests
        entry: bash -c 'cd Frontend && npm run test'
        language: system
        files: \.(ts|tsx)$
        pass_filenames: false
```

---

## CI Test Gates

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  test-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - name: Run tests
        run: cd Backend && go test -coverprofile=coverage.out ./...
      - name: Check coverage
        run: |
          cd Backend
          COVERAGE=$(go tool cover -func=coverage.out | grep total | awk '{print $3}' | sed 's/%//')
          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "Coverage $COVERAGE% is below 80%"
            exit 1
          fi

  test-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: cd Frontend && npm ci
      - run: cd Frontend && npm run test:coverage
```
