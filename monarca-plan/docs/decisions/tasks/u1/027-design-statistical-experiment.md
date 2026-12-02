---
id: TASK-027
title: "Design experiment, holdout and statistical power analysis"
milestone: "M5: Experiment Readiness & Execution"
priority: 1
estimate: 5
blockedBy: [TASK-007, TASK-008, TASK-015, TASK-020, TASK-023]
blocks: [TASK-028]
parent: null
---

## Summary
Design a fair experiment to compare the current strategy with the propensity model and estimate incremental impact of contact.

## Scope

### In scope
- Define common eligible population and randomization approach, potentially stratified by relevant customer characteristics.
- Define current-strategy and model-treatment groups, plus a design capable of separating contact-channel effects: no-contact holdout and/or digital-only (push/email without call) arm, subject to feasible sample size and operational design. The digital-only arm estimates the incremental contribution of the call relative to digital channels; it is not interchangeable with a no-contact group.
- Include a randomized exploration sample of approximately 3–5% of campaign capacity (illustratively 4,000–6,000 of 120,000) among eligible customers not otherwise selected, to reduce feedback-loop/selection bias and preserve learning on lower-ranked customers. Treat the exact share and cost (illustratively COP 14–21 million at COP 3,500/contact) as a decision for power, capacity and business approval; account for it inside total capacity unless extra capacity is approved.
- Calculate sample size, statistical power, minimum detectable effect and feasible allocation under contact capacity.
- Predefine primary and secondary metrics, 60-day conversion window and any later repayment observation window.
- Define approval-rate measurement by experimental arm and how outcomes will be interpreted if lower-score customers are selected; agree with Risk whether a minimum score floor applies.
- Include the simplified break-even contact propensity (~0.9%) as a sensitivity reference only; evaluate actual economics using approval, take-up, contactability, margin and incremental effects.

### Out of scope
- Treating the illustrative 20/40/40 allocation as final without power analysis.
- Allowing control and treatment groups to have systematically different eligibility rules without explicit design rationale.

## Deliverables
- Experiment protocol and statistical power report.

## Acceptance Criteria
- [ ] Randomization unit, population, group allocation and capacity accounting are explicit.
- [ ] The design distinguishes strategy comparison from incremental contact impact and specifies whether a digital-only arm and no-contact arm are feasible and statistically powered.
- [ ] Random exploration share, randomization, capacity accounting and cost are explicit and approved.
- [ ] Approval rate by arm and any score-floor policy are defined with Risk.
- [ ] The design does not confuse propensity to contract with incremental impact caused by a call.
- [ ] Primary metrics, analysis plan and stopping rules are pre-specified.
- [ ] Risk and operational constraints are incorporated.

## Test Plan
- Independent methodological review by Analytics and approval by Marketing and Risk.

## Context
February 2027 is the intended experiment window, not a confirmed launch date.

## Definition of Ready
- [ ] Assumptions and approved decisions relevant to this task are documented.
- [ ] Required source data, access and dependencies are available or explicitly marked as blockers.
- [ ] A responsible owner is assigned before execution.

## Notes
Estimates are relative planning points, not calendar-day commitments. Re-estimate after discovery where uncertainty is high.
