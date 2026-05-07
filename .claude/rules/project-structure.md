# Project Structure

## Standard Folder Layout (Go)

```
project-root/
├── .claude/                    # AI Agent configuration
│   ├── agents/                 # Sub-agent definitions
│   ├── commands/               # Reusable command workflows
│   ├── rules/                  # Mandatory rules for AI
│   ├── skills/                 # Specialized AI skills
│   ├── settings.json           # Project-level settings
│   ├── settings.local.json     # Local settings (gitignored)
│   ├── CLAUDE.md               # Main AI instructions
│   └── CLAUDE.local.md         # Local AI overrides (gitignored)
│
├── cmd/                        # Application entry points
│   ├── server/main.go          # HTTP server
│   ├── cronjob/main.go         # Scheduled tasks
│   └── queue/main.go           # Message queue consumer
│
├── configs/                    # Configuration
│   ├── config.go               # Config loader (Viper)
│   ├── common/
│   │   ├── constants/          # App constants
│   │   └── utils/              # Config utilities
│   └── yaml/
│       ├── config.dev.yaml
│       └── config.prod.yaml
│
├── internal/                   # Private application code
│   ├── controllers/            # HTTP handlers (thin)
│   ├── routers/                # Route definitions
│   ├── middlewares/            # Gin middlewares
│   ├── service/                # Business logic
│   ├── repo/                   # Data access (sqlc)
│   ├── models/                 # Data structures
│   └── messaging/              # Queue integration
│
├── pkg/                        # Public/reusable packages
│   ├── helpers/                # Password, JWT, validation
│   ├── mail/                   # Email service
│   └── setting/                # External integrations
│
├── global/                     # Global state (DB, Redis, Config)
│   └── global.go
│
├── response/                   # HTTP response helpers
│
├── migrations/                 # Database migrations
│   ├── init/                   # Schema files
│   └── query/                  # sqlc queries
│
├── templates/                  # Email templates
├── tests/                      # Test files
├── third_party/                # External integrations (Docker, etc.)
├── docs/                       # Documentation
│   └── swagger/
│
├── go.mod
├── go.sum
├── sqlc.yaml                   # sqlc configuration
├── .air.toml                   # Hot reload config
├── docker-compose.dev.yml
├── Makefile
├── .env.example
├── .gitignore
└── README.md
```

## Layered Architecture (Go)
```
Request → Router → Middleware → Controller → Service → Repo → Database
                       ↓
         (auth, rate-limit, cors, sanitize, logging)
```

- **Router**: URL mapping + middleware chain
- **Controller**: Request parsing, response formatting (thin)
- **Service**: Business logic, orchestration
- **Repo**: Data access (sqlc generated)
- **Models**: Data structures and validation tags

## File Naming (Go)
- Source files: `camelCase.go` (`userService.go`, `authMiddleware.go`)
- Test files: `[name]_test.go` (`userService_test.go`)
- Config files: `config.dev.yaml`, `config.prod.yaml`

## Environment Files
- `.env` — Local development (gitignored)
- `.env.example` — Template committed to git
- `configs/yaml/config.dev.yaml` — Development config
- `configs/yaml/config.prod.yaml` — Production config

## Key Directories

| Directory | Purpose |
|-----------|---------|
| `cmd/` | Entry points (server, cronjob, queue) |
| `internal/` | Private code (not importable by other projects) |
| `pkg/` | Public packages (reusable across projects) |
| `global/` | Shared state (DB, Redis, Config singletons) |
| `migrations/` | SQL schema + sqlc queries |
