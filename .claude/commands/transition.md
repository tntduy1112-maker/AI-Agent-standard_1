# /transition — Handover to Operations

> "A product is not done when it's deployed — it's done when operations can run it independently."

## Purpose

Prepare and execute the transition of a completed delivery (Mobile App, Web Portal, API, etc.) from development to operations. Ensures all stakeholders sign off and operations team is fully prepared.

## Prerequisites

- Product deployed to production (`/deploy` completed)
- All acceptance criteria met
- QA sign-off obtained

## Workflow

```
/deploy → /transition → Operations Run
              ↓
    1. Definition of Done Review
    2. Documentation Completion
    3. Knowledge Transfer
    4. Stakeholder Sign-off
    5. Lessons Learned
    6. Formal Handover
```

## Outputs

### PM Owned (Project Manager)
| Document | Contents |
|----------|----------|
| **Transition Plan** | Scope, stakeholder sign-off matrix, timeline, rollback plan |
| **Lessons Learned** | Retrospective, what went well, improvements, action items |

### Ops Owned (Operations)
| Document | Contents |
|----------|----------|
| **Sustainment Plan** | Support tiers (L1/L2/L3), SLAs, monitoring, maintenance |
| **User Guide** | Getting started, features, troubleshooting, FAQ |
| **Runbook** | Operational procedures, incident response |

## Definition of Done Checklist

### Code & Quality
- [ ] All acceptance criteria met
- [ ] Test coverage ≥ 80%
- [ ] No critical bugs open
- [ ] Security audit passed

### Documentation
- [ ] User guide complete
- [ ] Runbook for ops team
- [ ] API docs (if applicable)
- [ ] Release notes

### Operations Readiness
- [ ] Monitoring configured
- [ ] Alerting in place
- [ ] Backup procedures documented
- [ ] Support escalation defined

### Training
- [ ] Ops team trained
- [ ] Support team trained
- [ ] Knowledge transfer done

### Sign-offs
- [ ] Head of Product ✓
- [ ] Product Owner ✓
- [ ] Tech Lead ✓
- [ ] Ops Lead ✓
- [ ] Security ✓ (if required)

## Stakeholder Sign-off Process

1. **Review Meeting** — Present transition plan to all stakeholders
2. **Q&A** — Address concerns and open items
3. **Formal Sign-off** — Each stakeholder approves in writing
4. **Handover** — Official transfer of ownership to operations

## Hypercare Period

After transition, development team provides enhanced support:

| Phase | Duration | Dev Involvement |
|-------|----------|-----------------|
| Hypercare | 1-2 weeks | High (on-call) |
| Stabilization | 2-4 weeks | Medium (available) |
| Steady State | Ongoing | Low (L3 only) |

## When to Use

- Feature/product is ready for production
- Preparing stakeholder sign-off
- Creating operations documentation
- Planning knowledge transfer
- Capturing lessons learned

## Next Step

After successful transition:
- Operations team takes ownership
- Development moves to next initiative
- Lessons learned inform future projects
