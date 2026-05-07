# Git Workflow

## Branch Strategy (Git Flow)

```
main          — Production-ready code only
develop       — Integration branch for features
feature/*     — New features
fix/*         — Bug fixes
hotfix/*      — Urgent production fixes
release/*     — Release preparation
```

## Branch Naming
```
feature/user-authentication
feature/payment-integration
fix/login-redirect-bug
fix/order-calculation-issue
hotfix/critical-security-patch
release/v1.2.0
```

## Commit Message Format (Conventional Commits)

```
<type>(<scope>): <short description>

[optional body]

[optional footer]
```

### Types
| Type | Usage |
|------|-------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting, no logic change |
| `refactor` | Code restructure, no feature/fix |
| `test` | Adding or fixing tests |
| `chore` | Build process, dependencies |
| `perf` | Performance improvement |

### Examples
```
feat(auth): add JWT refresh token support

fix(orders): correct total price calculation when discount applied

docs(api): add Swagger annotations to user endpoints

test(users): add unit tests for UserService.findById

chore: upgrade express to v5.0.0
```

## Pull Request Rules
- PRs must reference an issue: `Closes #123`
- Minimum 1 reviewer approval required
- All CI checks must pass
- No direct commits to `main` or `develop`
- PR title must follow conventional commit format

## Commit Best Practices
- Commit frequently with small, focused changes
- Each commit should be a single logical change
- Never commit: `.env` files, secrets, `node_modules`
- Always run tests before committing

---

## Pre-commit Hooks (Required)

All projects must use pre-commit hooks to enforce quality before code enters the repository.

### Setup

```bash
# Install pre-commit
pip install pre-commit

# Install hooks
pre-commit install

# Run manually on all files
pre-commit run --all-files
```

### Configuration

Create `.pre-commit-config.yaml` in project root:

```yaml
repos:
  # Backend (Go)
  - repo: local
    hooks:
      - id: go-fmt
        name: Go Format
        entry: bash -c 'cd Backend && gofmt -w .'
        language: system
        files: \.go$
        pass_filenames: false
        
      - id: go-imports
        name: Go Imports
        entry: bash -c 'cd Backend && goimports -w .'
        language: system
        files: \.go$
        pass_filenames: false
        
      - id: go-lint
        name: Go Lint
        entry: bash -c 'cd Backend && golangci-lint run'
        language: system
        files: \.go$
        pass_filenames: false
        
      - id: go-test
        name: Go Test
        entry: bash -c 'cd Backend && go test ./...'
        language: system
        files: \.go$
        pass_filenames: false

  # Frontend (React/TypeScript)
  - repo: local
    hooks:
      - id: prettier
        name: Prettier
        entry: bash -c 'cd Frontend && npx prettier --write --ignore-unknown .'
        language: system
        files: \.(ts|tsx|js|jsx|json|css|md)$
        pass_filenames: false
        
      - id: eslint
        name: ESLint
        entry: bash -c 'cd Frontend && npx eslint --fix src/'
        language: system
        files: \.(ts|tsx|js|jsx)$
        pass_filenames: false
        
      - id: typecheck
        name: TypeScript Check
        entry: bash -c 'cd Frontend && npx tsc --noEmit'
        language: system
        files: \.(ts|tsx)$
        pass_filenames: false
        
      - id: vitest
        name: Vitest
        entry: bash -c 'cd Frontend && npx vitest run'
        language: system
        files: \.(ts|tsx)$
        pass_filenames: false

  # General
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-json
      - id: check-added-large-files
        args: ['--maxkb=1000']
      - id: no-commit-to-branch
        args: ['--branch', 'main']
```

### Required Tools

Install these tools before using pre-commit:

**Backend (Go):**
```bash
# goimports
go install golang.org/x/tools/cmd/goimports@latest

# golangci-lint
brew install golangci-lint  # macOS
# or
curl -sSfL https://raw.githubusercontent.com/golangci/golangci-lint/master/install.sh | sh
```

**Frontend (Node.js):**
```bash
cd Frontend
npm install -D prettier eslint vitest
```

### Bypassing Hooks (Emergency Only)

```bash
# Skip pre-commit (use sparingly, document why)
git commit --no-verify -m "hotfix: emergency fix for production"
```

**Note:** Bypassed commits will still be checked in CI. Only use for genuine emergencies.

---

## Tags & Releases
```bash
# Tag a release
git tag -a v1.2.0 -m "Release version 1.2.0"
git push origin v1.2.0
```
