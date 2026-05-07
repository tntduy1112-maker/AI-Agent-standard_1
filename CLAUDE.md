# Project Instructions

## Always-Active Skills

@.claude/skills/token/token.md
@.claude/skills/deploy/deploy.md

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

## Available Agents

Sub-agents in `.claude/agents/` — invoke via `use agent: <name>`:

| Agent | Role |
|-------|------|
| `backend` | Go/Gin/PostgreSQL/Redis API development |
| `frontend` | React/Next.js/TypeScript UI development |
| `systems-architect` | System design and architecture decisions |
| `product-owner` | Requirements, backlog, acceptance criteria |
| `head-of-product` | Product strategy and roadmap |
| `project-manager` | Planning, milestones, risk management |
| `qa` | Quality assurance and test strategy |
| `test-engineer` | Test implementation (unit/integration/e2e) |
| `security-auditor` | Security review and vulnerability assessment |
| `code-reviewer` | Code review and quality gates |
| `ui-ux-designer` | UI/UX design and accessibility |
| `copywriter-seo` | Content, copy, and SEO optimization |
| `operations-transition` | Ops handover and runbook documentation |

## Available Commands

Slash commands in `.claude/commands/`:

| Command | Description |
|---------|-------------|
| `/build` | Implement tasks incrementally (TDD + vertical slices) |
| `/plan` | Decompose specs into ordered tasks |
| `/spec` | Structured PRD creation before coding |
| `/stories` | Break epics into independent user stories |
| `/test` | Write tests (TDD: red → green → refactor) |
| `/debug` | Systematic root-cause debugging |
| `/review` | Code review (5-axis quality assessment) |
| `/simplify` | Reduce complexity without changing behavior |
| `/fix-issue` | Fix a specific bug or issue |
| `/deploy` | Full deploy workflow (local → dev → prod) |
| `/business-case` | Draft business case for a feature or initiative |
| `/transition` | Ops handover document |

## Reference Materials

On-demand references in `.claude/references/`:

- `security-checklist.md` - OWASP and security gates
- `performance-checklist.md` - Performance review criteria
- `accessibility-checklist.md` - WCAG/a11y standards
- `accounting-checklist.md` - Financial logic correctness checks
- `testing-patterns.md` - Test patterns and examples
- `troubleshooting.md` - Common issues and fixes
