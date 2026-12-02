---
id: TASK-016
title: "Define modeling split, leakage controls and evaluation protocol"
milestone: "M3: Baseline Modeling & Validation"
priority: 1
estimate: 3
blockedBy: [TASK-005, TASK-010, TASK-011, TASK-012]
blocks: [TASK-017, TASK-018, TASK-020]
parent: null
---

## Summary
Specify a reproducible validation design before model fitting, including temporal safeguards and baseline metrics.

## Scope

### In scope
- Define train/validation/test approach appropriate to available data.
- Define cross-validation where appropriate and temporal holdout checks.
- Predefine ranking metrics: Capture@k (including top 30% and operational list sizes), lift, PR-AUC and expected conversion by list size; include calibration diagnostics separately.
- Do not use accuracy as a model-selection metric for this imbalanced propensity problem. Do not apply SMOTE or under/over-sampling by default; preserve the natural prevalence for probability calibration and ranking comparisons. Any alternative weighting/sampling experiment must be isolated and evaluated for calibration as well as ranking.
- Define champion/challenger comparison: champion candidate is logistic regression with splines or binning/WoE for interpretability and Risk familiarity; challenger is a gradient-boosted model with monotonicity constraints where justified.
- Specify subgroup stability checks for capture and conversion by tenure, channel and city, plus age-band monitoring even if age is excluded from predictors.
- Specify out-of-sample bootstrap intervals for all sponsor goals and key metrics.

### Out of scope
- Random splits that permit customer or temporal leakage without justification.

## Deliverables
- Model validation protocol.

## Acceptance Criteria
- [ ] Split logic is documented and reproducible.
- [ ] Metrics include Capture@k, lift, PR-AUC and expected conversion by list size; calibration is reported separately and accuracy is not the primary selection criterion.
- [ ] Champion/challenger models and comparison protocol are specified.
- [ ] Bootstrap confidence intervals are specified for business goals and key metrics.
- [ ] Subgroup stability checks and non-use of SMOTE/subsampling by default are documented.
- [ ] Leakage and overfitting checks are specified before training.

## Test Plan
- Review protocol against dataset dates, target window and repeated-customer structure.

## Context
The pilot is a single campaign; limitations on generalization must be explicit.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
