---
id: TASK-029
title: "Execute experiment and capture campaign outcomes"
milestone: "M5: Experiment Readiness & Execution"
priority: 1
estimate: 5
blockedBy: [TASK-024, TASK-026, TASK-028]
blocks: [TASK-030]
parent: null
---

## Summary
Run the approved experiment and preserve assignment, contact and outcome records for all groups.

## Scope

### In scope
- Create and freeze randomized group assignments.
- Execute current-strategy and model lists within approved contact capacity.
- Maintain holdout suppression and prevent cross-group contact.
- Collect contact and response feedback and track the 60-day contracting window.

### Out of scope
- Changing allocation or eligibility mid-experiment without documenting and approving the change.

## Deliverables
- Experiment assignment register.
- Campaign execution and feedback datasets.

## Acceptance Criteria
- [ ] Every experimental customer has a stable group assignment.
- [ ] Contact activity is traceable and holdout contamination is monitored.
- [ ] Campaign outcomes are captured with dates and campaign IDs.
- [ ] Deviations are documented.

## Test Plan
- Reconcile assignment counts, delivered lists, contact records and outcome files.

## Context
Execute only after approvals; retain immutable experiment records.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
