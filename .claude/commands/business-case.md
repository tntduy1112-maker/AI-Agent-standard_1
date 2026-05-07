# /business-case Command

> Create a business case using the **Five Case Model** - the industry standard for investment decisions.

## Purpose

The `/business-case` command invokes the **Head of Product** agent to:
1. Evaluate whether an initiative deserves investment
2. Create a formal business case using the Five Case Model
3. Analyze multiple options (including "Do Nothing")
4. Calculate NPV, ROI, and payback period
5. Provide GO / NO-GO / PIVOT / DEFER recommendation

## Usage

```
/business-case [initiative description]
```

## Output Location

```
PLANS/BUSINESS_CASE.md
```

## Five Case Model Structure

### 1. Strategic Case
**Why is change needed?**

- Business context and current situation
- Case for change with evidence (data, metrics)
- Strategic fit with organizational priorities
- Investment objectives (SMART targets)
- Scope (in/out)
- Key stakeholders

### 2. Economic Case
**What is the best value option?**

- Options identification (minimum 4):
  - Option 0: Do Nothing
  - Option 1: Buy/Outsource
  - Option 2: Build MVP (usually recommended)
  - Option 3: Build Full
- Options analysis with pros/cons
- Cost-benefit analysis
- Net Present Value (NPV) calculation
- Sensitivity analysis
- Recommended option with rationale

### 3. Commercial Case
**How will we procure/deliver it?**

- Procurement strategy
- Required resources (team, skills)
- External dependencies
- Contract requirements (if applicable)

### 4. Financial Case
**Is it affordable?**

- Budget summary by category
- Cash flow projection (quarterly)
- Funding approval requirements
- Financial risks

### 5. Management Case
**How will we deliver it?**

- Project governance structure
- Implementation approach (phases, methodology)
- Key milestones with dates
- Risk register (ID, probability, impact, mitigation, owner)
- Benefits realization plan (baseline, target, measure, frequency)
- Change control process
- Post-implementation review schedule

## Additional Sections

### Executive Summary
One-paragraph pitch at the start of the document.

### Recommendation
Clear decision request with:
- Recommended option
- Conditions for approval
- Next steps upon approval

### Appendices
- Competitive landscape
- Technical architecture (high-level)
- Glossary

## Financial Analysis Requirements

| Analysis | Required |
|----------|----------|
| Cost breakdown by category | Yes |
| Benefits quantification | Yes |
| NPV (3-year horizon) | Yes |
| ROI calculation | Yes |
| Payback period | Yes |
| Sensitivity analysis | Yes |

## Market Data Standards

Use **realistic, verifiable numbers** for the target market:

### Vietnam Market References
| Data Type | Sources |
|-----------|---------|
| **Developer salaries** | TopDev, VietnamWorks, ITviec salary reports |
| **E-commerce market** | VECOM annual report |
| **Fintech data** | State Bank of Vietnam reports |
| **Cloud costs** | AWS/GCP Vietnam region pricing |

### Salary Benchmarks (Vietnam 2026)
| Role | Junior | Mid | Senior |
|------|--------|-----|--------|
| Frontend Developer | 15-22M | 25-35M | 38-50M VND/month |
| Backend Developer (Go) | 18-25M | 30-40M | 45-60M VND/month |
| Full-stack Developer | 18-25M | 28-38M | 42-55M VND/month |

### Validation Rules
- **No inflated ROI** — Use conservative estimates (reality check: 100-200% ROI is good, 1000%+ needs scrutiny)
- **Realistic timelines** — MVP in 12-16 weeks is typical for 3-dev team
- **Market-appropriate costs** — Vietnam dev costs are 30-50% of US/EU rates

## Flow

```
/business-case → [Executive Review] → /spec → /stories → /plan → /build
       |                                                         |
       |              Continuous Market Fit Validation           |
       └──────────────────── STOP if invalid ←───────────────────┘
```

## Example

```
/business-case Merchant self-service portal for Cake by VPBank
```

## When to Use

- Starting any new product initiative
- Proposing a major feature or epic
- Evaluating whether to continue a stalled project
- Preparing for portfolio/executive review meetings
- Market conditions have changed - need to revalidate
- Comparing build vs buy decisions

## References

- [Five Case Model - UK Treasury Green Book](https://www.gov.uk/government/publications/the-green-book-appraisal-and-evaluation-in-central-government)
- [Transport Scotland Business Case Guidance](https://www.transport.gov.scot/publication/guidance-on-the-development-of-business-cases-march-2016/)
