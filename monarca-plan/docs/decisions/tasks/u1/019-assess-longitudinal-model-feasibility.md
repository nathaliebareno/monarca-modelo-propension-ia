---
id: TASK-019
title: "Assess feasibility of longitudinal and deep-learning approaches"
milestone: "M3: Baseline Modeling & Validation"
priority: 3
estimate: 3
blockedBy: [TASK-006, TASK-013]
blocks: [TASK-020]
parent: null
---

## Summary
Determine whether available repeated observations and campaign history justify an experimental longitudinal model.

## Scope

### In scope
- Assess repeated customer observations, sequence length and number of mature campaigns.
- Define candidate approaches only if data volume and temporal coverage are adequate.
- Document the minimum additional history needed if infeasible.

### Out of scope
- Making deep learning a mandatory MVP dependency.

## Deliverables
- Longitudinal modeling feasibility decision and optional experiment plan.

## Acceptance Criteria
- [ ] A clear go/no-go recommendation is documented.
- [ ] Data sufficiency and evaluation limitations are stated.
- [ ] If feasible, the comparison design is specified; if not, required future data is listed.

## Test Plan
- Review feasibility evidence with Analytics and project sponsor.

## Context
Potential approaches include LSTM, GRU or temporal Transformers, but only if supported by data.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
