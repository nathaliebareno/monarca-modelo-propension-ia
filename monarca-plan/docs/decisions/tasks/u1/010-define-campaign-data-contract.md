---
id: TASK-010
title: "Define campaign snapshot and point-in-time data contract"
milestone: "M2: Data Foundation & Governance"
priority: 1
estimate: 3
blockedBy: [TASK-005, TASK-009]
blocks: [TASK-011, TASK-014, TASK-016, TASK-022]
parent: null
---

## Summary
Specify the repeatable structure for campaign snapshots and their temporal metadata.

## Scope

### In scope
- Define campaign ID, cutoff date, reference date, availability date and extraction timestamp.
- Define customer-level grain, keys, schema version and source lineage.
- Define immutable snapshot and historical prediction retention rules.

### Out of scope
- Choosing a storage technology before TI assessment.

## Deliverables
- Campaign data contract and metadata specification.

## Acceptance Criteria
- [ ] Every campaign snapshot can be uniquely identified and reproduced.
- [ ] Cutoff and availability semantics are unambiguous.
- [ ] Historical snapshots and scores are not overwritten.

## Test Plan
- Validate the contract against the July 2026 pilot and a hypothetical later campaign.

## Context
The cutoff date is mandatory and configurable for each campaign.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
