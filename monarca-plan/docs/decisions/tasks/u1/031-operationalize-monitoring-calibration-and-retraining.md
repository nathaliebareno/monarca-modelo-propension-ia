---
id: TASK-031
title: "Operationalize monitoring, calibration and model version governance"
milestone: "M6: Monitoring & Continuous Improvement"
priority: 2
estimate: 5
blockedBy: [TASK-014, TASK-021, TASK-024, TASK-030]
blocks: []
parent: null
---

## Summary
Establish the ongoing process for monitoring the model, calibrating probabilities and deciding whether retraining is justified.

## Scope

### In scope
- Monitor predictive, commercial, financial, stability and risk indicators by campaign.
- Track PSI by predictor and for the score/population; define thresholds, investigation and stop/review actions.
- At 60 days, compare observed conversion by decile with expected conversion and assess calibration after outcomes mature.
- Monitor Capture@k and conversion by tenure, channel and city, plus age bands as a fairness/stability diagnostic even if age is not used by the model.
- Preserve a randomized 3–5% exploration sample per campaign (or approved alternative) to observe outcomes outside the model-selected population and reduce feedback-loop bias.
- Compare predicted probabilities with mature observed conversion.
- Define review cadence, alert handling, approval and rollback/version retention.
- Preserve prior scores and model artifacts; assess retraining only with sufficient new data.

### Out of scope
- Automatic monthly recalibration or retraining without evidence and approval.

## Deliverables
- Monitoring dashboard/report specification or implementation.
- Model maintenance and version governance runbook.

## Acceptance Criteria
- [ ] Monitoring distinguishes ranking performance from calibration.
- [ ] PSI is reported for variables and score, with documented thresholds and actions.
- [ ] Mature 60-day conversion by decile is compared with expected conversion.
- [ ] Segment and age-band stability are reviewed with sample-size caveats.
- [ ] Random exploration outcomes are incorporated into governed model evaluation and retraining datasets.
- [ ] Mature outcomes are required before calibration assessment.
- [ ] Every model release has validation evidence and a version identifier.
- [ ] Historical predictions remain reproducible and are never overwritten.

## Test Plan
- Simulate a monitoring cycle and verify version traceability and recalibration decision workflow.

## Context
Monthly scoring does not imply monthly retraining; updates are evidence-driven.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
