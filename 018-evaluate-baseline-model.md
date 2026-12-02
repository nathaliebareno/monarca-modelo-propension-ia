---
id: TASK-018
title: "Evaluate baseline predictive and ranking performance"
milestone: "M3: Baseline Modeling & Validation"
priority: 1
estimate: 5
blockedBy: [TASK-016, TASK-017, TASK-032]
blocks: [TASK-020, TASK-021, TASK-023]
parent: null
---

## Summary
Evaluate the baseline model against the predefined validation protocol and business-oriented ranking metrics.

## Scope

### In scope
- Calculate PR-AUC, Capture@k at the top 30% and operational cutoffs, lift, precision/recall as supporting diagnostics, and expected conversion across alternative list sizes. Do not use accuracy as a selection metric.
- Evaluate decile conversion and compare with current selection baseline where data supports it.
- Assess stability by tenure, channel and city; inspect age-band outcomes even if age is not a predictor. Quantify uncertainty using bootstrap intervals on out-of-sample predictions.

### Out of scope
- Claiming that pilot retrospective performance guarantees campaign lift.

## Deliverables
- Baseline evaluation report and limitations.

## Acceptance Criteria
- [ ] All predefined metrics are reported with definitions.
- [ ] Top-30% capture and decile results are reproducible.
- [ ] Champion and challenger are compared on the same out-of-sample folds and ranking/calibration criteria.
- [ ] Capture, lift, PR-AUC, expected list conversion and sponsor targets include bootstrap uncertainty intervals.
- [ ] Segment results identify small-sample limitations and potential disparate performance.
- [ ] Champion and challenger are compared on the same out-of-sample folds and ranking/calibration criteria.
- [ ] Capture, lift, PR-AUC, expected list conversion and sponsor targets include bootstrap uncertainty intervals.
- [ ] Segment results identify small-sample limitations and potential disparate performance.
- [ ] Limitations from single-campaign data and sample size are explicit.

## Test Plan
- Independently recompute key metrics from saved predictions and labels.

## Context
Keep the primary business metrics distinct: top-30% capture, list conversion and cost per placed credit.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
