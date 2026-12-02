---
id: TASK-021
title: "Define calibration and monitoring thresholds"
milestone: "M3: Baseline Modeling & Validation"
priority: 2
estimate: 3
blockedBy: [TASK-017, TASK-018, TASK-020]
blocks: [TASK-022, TASK-031]
parent: null
---

## Summary
Define how predicted probabilities will be compared with observed outcomes and when calibration or retraining should be considered.

## Scope

### In scope
- Specify calibration diagnostics and reporting by campaign and decile.
- Define maturity requirement for the 60-day target window.
- Propose alert thresholds and governance for approving recalibration or retraining.

### Out of scope
- Automatic monthly retraining without sufficient matured outcomes.

## Deliverables
- Calibration and monitoring protocol.

## Acceptance Criteria
- [ ] Calibration is distinguished from ranking/discrimination.
- [ ] Monitoring waits for mature labels.
- [ ] Recalibration and retraining decisions require documented validation and approval.

## Test Plan
- Apply the protocol to a sample of predicted probabilities and observed outcomes, if available.

## Context
Scoring is monthly; calibration/retraining is evidence-driven, not automatically monthly.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
