---
id: TASK-011
title: "Build point-in-time pilot modeling dataset"
milestone: "M2: Data Foundation & Governance"
priority: 1
estimate: 5
blockedBy: [TASK-003, TASK-004, TASK-005, TASK-010]
blocks: [TASK-012, TASK-013, TASK-016]
parent: null
---

## Summary
Assemble the pilot dataset using only authorized information available at the July 15, 2026 cutoff.

## Scope

### In scope
- Join approved sources at customer grain.
- Apply cutoff and availability rules.
- Exclude post-campaign predictors and preserve target observation window separately.

### Out of scope
- Using pagos_credito_monarca_90d as a predictor.
- Including records without explainable customer identity or time alignment.

## Deliverables
- Versioned point-in-time pilot dataset.
- Dataset build script or reproducible transformation specification.

## Acceptance Criteria
- [ ] Dataset has documented grain, row count and target definition.
- [ ] No predictor violates cutoff rules.
- [ ] Join duplication and row loss are quantified and explained.

## Test Plan
- Run uniqueness, row-count, temporal leakage and target-window checks.

## Context
Do not assume every descriptive field is pre-campaign until its temporal definition is verified.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
