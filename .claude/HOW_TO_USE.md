# How to Use .claude/ Effectively

## Folder Purposes

### `rules/` - Always-on constraints
Mandatory behavior Claude **must follow** in every response. Imported via `@` in `CLAUDE.md` so they're always in context. You don't invoke them — they're always active.
- Example: `security.md` enforces JWT RS256, `go-conventions.md` enforces Go patterns.

### `skills/` - Reusable capabilities
Specialized logic Claude applies for complex operations. Triggered by `/skill-name` or the Skill tool. Can be imported in `CLAUDE.md` for always-on (like `token`) or invoked on demand.
- Example: `/tdd` walks RED-GREEN-REFACTOR, `/security-review` runs the audit checklist.

### `commands/` - Workflow slash commands
Step-by-step workflows that guide Claude through a multi-step process. Invoked by typing `/command-name`. Each command knows which agent to use and what output to produce.
- Example: `/spec` → PM agent creates PRD, `/stories` → PO agent slices epics.

### `agents/` - Specialist personas
Sub-agents with a specific role, domain knowledge, and constraints. Spawned when a task needs a specialist. Commands invoke the right agent automatically.
- Example: `/review` spawns `code-reviewer`, `/deploy` spawns `operations-transition`.

### `references/` - On-demand lookups
Checklists and patterns Claude reads **only when needed** — not loaded by default (saves tokens). Claude pulls them during relevant commands.
- Example: `/review` reads `security-checklist.md`, `/build` reads `testing-patterns.md`.

---

## How They Work Together

```
User types: /spec "user authentication feature"
                │
                ▼
commands/spec.md        ← defines the workflow steps
                │
                ▼
agents/project-manager.md   ← PM persona writes the PRD
                │
                ▼
rules/api-conventions.md    ← always-on: enforces REST standards
rules/security.md           ← always-on: flags auth concerns
                │
                ▼
references/security-checklist.md  ← pulled inline during spec
                │
                ▼
Output: PLANS/auth_SPEC.md
```

---

## Effective Use Pattern

| You want to... | Use |
|----------------|-----|
| Set non-negotiable standards | `rules/` via `@` import in CLAUDE.md |
| Run a multi-step workflow | `commands/` via `/command-name` |
| Get a specialist perspective | `agents/` (auto-invoked by commands, or manually) |
| Apply a technique (TDD, etc.) | `skills/` via `/skill-name` |
| Check a standard/checklist | `references/` (ask Claude to read it) |

**Key insight**: Commands orchestrate everything. A single `/build` command can invoke the `backend` agent, apply `tdd` skill, enforce `go-conventions.md` rule, and verify against `testing-patterns.md` reference — all in one flow.

---

## Use Cases

### Use Case 1 - Ship a New Feature (Full Pipeline)

**Scenario**: Add Trello card drag-and-drop

```
/business-case "drag-and-drop card ordering"
    → head-of-product: NPV, market fit, GO/STOP

/spec "drag-and-drop"
    → project-manager: PRD + before/after flow diagram

/stories "drag-and-drop spec"
    → product-owner: slices into 3-5 stories with acceptance criteria

/plan
    → ordered tasks with dependencies

/build
    → backend agent (Go API) + frontend agent (React UI)
    → tdd skill: write failing test first
    → incremental-implementation skill: thin vertical slices
    → rules enforced: go-conventions, api-conventions, clean-code

/test
    → test-engineer agent
    → references/testing-patterns.md pulled inline

/review
    → code-reviewer agent (5-axis)
    → references/security-checklist.md + performance-checklist.md

/deploy
    → local → dev → prod workflow
    → references/troubleshooting.md if issues

/transition
    → operations-transition agent: DoD checklist, lessons learned
```

---

### Use Case 2 - Bug in Production

**Scenario**: Card positions not saving after reorder

```
/debug "card order not persisting after drag"
    → reads rules/error-handling.md (custom errors, response codes)
    → reads rules/database.md (N+1, transaction patterns)
    → backend agent diagnoses: service → repo → SQL

/fix-issue
    → surgical fix, not refactor
    → rules/clean-code.md enforced (no scope creep)

/test "prove fix"
    → test-engineer: writes regression test
    → references/testing-patterns.md: table-driven test pattern

/review
    → code-reviewer: verify fix doesn't break adjacent flows
```

---

### Use Case 3 - Security Audit Before Release

**Scenario**: Pre-launch security check

```
/security-review (skill)
    → security-auditor agent takes over
    → references/security-checklist.md: OWASP top 10
    → rules/security.md: JWT RS256, 12-layer middleware, password history
    → rules/api-conventions.md: auth headers, rate limiting
    → Output: list of findings with severity
```

---

### Use Case 4 - Architecture Decision

**Scenario**: Choosing between WebSocket vs polling for real-time board updates

```
Invoke: systems-architect agent
    → rules/system-design.md: CAP theorem, scaling tradeoffs
    → rules/tech-stack.md: approved stack (Redis pub/sub vs WebSocket)
    → rules/monitoring.md: how to instrument whichever is chosen
    → Output: ADR (Architecture Decision Record)
```

---

### Use Case 5 - Build the Board Page UI

**Scenario**: Onboard a new feature area (Frontend)

```
/spec "board page"
    → project-manager agent: PRD with user journey diagram

/stories
    → product-owner agent: stories with UI context + logic

/build (frontend focus)
    → frontend agent: React + Vite, shadcn/ui, TanStack Query
    → rules/code-style.md, naming-conventions.md enforced
    → incremental-implementation skill: component by component
    → references/accessibility-checklist.md: WCAG 2.1 AA

/review
    → code-reviewer agent
    → references/performance-checklist.md: Core Web Vitals
    → references/accessibility-checklist.md: a11y pass
```

---

### Use Case 6 - Reduce Code Complexity

**Scenario**: Auth middleware grown to 300 lines

```
/simplify (command)
    → reads rules/clean-code.md: SOLID, single responsibility
    → reads rules/go-conventions.md: Go-specific patterns
    → code-reviewer agent: validates behavior unchanged
    → No new features, no refactor-creep - rules/ai-behavior.md enforced
```

---

### Use Case 7 - SEO Landing Page

**Scenario**: Marketing page for Trello clone

```
Invoke: copywriter-seo agent
    → copy, meta tags, OpenGraph

Invoke: ui-ux-designer agent
    → wireframes, design system, component layout

/build
    → frontend agent: Next.js 14 App Router (SSR/SSG)
    → rules/tech-stack.md: Next.js for SEO, not Vite
    → references/accessibility-checklist.md: WCAG compliance
    → references/performance-checklist.md: Core Web Vitals
```

---

## Quick Reference Map

```
New feature idea     → /business-case → /spec → /stories → /plan → /build
Bug report           → /debug → /fix-issue → /test
Before PR merge      → /review (+ security + performance refs)
Before deploy        → /security-review skill
Complex code         → /simplify
Architecture Q       → systems-architect agent
UI/UX work           → ui-ux-designer + copywriter-seo agents
Production deploy    → /deploy → /transition
```
