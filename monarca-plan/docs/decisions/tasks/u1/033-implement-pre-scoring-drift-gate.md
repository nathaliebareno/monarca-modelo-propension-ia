---
id: TASK-033
title: "Implement pre-scoring population and feature drift gate"
milestone: "M4: MVP Productization & Operations"
priority: 1
estimate: 3
blockedBy: [TASK-011, TASK-012, TASK-014, TASK-020]
blocks: [TASK-022, TASK-026, TASK-028]
parent: null
---

## Summary
Detect material differences between the current campaign population and the model's pilot/training reference before operational scoring.

## Scope

### In scope
- Calculate PSI for relevant predictors, population characteristics and model score where available.
- Compare the current scoring snapshot with the July pilot/training reference and document seasonal interpretation (including July-to-February differences).
- Define thresholds and actions (continue, investigate, require approval, block scoring) based on sample size and feature behavior.
- Log results with campaign ID, cutoff, reference version and scoring-data version.

### Out of scope
- Automatically assuming every PSI movement is harmful or changing model parameters without validation.

## Deliverables
- Reproducible PSI checks and pre-scoring drift report/gate.

## Acceptance Criteria
- [ ] PSI is calculated consistently for agreed features and score/population.
- [ ] Thresholds and actions are approved and documented rather than assumed universal.
- [ ] Drift report is produced before each production batch scoring run.
- [ ] Blocking drift or data-quality failures prevent release and invoke the approved fallback process.

## Test Plan
- Test on pilot data and deliberately shifted distributions to verify alerts and blocking behavior.

## Context
Seasonality can make the February scoring population differ from July; the model must not score blindly on an unexamined population shift.

## Definition of Ready
- [ ] Point-in-time scoring snapshot and reference population are available.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments.
