---
id: TASK-017
title: "Train baseline propensity model"
milestone: "M3: Baseline Modeling & Validation"
priority: 1
estimate: 5
blockedBy: [TASK-009, TASK-011, TASK-012, TASK-013, TASK-016]
blocks: [TASK-018, TASK-020, TASK-021]
parent: null
---

## Summary
Train a reproducible baseline model to estimate the probability that an eligible customer contracts Crédito Ya.

## Scope

### In scope
- Fit the interpretable champion candidate: logistic regression with splines or binning/WoE, subject to data support and review with Risk.
- Fit a challenger gradient-boosted model with monotonicity constraints for variables where the expected direction is defensible.
- Keep the natural class prevalence; do not use SMOTE or under-sampling by default.
- Record preprocessing, features, parameters, random seeds and model artifact.
- Keep target and predictor windows separated.

### Out of scope
- Building a credit default or loan-amount model.

## Deliverables
- Champion and challenger model artifacts and reproducible training pipelines, with a comparison-ready experiment record.
- Experiment tracking record.

## Acceptance Criteria
- [ ] Training is reproducible from versioned data and code.
- [ ] Model outputs customer-level probabilities.
- [ ] Both champion and challenger are trained on the same point-in-time dataset and validation splits.
- [ ] Any monotonicity constraint has a documented business rationale; no sampling method has silently altered prevalence.
- [ ] Training uses only approved predictors and the agreed validation protocol.

## Test Plan
- Run training end-to-end and verify deterministic or documented repeatable outputs.

## Context
The model predicts propensity to contract, not approval or default risk.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
