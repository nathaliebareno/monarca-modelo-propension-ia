---
id: TASK-022
title: "Build batch scoring, eligibility and decile output"
milestone: "M4: MVP Productization & Operations"
priority: 1
estimate: 5
blockedBy: [TASK-010, TASK-014, TASK-015, TASK-020, TASK-021, TASK-033]
blocks: [TASK-023, TASK-024, TASK-025, TASK-026]
parent: null
---

## Summary
Create a repeatable batch process that scores the campaign population, applies Risk-approved eligibility and produces ranked deciles.

## Scope

### In scope
- Reconstruct every predictor as-of the actual campaign scoring cutoff; do not reuse November pilot measurements as February production features unless they genuinely represent the same lookback and availability logic.
- Validate input schema, required fields, freshness, ranges and missingness before scoring.
- Compare the current campaign population and feature distributions with the pilot/training reference using PSI (overall population and relevant variables/score) before scoring; define review/block thresholds with Analytics rather than inventing universal cutoffs.
- Apply approved eligibility scenarios and score eligible customers.
- Generate probability, decile, priority and model/version metadata.
- Apply the Risk-approved delinquency filter, then select up to the approved top 120,000 within call-center capacity.
- Produce a deterministic rank 1..N with a documented tie-break rule, and an operational CSV containing `id_cliente` and `prioridad` (rank), plus governed audit output.

### Out of scope
- Overwriting prior campaign scores.
- Applying unapproved Risk filters.

## Deliverables
- Batch scoring workflow.
- Versioned scoring output schema.

## Acceptance Criteria
- [ ] Scoring can be reproduced for a campaign snapshot.
- [ ] Point-in-time feature reconstruction is tested for the live scoring date and aligned with training definitions.
- [ ] Schema and PSI checks run before scoring, with documented continue/review/stop behavior.
- [ ] Risk-approved mora filter is applied before top-N selection.
- [ ] Ranking is deterministic, unique and sequential 1..N, including deterministic tie-breaks.
- [ ] If the scoring job fails or a blocking quality/drift gate fails, the current approved selection rule is used; no partial or stale model list is released.
- [ ] Every output has model version, cutoff, probability, decile and eligibility status.
- [ ] Operational population follows approved Risk rules.

## Test Plan
- Run a batch on a controlled dataset and verify ranking, deciles, cutoff and eligibility behavior.

## Context
The operational CSV should contain customer identifier and priority; richer fields remain in governed analytical outputs.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
