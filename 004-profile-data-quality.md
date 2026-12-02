---
id: TASK-004
title: "Profile pilot data quality and distributions"
milestone: "M1: Discovery & Business Strategy"
priority: 2
estimate: 3
blockedBy: [TASK-002, TASK-003]
blocks: [TASK-008, TASK-011, TASK-012]
parent: null
---

## Summary
Explore the 5,000-row pilot and any approved additional sources to assess completeness, distributions, anomalies and representativeness.

## Scope

### In scope
- Profile row counts, duplicates, missingness, ranges, category cardinality and target prevalence.
- Inspect class imbalance and unusual distributions.
- Compare available pilot fields with the PRD data dictionary.

### Out of scope
- Correcting source systems or imputing without documented rules.

## Deliverables
- Exploratory data quality report.
- Issue log with severity and recommended treatment.

## Acceptance Criteria
- [ ] All available fields have documented quality statistics.
- [ ] Duplicate and missing-value checks are reported.
- [ ] The 7.5% pilot target rate is verified against source data or discrepancies are explained.

## Test Plan
- Re-run profiling and confirm reproducible counts and summaries.

## Context
Pilot reference: 5,000 records; 375 target positives (7.5%), subject to verification against the actual file.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
