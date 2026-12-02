---
id: TASK-005
title: "Audit variable temporal availability and campaign cutoffs"
milestone: "M1: Discovery & Business Strategy"
priority: 1
estimate: 5
blockedBy: [TASK-002, TASK-003]
blocks: [TASK-008, TASK-010, TASK-011, TASK-016]
parent: null
---

## Summary
Determine whether each candidate predictor was both valid and available at the campaign cutoff, preventing future information from entering training.

## Scope

### In scope
- For every field, document event/reference date, availability date, extraction date and derivation window.
- Validate the July 15, 2026 pilot cutoff and 60-day target window.
- Exclude pagos_credito_monarca_90d from pilot predictors because its extraction-relative window is after the campaign.
- Define a configurable cutoff for every future campaign snapshot.

### Out of scope
- Assuming extraction date equals information availability date.
- Using post-campaign fields as predictors.

## Deliverables
- Variable temporal lineage matrix.
- Leakage assessment and exclusion list.
- Campaign cutoff rule.

## Acceptance Criteria
- [ ] Every candidate predictor has temporal evidence or is marked unusable pending evidence.
- [ ] The pilot target window and cutoff are documented.
- [ ] The payments variable is excluded from pilot predictors.
- [ ] A future campaign can be reconstructed using only information available at its cutoff.

## Test Plan
- Perform a point-in-time review on a sample of variables and verify no post-cutoff records are included.

## Context
Pilot campaign: 2026-07-15. Extraction: 2026-11-20. Target: contract within 60 days after campaign.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
