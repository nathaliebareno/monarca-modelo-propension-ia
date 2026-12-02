---
id: TASK-024
title: "Define campaign feedback file and outcome data contract"
milestone: "M4: MVP Productization & Operations"
priority: 1
estimate: 3
blockedBy: [TASK-009, TASK-022]
blocks: [TASK-026, TASK-029, TASK-031]
parent: null
---

## Summary
Specify the file-based mechanism for Marketing and call center to return selection, contact, response and contracting outcomes.

## Scope

### In scope
- Define customer ID, campaign ID, selection status, contact attempts, contact date, contact status, response and contract outcome/date.
- Define controlled status values and denominator rules for contactability, response and conversion.
- Define reconciliation, duplicate handling and late-arriving outcomes.

### Out of scope
- Automated CRM integration in MVP.

## Deliverables
- Campaign feedback file template and data dictionary.

## Acceptance Criteria
- [ ] Template distinguishes selected, attempted, reached, responded and contracted.
- [ ] Each status has a definition and allowed values.
- [ ] Feedback can be linked to original score and model version.

## Test Plan
- Validate template with sample positive, negative, unreachable and duplicate cases.

## Context
Initial feedback ingestion is manual/file-based and is mandatory for MVP.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
