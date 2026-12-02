---
id: TASK-020
title: "Select model approach and document trade-offs"
milestone: "M3: Baseline Modeling & Validation"
priority: 1
estimate: 3
blockedBy: [TASK-018, TASK-019]
blocks: [TASK-021, TASK-022, TASK-027]
parent: null
---

## Summary
Select the model approach for MVP based on predictive performance, calibration, stability, interpretability and operational feasibility.

## Scope

### In scope
- Compare candidate models under comparable validation conditions.
- Consider business ranking performance and operational complexity.
- Record whether longitudinal experimentation is deferred or proceeds.

### Out of scope
- Selecting a model solely on one metric or training score.

## Deliverables
- Model selection decision record.

## Acceptance Criteria
- [ ] Selected approach meets agreed acceptance criteria or limitations are formally accepted.
- [ ] Trade-offs and rejected alternatives are documented.
- [ ] Risk eligibility remains a separate decision.

## Test Plan
- Review selection evidence with Analytics and relevant stakeholders.

## Context
Baseline is the MVP core; advanced approaches remain conditional.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
