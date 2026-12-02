---
id: TASK-026
title: "Prepare operational CSV and campaign runbook"
milestone: "M4: MVP Productization & Operations"
priority: 1
estimate: 3
blockedBy: [TASK-014, TASK-022, TASK-024, TASK-025]
blocks: [TASK-028, TASK-029]
parent: null
---

## Summary
Package the prioritized customer list and operational instructions for campaign execution and feedback return.

## Scope

### In scope
- Generate the operational CSV with customer ID and priority, plus any approved operational fields.
- Document file naming, delivery, access, validation and exception handling, including schema/PSI gate failures, job failure, rollback and fallback to the current approved rule.
- Specify deterministic rank 1..N and tie-break behavior; CSV minimum columns are `id_cliente` and `prioridad`.
- Document version identifiers for model, feature definitions/code, scoring data snapshot and training data.
- Document how campaign results are returned through the feedback template.

### Out of scope
- Automatic call-center or CRM integration.

## Deliverables
- Operational CSV specification/sample.
- Campaign execution and feedback runbook.

## Acceptance Criteria
- [ ] CSV is ordered by approved priority and has no duplicate customer IDs unless explicitly permitted.
- [ ] Runbook identifies owners, handoffs and required feedback fields.
- [ ] A failed or blocked model run has a tested fallback to the current approved selection rule.
- [ ] Model, feature and data versions can be reconstructed for every campaign output.
- [ ] Operations can execute without dashboard dependency.

## Test Plan
- Conduct a dry run with Marketing and call-center representatives.

## Context
Capacity and eligibility rules must be enforced before file delivery.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
