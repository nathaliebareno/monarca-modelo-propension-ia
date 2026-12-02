# Monarca – Crédito Ya Propensity Model

This planning package converts the approved Monarca PRD into 33 small, dependency-aware implementation tasks.

## Planning wave
`u1-monarca-propension`

## Start here
1. Review `docs/tasks/u1/task-package.yaml` (canonical task manifest).
2. Review `docs/tasks/u1/milestones.md` (human-readable sequence and parallelism).
3. Review each task file in `docs/tasks/u1/`.

## Key project constraints
- The model predicts propensity to contract Crédito Ya, not credit approval, amount or default.
- Campaign cutoff is mandatory and configurable for each campaign.
- No predictor may use information unavailable at the campaign cutoff.
- `pagos_credito_monarca_90d` is excluded as a predictor for the July 2026 pilot.
- Risk owns eligibility policy; predictive usefulness does not authorize changing policy.
- MVP uses batch scoring, visual reporting, Excel/CSV and file-based campaign feedback.
- Deep/longitudinal models are conditional on sufficient history.
- Experiment allocation requires statistical power analysis and approval; digital-only and no-contact arms are distinct.
- The model plan includes champion/challenger candidates, point-in-time feature reconstruction, bootstrap uncertainty intervals, PSI drift gates, subgroup stability checks, deterministic batch ranking and fallback to the current rule.
- A randomized 3–5% exploration allocation is a proposed design to mitigate feedback-loop bias; final share requires capacity, power and business approval.
- Sponsor goals should be reported with point estimates and uncertainty intervals/ranges, not false precision.
