---
name: spec
description: Spec before code — structured PRD creation for new features
---

# /spec — Specification-Driven Development

> "Plan the work, then work the plan."

## Prerequisites

- **Business case approved** by Head of Product (`/business-case` → GO decision)
- Strategic alignment and ROI validated

## Purpose

Create a comprehensive specification document **before** writing any code. This ensures alignment on requirements, constraints, and acceptance criteria.

## Workflow

```
/business-case (HoP) → /spec (PM) → /stories (PO) → /plan → /build
      ↓
  GO Decision
```

### Phase 1: Discovery (Ask Questions)

Before generating a spec, gather requirements by asking:

**Scope**
- What is the objective of this feature?
- Who are the target users?
- What problem does this solve?

**Features**
- What are the core features (MVP)?
- What are the acceptance criteria for each?
- What is explicitly out of scope?

**Technical**
- Any tech stack preferences or constraints?
- Integration points with existing systems?
- Performance requirements?

### Phase 2: Generate Specification

After discovery, produce `SPEC.md` with these sections:

```markdown
# Feature: [Name]

## Business Case Reference
- Link: [path to approved business case]
- Strategic Hypothesis: [copy from business case]

## Feature Hypothesis
**We believe that** [this specific feature]
**For** [target user segment]
**Will result in** [feature-level outcome that supports business case]
**We will know this is true when** [feature-specific metric with target]

| Metric | Baseline | Target | Measurement |
|--------|----------|--------|-------------|
| [e.g., Task completion rate] | [current] | [target] | [method] |

## Objective
[1-2 sentences describing the goal]

## Target Users
[Who will use this and why]

## Core Features
1. [Feature A] — [High-level requirements list]
2. [Feature B] — [High-level requirements list]
3. [Feature C] — [High-level requirements list]

> **Note**: Detailed acceptance criteria and test cases will be defined by Product Owner during `/stories` phase.

## Out of Scope
- [What we're NOT building in this iteration]

## Visual Diagrams (Required)
Include the following diagrams using ASCII art or Mermaid:

1. **Before/After Flow** — Show current pain vs proposed solution
2. **System Architecture** — High-level technical components
3. **User Journey** — Primary user flow through the feature
4. **Project Timeline** — Milestones and phases over time
5. **Metrics Visualization** — Baseline vs target for key metrics

## Technical Approach
- Tech stack decisions
- Data models
- API contracts (if applicable)
- Integration points

## Code Style
- Follow rules in `.claude/rules/`
- [Any feature-specific conventions]

## Testing Strategy (High-Level)
- Unit tests for: [areas]
- Integration tests for: [areas]
- E2E tests for: [critical paths]

> **Note**: Detailed test cases will be defined in `/stories`.

## Boundaries
### Always Do
- [Non-negotiables]

### Ask First
- [Decisions requiring approval]

### Never Do
- [Hard constraints]
```

### Phase 3: Review & Confirm

- Present the spec to the user
- Confirm before proceeding to `/plan`
- Save as `PLANS/[FEATURE_NAME]_SPEC.md`

## Output

- `SPEC.md` — The specification document
- Clear alignment on what to build

## Next Step

After spec is approved:
1. **Product Owner** runs `/stories` to break the spec into small, independent user stories
2. Then run `/plan` to decompose stories into technical tasks
