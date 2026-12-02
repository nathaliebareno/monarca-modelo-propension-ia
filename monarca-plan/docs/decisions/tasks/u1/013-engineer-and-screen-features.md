---
id: TASK-013
title: "Create and evaluate candidate derived features"
milestone: "M2: Data Foundation & Governance"
priority: 2
estimate: 5
blockedBy: [TASK-011, TASK-012]
blocks: [TASK-017, TASK-019]
parent: null
---

## Summary
Build a controlled set of derived features and assess whether they improve the model without compromising temporal validity.

## Scope

### In scope
- Create justified features such as balance-to-income, balance-to-transactions, engagement index (campaign opened, App channel and transactions), transaction-by-channel interaction, activity bands and tenure bands.
- Treat a parsimonious set of approximately eight predictors as an initial hypothesis to test, not a fixed requirement; define the final set from point-in-time availability, quality, redundancy, interpretability and out-of-sample performance.
- Evaluate availability of trends, recency and frequency features where history permits.
- Compare feature sets under the same temporal validation design.

### Out of scope
- Adding features solely because they are available.
- Using future observations to calculate historical features.

## Deliverables
- Feature engineering pipeline and candidate feature report, including definitions for each ratio/index and missing/zero-denominator handling.

## Acceptance Criteria
- [ ] Every engineered feature has a reproducible definition and cutoff-safe calculation.
- [ ] Feature inclusion is supported by validation results.
- [ ] Derived features are calculated only from information available at the campaign scoring cutoff.
- [ ] The candidate feature set includes documented tests of balance/income, balance/transactions, engagement and channel interactions, without forcing their inclusion.
- [ ] Baseline and expanded feature sets are distinguishable.

## Test Plan
- Unit-check feature calculations and compare sample calculations to source records.

## Context
Keep the feature set parsimonious; additional features are not automatically better.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
