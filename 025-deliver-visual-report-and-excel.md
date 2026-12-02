---
id: TASK-025
title: "Deliver visual campaign results and Excel export"
milestone: "M4: MVP Productization & Operations"
priority: 2
estimate: 5
blockedBy: [TASK-009, TASK-022, TASK-023]
blocks: [TASK-026]
parent: null
---

## Summary
Provide Marketing with a visual way to inspect campaign scoring, deciles, scenarios and available outcomes, with Excel export.

## Scope

### In scope
- Display campaign summary, eligible population, deciles, propensities and scenario results.
- Provide historical comparisons when sufficient campaign history exists.
- Allow authorized Excel export.

### Out of scope
- Choosing a BI tool before technology evaluation.
- Making dashboard availability a prerequisite for scoring.

## Deliverables
- Visual reporting experience or approved implementation specification.
- Excel export.

## Acceptance Criteria
- [ ] Users can inspect required campaign metrics and download the permitted dataset.
- [ ] Access controls are applied.
- [ ] The scoring/list-generation process runs independently of the visual tool.

## Test Plan
- User acceptance test with Marketing using a sample campaign.

## Context
Technology selection is deferred to TI; this task defines and delivers the capability using the approved platform.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
