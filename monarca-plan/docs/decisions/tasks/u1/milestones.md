# Monarca – Implementation Milestones

Planning wave: `u1-monarca-propension`

This plan decomposes the approved PRD into 33 issue-ready tasks. Tasks are sequenced by dependencies; independent tasks within a milestone can proceed in parallel.

## M1: Discovery & Business Strategy

**Goal:** Understand the data, commercial baseline, constraints and business opportunity; approve the initial business strategy and MVP boundaries.

Tasks:
- `TASK-001` – Confirm project scope, stakeholders and decision owners (priority 2, estimate 2 points)
- `TASK-002` – Inventory available data sources and campaign history (priority 2, estimate 3 points)
- `TASK-003` – Obtain data access and privacy approvals (priority 2, estimate 2 points)
- `TASK-004` – Profile pilot data quality and distributions (priority 2, estimate 3 points)
- `TASK-005` – Audit variable temporal availability and campaign cutoffs (priority 1, estimate 5 points)
- `TASK-006` – Assess longitudinal and seasonal history sufficiency (priority 3, estimate 3 points)
- `TASK-007` – Validate commercial and financial baseline metrics (priority 2, estimate 3 points)
- `TASK-008` – Define initial business strategy from exploratory findings (priority 1, estimate 5 points)
- `TASK-009` – Approve MVP scope and stage gates (priority 1, estimate 2 points)

## M2: Data Foundation & Governance

**Goal:** Establish reliable, time-consistent datasets, feature definitions, campaign snapshots and risk eligibility scenarios.

Tasks:
- `TASK-010` – Define campaign snapshot and point-in-time data contract (priority 1, estimate 3 points)
- `TASK-011` – Build point-in-time pilot modeling dataset (priority 1, estimate 5 points)
- `TASK-012` – Publish feature dictionary and data quality rules (priority 2, estimate 3 points)
- `TASK-013` – Create and evaluate candidate derived features (priority 2, estimate 5 points)
- `TASK-014` – Design customer and campaign history retention (priority 2, estimate 3 points)
- `TASK-015` – Evaluate score and mora roles with Risk (priority 1, estimate 3 points)

## M3: Baseline Modeling & Validation

**Goal:** Build and evaluate a baseline propensity model, assess longitudinal feasibility, and select a viable modeling approach.

Tasks:
- `TASK-016` – Define modeling split, leakage controls and evaluation protocol (priority 1, estimate 3 points)
- `TASK-017` – Train baseline propensity model (priority 1, estimate 5 points)
- `TASK-018` – Evaluate baseline predictive and ranking performance (priority 1, estimate 5 points)
- `TASK-019` – Assess feasibility of longitudinal and deep-learning approaches (priority 3, estimate 3 points)
- `TASK-020` – Select model approach and document trade-offs (priority 1, estimate 3 points)
- `TASK-021` – Define calibration and monitoring thresholds (priority 2, estimate 3 points)
- `TASK-032` – Estimate bootstrap uncertainty intervals for model and business goals (priority 1, estimate 3 points)

## M4: MVP Productization & Operations

**Goal:** Deliver scoring, deciles, simulations, operational files, visual outputs and campaign feedback mechanisms.

Tasks:
- `TASK-022` – Build batch scoring, eligibility and decile output (priority 1, estimate 5 points)
- `TASK-023` – Build decile analysis and contact-volume simulations (priority 2, estimate 3 points)
- `TASK-024` – Define campaign feedback file and outcome data contract (priority 1, estimate 3 points)
- `TASK-025` – Deliver visual campaign results and Excel export (priority 2, estimate 5 points)
- `TASK-026` – Prepare operational CSV and campaign runbook (priority 1, estimate 3 points)
- `TASK-033` – Implement pre-scoring population and feature drift gate (priority 1, estimate 3 points)

## M5: Experiment Readiness & Execution

**Goal:** Approve and execute a statistically defensible experiment comparing the current strategy, the model and a no-contact holdout.

Tasks:
- `TASK-027` – Design experiment, holdout and statistical power analysis (priority 1, estimate 5 points)
- `TASK-028` – Obtain approvals and confirm experiment readiness (priority 1, estimate 2 points)
- `TASK-029` – Execute experiment and capture campaign outcomes (priority 1, estimate 5 points)
- `TASK-030` – Analyze experiment results and recommend business decision (priority 1, estimate 5 points)

## M6: Monitoring & Continuous Improvement

**Goal:** Monitor performance, preserve versions, calibrate when evidence is sufficient and decide whether retraining is warranted.

Tasks:
- `TASK-031` – Operationalize monitoring, calibration and model version governance (priority 2, estimate 5 points)

## Priority legend

- `1`: Urgent – critical path or launch gate.
- `2`: High – important for MVP or discovery.
- `3`: Normal – supporting or conditional work.
- `4`: Low – future/evolutionary work.

## Parallel work guidance

- During M1, data inventory/access, commercial baseline and initial profiling can proceed in parallel after kickoff.
- During M2, feature documentation, history design and Risk scenario work can proceed alongside dataset preparation once their inputs exist.
- During M3, baseline training and longitudinal feasibility assessment are parallel after the data and validation protocol are ready.
- During M4, decile/scenario analysis, feedback contract and visual reporting can proceed in parallel after scoring outputs are defined.
- Experiment design can proceed while the MVP is being productized, but launch is blocked until approvals and operational readiness are complete.
- M6 begins after experiment outcomes mature and the monitoring/governance process is established.


## Added work items

- **TASK-032 — Bootstrap uncertainty intervals (M3):** starts after the validation design and baseline training; feeds model comparison, scenario analysis and experiment impact interpretation.
- **TASK-033 — Pre-scoring drift gate (M4):** built after the reference dataset and model approach; must be ready before operational batch scoring and experiment launch.

These are integrated into the task manifest dependency graph. The model/operations stream now explicitly includes point-in-time production reconstruction, PSI drift checks, deterministic ranking, fallback to the current rule, and versioned lineage.
