---
id: TASK-012
title: "Publish feature dictionary and data quality rules"
milestone: "M2: Data Foundation & Governance"
priority: 2
estimate: 3
blockedBy: [TASK-004, TASK-005, TASK-011]
blocks: [TASK-013, TASK-016]
parent: null
---

## Summary
Document the business meaning, source, temporal behavior and validation rules for each modeling feature.

## Scope

### In scope
- Document definitions, types, allowed values, missingness treatment and temporal lineage.
- Define quality checks and handling for invalid or out-of-range values.
- Mark fields as predictor candidate, target, identifier, descriptive-only or excluded.

### Out of scope
- Undocumented transformations.

## Deliverables
- Feature dictionary and data quality specification.

## Acceptance Criteria
- [ ] Every dataset field has a documented role and definition.
- [ ] Excluded fields have a reason.
- [ ] Quality rules can be executed or manually verified.

## Test Plan
- Review dictionary against the built dataset and source definitions.

## Context
Use the PRD's pilot variable list and temporal audit as the source of truth.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
