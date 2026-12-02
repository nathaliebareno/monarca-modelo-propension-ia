---
id: TASK-032
title: "Estimate bootstrap uncertainty intervals for model and business goals"
milestone: "M3: Baseline Modeling & Validation"
priority: 1
estimate: 3
blockedBy: [TASK-016, TASK-017]
blocks: [TASK-018, TASK-020, TASK-023, TASK-030]
parent: null
---

## Summary
Quantify sampling uncertainty in out-of-sample predictions and translate it into intervals for sponsor goals and business KPIs.

## Scope

### In scope
- Bootstrap out-of-sample predictions using a method consistent with the validation design and customer/campaign dependence.
- Produce intervals for Capture@k, lift, PR-AUC, conversion by list size, top-30% capture, cost per placed credit and other agreed targets where estimable.
- Present point estimates alongside intervals, with confidence level, resampling unit, repetitions and limitations documented.
- Distinguish statistical uncertainty from business target ranges or acceptable operating bands.

### Out of scope
- Treating intervals from a single pilot campaign as proof of performance across seasons or future campaigns.

## Deliverables
- Reproducible bootstrap procedure and interval report.

## Acceptance Criteria
- [ ] Intervals are computed from out-of-sample predictions, not in-sample fitted values.
- [ ] Resampling respects the validation design and repeated-customer structure where relevant.
- [ ] Each goal shows point estimate, interval, denominator and interpretation.
- [ ] Limitations from pilot size and single-campaign data are explicit.

## Test Plan
- Re-run the procedure with fixed seeds and independently verify selected interval calculations.

## Context
Business targets should not be communicated as falsely precise single numbers when the pilot supports a range of plausible outcomes.

## Definition of Ready
- [ ] Validation splits and out-of-sample predictions are available.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments.
