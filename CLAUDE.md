# Claude AI Agent Configuration

## Overview

This project uses Claude AI as an intelligent development agent with structured workflows, specialized sub-agents, and mandatory coding standards.

### Tech Stack
- **Frontend**: Next.js 14+ (App Router) / React + Vite (Admin)
- **Backend**: Go 1.22+ with Gin framework
- **Database**: PostgreSQL 16 + sqlc
- **Cache**: Redis (go-redis/v9)
- **Queue**: RabbitMQ (amqp091-go)
- **Auth**: JWT RS256 + bcrypt (per-device RSA key pairs)

---

## Development Workflow

Follow this workflow for all feature development:

```
┌────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                │
│  /business-case → /spec → /stories → /plan → /build → /test → /review → /deploy → /transition │
│                                                                                                │
│   Justify        Define   Slice    Plan    Build   Verify   Review    Ship       Handover     │
│    (HoP)          (PM)    (PO)                                                     (Ops)       │
│                                                                                      ↓         │
│  ← ← ← ← ← ← ← ← Continuous Market Fit Validation (HoP can STOP) ← ← ← ← ←    Operations Run  │
└────────────────────────────────────────────────────────────────────────────────────────────────┘
```

| Phase | Command | Purpose |
|-------|---------|---------|
| **Justify** | `/business-case` | HoP creates Five Case Model business case (Strategic, Economic, Commercial, Financial, Management) |
| **Define** | `/spec` | PM creates PRD with objectives, scope, visual diagrams (no detailed test cases) |
| **Slice** | `/stories` | PO breaks epics into stories with detailed acceptance criteria and test cases |
| **Plan** | `/plan` | Decompose into vertical slices with acceptance criteria |
| **Build** | `/build` | Implement incrementally using TDD (RED-GREEN-REFACTOR) |
| **Verify** | `/test` | Write and verify tests; Prove-It for bug fixes; manual browser testing |
| **Review** | `/review` | Five-axis code review before merge |
| **Ship** | `/deploy` | Build, test, deploy with staged rollout |
| **Handover** | `/transition` | Ops validates DoD, stakeholder sign-off, transition to run |

---

## Always-Active Skills

@.claude/skills/token/token.md
@.claude/skills/deploy/deploy.md

---

## Mandatory Rules

@.claude/rules/ai-behavior.md
@.claude/rules/tech-stack.md
@.claude/rules/project-structure.md
@.claude/rules/go-conventions.md
@.claude/rules/api-conventions.md
@.claude/rules/naming-conventions.md
@.claude/rules/code-style.md
@.claude/rules/clean-code.md
@.claude/rules/database.md
@.claude/rules/error-handling.md
@.claude/rules/security.md
@.claude/rules/testing.md
@.claude/rules/git-workflow.md
@.claude/rules/monitoring.md
@.claude/rules/system-design.md

---

## Core Principles

### Code Quality
- **Test-Driven Development** - Write failing tests first, then implement
- **Incremental Implementation** - Small vertical slices, always buildable
- **Five-Axis Review** - Correctness, Readability, Architecture, Security, Performance

### Philosophy
- Progress over perfection
- Fix root causes, not symptoms
- The simplest thing that could work
- Tests are proof, not afterthought

---

## Five Case Model (Business Case Standard)

All business cases must follow the **Five Case Model** - the industry standard used by UK Treasury and major organizations:

| Case | Question | Key Content |
|------|----------|-------------|
| **Strategic** | Why is change needed? | Business context, case for change, strategic fit, objectives |
| **Economic** | What is best value? | Options analysis (including Do Nothing), cost-benefit, NPV |
| **Commercial** | How will we procure it? | Resources, dependencies, contracts |
| **Financial** | Is it affordable? | Budget, cash flow, funding approval |
| **Management** | How will we deliver? | Governance, milestones, risks, benefits realization |

**Output**: `PLANS/BUSINESS_CASE.md`

---

## Hypothesis-Driven Development

Every feature must have a measurable hypothesis before implementation begins.

### Hypothesis Ownership

| Level | Owner | Command | Document Location |
|-------|-------|---------|-------------------|
| **Strategic** | Head of Product | `/business-case` | `PLANS/BUSINESS_CASE.md` |
| **Feature** | Project Manager | `/spec` | `PLANS/<name>_SPEC.md` |
| **Story** | Product Owner | `/stories` | Links to parent (no new hypothesis) |

### Hypothesis Format

```
We believe that [change/feature]
For [target users]
Will result in [expected outcome]
We will know this is true when [metric] goes from [baseline] to [target]
```

### Flow

```
/business-case (HoP)          → Creates STRATEGIC hypothesis with baseline + target
       ↓
/spec (PM)                    → Creates FEATURE hypothesis that supports business case
       ↓
/stories (PO)                 → LINKS to parent hypothesis (does NOT create new)
       ↓
/build + /deploy              → Implement and ship
       ↓
HoP validates hypothesis      → Measure actual vs target
```

### Rules

1. **No hypothesis = No stories** - PO must STOP and request `/business-case` or `/spec` first
2. **Baseline required** - Every metric must have current value documented
3. **Target required** - Every metric must have measurable target
4. **Timeline required** - When will we measure success?
5. **Kill criteria required** - What conditions invalidate the business case?

---

## Document Standards

### PRD/Spec Requirements (PM Responsibility)

Every PRD must include **visual diagrams** for clarity:

| Diagram Type | Purpose |
|--------------|---------|
| **Before/After Flow** | Show current pain vs proposed solution |
| **System Architecture** | High-level technical components |
| **User Journey** | Primary user flow with decision points |
| **Project Timeline** | Gantt-style milestones visualization |
| **Metrics Visualization** | Baseline vs target for key metrics |

Use ASCII art or Mermaid for version-controlled diagrams.

### Responsibility Matrix

| Document | Owner | Contains | Does NOT Contain |
|----------|-------|----------|------------------|
| **Business Case** | HoP | Strategic hypothesis, NPV, ROI, market data | Implementation details |
| **PRD/Spec** | PM | High-level requirements, visual diagrams, scope | Detailed test cases |
| **Stories** | PO | Detailed acceptance criteria, test cases, business logic | Architecture decisions |

### Market Data Standards

Use realistic, verifiable numbers for the target market:
- **Vietnam salary benchmarks** - Reference TopDev, VietnamWorks, ITviec
- **Market size data** - Reference VECOM, industry reports
- **ROI projections** - Conservative estimates with sensitivity analysis

---

## Available Agents

### Development Agents
| Agent | When to Invoke |
|-------|---------------|
| `frontend` | Components, pages, routing, state, UI performance |
| `backend` | APIs, services, DB queries, background jobs |
| `systems-architect` | Architecture decisions, ADRs, system design |

### Quality Agents
| Agent | When to Invoke |
|-------|---------------|
| `code-reviewer` | Five-axis PR review, code quality assessment |
| `test-engineer` | Test strategy, TDD, coverage, bug reproduction |
| `security-auditor` | Vulnerability assessment, threat modeling |
| `qa` | Test plans, E2E tests, bug reports |

### Strategic Agents
| Agent | When to Invoke |
|-------|---------------|
| `head-of-product` | Five Case Model business case, NPV/ROI analysis, GO/STOP decisions, market fit |

### Product Agents
| Agent | When to Invoke |
|-------|---------------|
| `project-manager` | Phases, sprint planning, status reports |
| `product-owner` | Story slicing, detailed logic, UI documentation |
| `ui-ux-designer` | Design system, wireframes, accessibility |
| `copywriter-seo` | Page copy, meta tags, SEO optimization |

### Operations Agents
| Agent | When to Invoke |
|-------|---------------|
| `operations-transition` | Transition plan, sustainment, DoD checklist, stakeholder sign-off, lessons learned |

---

## Available Commands

| Command | Phase | Description |
|---------|-------|-------------|
| `/business-case` | Justify | Five Case Model business case (HoP) |
| `/spec` | Define | Structured PRD creation (PM) |
| `/stories` | Slice | Break epics into independent stories (PO) |
| `/plan` | Plan | Decompose specs into ordered tasks |
| `/build` | Build | Implement incrementally (TDD + vertical slices) |
| `/test` | Verify | Write tests (TDD: red → green → refactor) |
| `/review` | Review | Five-axis code review |
| `/deploy` | Ship | Full deploy workflow (local → dev → prod) |
| `/transition` | Handover | Ops handover with DoD checklist |
| `/debug` | Any | Systematic root-cause debugging |
| `/simplify` | Any | Reduce complexity without changing behavior |
| `/fix-issue` | Any | Analyze and fix a reported issue |

---

## Available Skills

Skills in `.claude/skills/` — invoked via the Skill tool or slash commands:

| Skill | Description |
|-------|-------------|
| `token` | Token discipline - concise output, scoped reads, no hallucination |
| `deploy` | Full deployment pipeline with staged rollout (local → dev → prod) |
| `tdd` | Test-Driven Development patterns (RED-GREEN-REFACTOR) |
| `incremental-implementation` | Vertical slice development - thin slices with continuous verification |
| `code-review` | Structured five-axis code review (Correctness, Readability, Architecture, Security, Performance) |
| `security-review` | Security audit checklist and vulnerability assessment |

---

## Reference Materials

On-demand references in `.claude/references/`:

| Reference | Use For |
|-----------|---------|
| `security-checklist.md` | Pre-deploy security verification (OWASP) |
| `testing-patterns.md` | Test structure, anti-patterns, manual browser testing |
| `performance-checklist.md` | Core Web Vitals, optimization |
| `accessibility-checklist.md` | WCAG 2.1 AA compliance |
| `accounting-checklist.md` | Financial logic correctness checks |
| `troubleshooting.md` | Common issues: CORS, ports, Docker, TypeScript |

---

## Agent Behavior Guidelines

1. **Follow the workflow** - Use `/spec` → `/plan` → `/build` → `/review`
2. **Apply mandatory rules** - All rules in `.claude/rules/` are non-negotiable
3. **Test first** - Write failing tests before implementing
4. **Incremental changes** - Small commits, always buildable
5. **Explain before acting** - Describe changes before making them
6. **Fix root causes** - Don't patch symptoms
7. **Use the right agent** - Invoke specialized agents for their domains

---

## Development Tools

### Makefile Commands

All projects must have a `Makefile` with these standard commands:

```makefile
# Development
make dev          # Start development server
make build        # Build for production

# Testing
make test         # Run all tests
make test-unit    # Run unit tests only
make test-int     # Run integration tests
make coverage     # Generate coverage report (must be >80%)

# Database
make migrate      # Run pending migrations
make migrate-down # Rollback last migration
make seed         # Seed development data

# Code Quality
make lint         # Run linters
make fmt          # Format code
make check        # Run all checks (lint + test)

# Utilities
make clean        # Clean build artifacts
make help         # Show available commands
```

### Pre-commit Hooks (Required)

| Hook | Backend (Go) | Frontend (React) |
|------|--------------|------------------|
| **Format** | `gofmt`, `goimports` | `prettier` |
| **Lint** | `golangci-lint` | `eslint` |
| **Test** | `go test ./...` | `vitest run` |
| **Type Check** | (built-in) | `tsc --noEmit` |

### Test Structure

**Backend (Go):**
```
internal/
├── services/
│   ├── auth_service.go
│   └── auth_service_test.go
├── controllers/
│   ├── auth_controller.go
│   └── auth_controller_test.go
└── repo/
    ├── user_repo.go
    └── user_repo_test.go
tests/
├── integration/
└── fixtures/
```

**Frontend (React):**
```
src/
├── components/Button.tsx + Button.test.tsx
├── pages/Login.tsx + Login.test.tsx
├── stores/auth.ts + auth.test.ts
└── lib/api.ts + api.test.ts
tests/e2e/          # Playwright
```

### Test Coverage Requirements

| Type | Minimum | Tool |
|------|---------|------|
| Backend Unit | 80% | `go test -cover` |
| Backend Integration | 60% | `go test -tags=integration` |
| Frontend Unit | 70% | `vitest --coverage` |
| Frontend E2E | Critical paths | `playwright` |

---

## Workflow Gates (Blocking)

| Phase Transition | Gate | Requirement |
|-----------------|------|-------------|
| `/plan` → `/build` | Test plan exists | Test cases defined in sprint plan |
| `/build` → `/review` | Tests pass | `make test` exits 0 |
| `/review` → `/deploy` | Coverage met | Backend 80%, Frontend 70% |
| `/deploy` → `/transition` | E2E pass | Critical paths verified |

**No exceptions.** If tests don't exist or fail, go back and fix before proceeding.
