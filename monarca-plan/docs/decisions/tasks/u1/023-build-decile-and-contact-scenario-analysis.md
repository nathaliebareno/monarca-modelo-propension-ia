---
id: TASK-023
title: "Build decile analysis and contact-volume simulations"
milestone: "M4: MVP Productization & Operations"
priority: 2
estimate: 3
blockedBy: [TASK-008, TASK-018, TASK-022]
blocks: [TASK-025, TASK-027]
parent: null
---

## Summary
Provide commercial analysis of deciles and alternative contact volumes within the approved capacity.

## Scope

### In scope
- Calculate decile-level population, predicted propensity and observed conversion when mature outcomes exist.
- Simulate 50,000, 80,000 and 120,000 contact scenarios.
- Estimate placements and costs with clear assumptions and distinguish estimates from observed outcomes.

### Out of scope
- Presenting scenario estimates as realized results.

## Deliverables
- Decile analysis table and scenario calculator/specification.

## Acceptance Criteria
- [ ] Each scenario shows population, assumptions, estimated placements and contact cost.
- [ ] The 120,000 reference capacity is enforced unless authorized otherwise.
- [ ] Observed and estimated metrics are clearly labeled.

## Test Plan
- Recalculate scenario outputs from formulas and verify boundary volumes.

## Context
The business strategy may choose different volumes or segments based on evidence.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
