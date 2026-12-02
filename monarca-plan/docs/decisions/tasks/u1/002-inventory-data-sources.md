---
id: TASK-002
title: "Inventory available data sources and campaign history"
milestone: "M1: Discovery & Business Strategy"
priority: 2
estimate: 3
blockedBy: [TASK-001]
blocks: [TASK-004, TASK-005, TASK-006]
parent: null
---

## Summary
Identify the data sources required for customer, credit, digital behavior, campaign, contact and financial analysis.

## Scope

### In scope
- List source systems, owners, tables/files, refresh frequency, historical coverage and access route.
- Identify campaign outcomes, contact attempts, responses, credit originations and financial measures.
- Record potential additional sources without assuming they are available.

### Out of scope
- Building production ingestion pipelines.

## Deliverables
- Data-source inventory with owners and availability status.
- Source access and dependency register.

## Acceptance Criteria
- [ ] Each required source has an owner, location/reference, expected grain and availability status.
- [ ] Missing sources and access blockers are explicit.
- [ ] Historical campaign coverage is quantified where possible.

## Test Plan
- Have source owners confirm the inventory and access requirements.

## Context
The PRD calls for longitudinal customer and campaign history; do not assume that multiple mature campaigns already exist.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
