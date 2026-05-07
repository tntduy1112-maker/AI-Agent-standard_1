---
name: stories
description: Break epics/specs into small, independent user stories with detailed logic and UI context
---

# /stories — Story Slicing for Product Owners

> "A story that cannot be understood in 5 minutes is too big or too vague."

## Purpose

Take a spec/epic from the Project Manager and break it into **small, independent, well-documented user stories** that developers can implement without ambiguity.

## PO Ownership

The Product Owner is responsible for:
- **Step-by-step user flows** — What user does and sees on frontend
- **Business logic rules** — IF/THEN/ELSE with specific values
- **UI state specifications** — Loading, empty, error, success states
- **Edge case scenarios** — Error flows, boundary conditions

> **Note:** PM's `/spec` provides high-level requirements. PO adds the detail in `/stories`.

## When to Use

- After `/spec` creates the PRD/epic (which follows approved `/business-case`)
- Before `/plan` decomposes into technical tasks
- When a story is too large (> 3 days) and needs splitting

> **Note:** If Head of Product issues a STOP decision, all story work halts immediately.

## Pre-requisites (Before Writing Any Story)

1. **Hypothesis must exist** - No story without measurable hypothesis
2. **Scope must be 100% clear** - No "TBD" or "tech to confirm"
3. **Technical decisions made** - Storage, API contracts resolved

## Workflow

### Phase 1: Analyze the Epic

1. Read the spec/epic document
2. Identify major user flows
3. List all features and sub-features
4. Note dependencies between features

### Phase 2: Apply INVEST Criteria

Every story must pass:

| Criteria | Question |
|----------|----------|
| **I**ndependent | Can this be built without other stories? |
| **N**egotiable | Are details open for discussion? |
| **V**aluable | Does this deliver user/business value? |
| **E**stimable | Can the team estimate this? |
| **S**mall | Completable in 1-3 days? |
| **T**estable | Are there clear pass/fail criteria? |

### Phase 3: Choose Slicing Strategy

| Strategy | Use When |
|----------|----------|
| **Workflow Steps** | Multi-step process → slice by step |
| **User Types** | Different roles → slice by role |
| **Data Variations** | Different inputs → slice by input type |
| **CRUD Operations** | Entity management → slice by operation |
| **Happy Path First** | Complex flows → success first, errors later |

### Phase 4: Link to Parent Hypothesis

Stories inherit hypothesis from parent documents. **DO NOT create new hypotheses at story level.**

```markdown
## Hypothesis Chain (Required)

### Business Case Hypothesis (from HoP)
- Link: PLANS/BUSINESS_CASE.md (Section 5.5 Benefits Realization Plan)
- "We believe [initiative] will result in [business outcome]"

### Feature Hypothesis (from PM Spec)
- Link: PLANS/[FEATURE]_SPEC.md
- "We believe [feature] will result in [feature outcome]"

### Story Contribution
This story contributes to the feature hypothesis by: [how this story helps achieve the metric]
```

> **Rule:** If no parent hypothesis exists, STOP. Go back to `/business-case` or `/spec` first.

### Phase 5: Write Stories

For each story, use this template:

```markdown
# Story: [Short descriptive name]

## Hypothesis Reference (Required)
- **Business Case:** [link to PLANS/BUSINESS_CASE.md Section 5.5]
- **Feature Spec:** [link to PLANS/[FEATURE]_SPEC.md]
- **This story contributes by:** [how it helps achieve the metric]

## Context
[Why this story exists. What USER PROBLEM it solves.]

## UI Reference
![Screenshot](./images/story-name.png)
> Annotated screenshot from Figma/design

## Preconditions
- User must be [state]
- System must have [data/config]

## User Story
**As a** [END USER - merchant, customer, driver, etc. NEVER "PM" or "business"]
**I want to** [USER action, not system behavior]
**So that** [USER benefit, not business KPI]

## Business Logic

### Rule 1: [Name]
- **IF** [condition]
- **THEN** [result]
- **ELSE** [alternative]

## Acceptance Criteria

### Scenario 1: [Happy path name]
1. User [action on frontend]
2. User sees [UI response]
3. User [next action]
4. User sees [expected result]

### Scenario 2: [Edge case name]
1. User [action on frontend]
2. User sees [UI response]
3. User sees [expected result]

## Out of Scope
- [What this story does NOT include]

## Estimate
[ ] XS (< 2h) | [ ] S (2-4h) | [ ] M (4-8h) | [ ] L (1-2d) | [ ] XL (2-3d)
```

### User Story Perspective Rules

```
INVALID "As a" roles (NEVER use):
- As the Product Manager...
- As the business...
- As the company...
- As the stakeholder...

VALID "As a" roles:
- As a merchant
- As a customer
- As a new user
- As an admin user

INVALID "So that" (business-centric):
- So that we can push KPI
- So that conversion increases

VALID "So that" (user-centric):
- So that I can save on fees
- So that I can complete checkout faster
```

### Phase 6: Create Story Summary

Output a summary table:

```markdown
## Story Summary — [Epic Name]

| ID | Story | Size | Dependencies | Status |
|----|-------|------|--------------|--------|
| AUTH-01 | Login page layout | S | None | Ready |
| AUTH-02 | Email/password form | S | AUTH-01 | Ready |
| AUTH-03 | Login API integration | M | AUTH-02 | Ready |
| AUTH-04 | Login error handling | S | AUTH-03 | Ready |
| AUTH-05 | SSO button and redirect | M | AUTH-01 | Ready |
```

## Output

- Individual story files in `PLANS/stories/[epic]/`
- Summary table for sprint planning
- UI screenshots attached to stories

## Quality Checklist

- [ ] **Parent hypothesis exists** (Business Case + Spec must have hypothesis before stories)
- [ ] **Story links to parent hypothesis** (not creates new)
- [ ] Every story passes INVEST criteria
- [ ] No story > 3 days effort
- [ ] Each story has UI mockup (if user-facing)
- [ ] Business logic is explicit (IF/THEN/ELSE)
- [ ] Acceptance criteria are step-by-step user flows
- [ ] Dependencies are documented
- [ ] Out of scope is clearly stated
- [ ] **User story uses END USER perspective** (not PM/business)
- [ ] **No open questions for tech** - scope is 100% clear

## Lessons Learned

### PO Writes Step-by-Step User Actions, NOT Test Cases

**The Product Owner is NOT a tester.** Acceptance criteria must describe **step-by-step user actions on the frontend**, not GIVEN/WHEN/THEN test scripts.

| PO Responsibility | QA/Tester Responsibility |
|-------------------|--------------------------|
| Step-by-step user flow | GIVEN/WHEN/THEN test scripts |
| What user sees and does | How to verify technically |
| Frontend actions sequence | API/DB assertions |
| Expected UI responses | Automated test coverage |

```markdown
# ❌ BAD: GIVEN/WHEN/THEN (tester perspective)
## Acceptance Criteria
### Scenario: Successful login
- **GIVEN** user has valid credentials
- **WHEN** user submits login form
- **THEN** user is redirected to dashboard

# ✅ GOOD: Step-by-step user actions (PO perspective)
## Acceptance Criteria
### Scenario: Successful login
1. User opens the portal URL
2. User sees login page with email and password fields
3. User enters email "finance@shopabc.com"
4. User enters password
5. User clicks "Sign in" button
6. Button shows loading spinner
7. User is redirected to Charges page
8. Header displays user's email
```

**Key Difference:**
- PO describes **what the user does and sees** (step-by-step journey)
- Tester writes **assertions to verify behavior** (GIVEN/WHEN/THEN)

---

## Red Flags

Stop and re-slice if:

- Story takes more than 3 days
- Story has more than 5 acceptance criteria
- Story depends on 3+ other stories
- You can't explain the story in 2 sentences
- No UI mockup for user-facing features
- Logic section has "TBD"

## Critical Anti-Patterns (NEVER DO)

| Anti-Pattern | Example | Fix |
|--------------|---------|-----|
| Wrong perspective | "As the PM..." | "As a merchant..." |
| Business benefit | "...push KPI" | "...save on fees" |
| Open questions | "Tech to confirm" | Resolve before ticket |
| Deferred decisions | "Danny to ask team" | Make decision now |
| Missing parent hypothesis | No Business Case/Spec | STOP - request `/business-case` or `/spec` |

## Next Step

After stories are approved, run `/plan` to create technical implementation tasks.
