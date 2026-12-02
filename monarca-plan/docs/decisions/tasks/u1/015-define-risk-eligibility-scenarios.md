---
id: TASK-015
title: "Evaluate score and mora roles with Risk"
milestone: "M2: Data Foundation & Governance"
priority: 1
estimate: 3
blockedBy: [TASK-008]
blocks: [TASK-022, TASK-027]
parent: null
---

## Summary
Evaluate score_crediticio and mora_12m as predictors, eligibility filters or both, while preserving Risk decision authority.

## Scope

### In scope
- Prepare evidence on conversion and model behavior across score and mora groups.
- Define candidate eligibility scenarios for controlled evaluation.
- Obtain Risk decision on which rules apply to operational lists and experiments.

### Out of scope
- Changing mandatory eligibility policy without Risk approval.
- Equating propensity with repayment capacity.

## Deliverables
- Risk-approved eligibility scenarios and decision record.

## Acceptance Criteria
- [ ] Predictive use is distinguished from eligibility use.
- [ ] Each operational eligibility rule has Risk approval or is clearly marked pending.
- [ ] Scenario comparison does not silently bypass current policy.

## Test Plan
- Review scenario definitions and approvals with Risk.

## Context
The brief's current strategy uses score ≥700 and a mora filter; treatment of these rules is open for evidence-based review.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
