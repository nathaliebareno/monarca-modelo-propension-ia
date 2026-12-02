---
id: TASK-003
title: "Obtain data access and privacy approvals"
milestone: "M1: Discovery & Business Strategy"
priority: 2
estimate: 2
blockedBy: [TASK-001]
blocks: [TASK-004, TASK-005, TASK-011]
parent: null
---

## Summary
Secure authorized access to the data needed for exploration and model development.

## Scope

### In scope
- Request least-privilege access to approved sources.
- Confirm permitted purposes, retention constraints and handling requirements with Compliance and data owners.
- Record restrictions on sensitive fields and customer identifiers.

### Out of scope
- Changing privacy policy or broadening permitted use without approval.

## Deliverables
- Approved access list and permission evidence.
- Data handling requirements.

## Acceptance Criteria
- [ ] Required users or service identities have authorized access.
- [ ] Privacy and permitted-use constraints are documented.
- [ ] Unapproved sources are excluded from the working dataset.

## Test Plan
- Verify access using approved read-only queries or file checks.

## Context
Coordinate with Compliance and TI; do not copy customer data into uncontrolled locations.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
