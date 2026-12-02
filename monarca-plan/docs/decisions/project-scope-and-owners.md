# Monarca Crédito Ya Propensity — Scope and Owners

Status: Draft based only on the student guide and Internal Solution Brief provided for the fictional case. Sponsor and area-owner review is pending.

## Objective

Estimate each customer's probability of taking Crédito Ya if offered, so CRM can prioritize campaign contacts within call-center capacity. The model prioritizes offers; it does not approve or deny credit.

## Scope

- Train and validate an explainable propensity baseline using the July 2026 pilot.
- Produce a ranked list and deciles with conversion, capture, and lift measures.
- Recommend contact volumes and explain the main model signals.
- Preserve the current Risk eligibility policy and final credit-approval process.
- Use batch scoring. Campaign-platform integration and real-time scoring remain out of scope for this phase.

## Success measures and operating constraints

| Measure | Current reference | Target |
| --- | ---: | ---: |
| Capture of customers who take the credit in the top 30% | 44% | >= 65% |
| Conversion of the contacted list | 11% | >= 16% |
| Cost per placed credit | COP 31,800 | <= COP 22,000 |

- The call center can contact up to 120,000 customers per campaign, subject to business confirmation.
- The July 15, 2026 pilot is the labeled dataset; outcomes are measured within 60 days.
- The February 2027 A/B test is the planned comparison with the current score-based rule.
- The existing no-mora eligibility filter and Risk approval remain in force.
- Candidate features must be available at the campaign cutoff. `pagos_credito_monarca_90d` is excluded from July 2026 pilot predictors because its 90-day window is measured before the November 20, 2026 extraction, after the campaign cutoff.
- Do not use gender, ethnicity, or religion. Compliance review of the proposed feature set remains required.

## Area-level responsibility draft

The source material identifies roles and teams, not individual names. The assignments below are therefore proposed accountable areas, not confirmed individual owners.

| Workstream / decision | Proposed accountable area | Source-grounded role | Confirmation needed |
| --- | --- | --- | --- |
| Business objective, campaign budget, and success targets | Growth sponsor | Vice President of Growth | Confirm sponsor and decision cadence |
| Campaign audience, CRM workflow, and campaign feedback | CRM and Campaigns | Three campaign analysts | Confirm one accountable lead |
| Call execution and contact outcomes | Call Center | Call-center coordinator | Confirm coordinator |
| Pilot analysis and propensity model | Data / Analytics | Project team is described as the data team | Confirm accountable lead |
| Eligibility policy and credit-risk approval | Credit Risk | Risk team | Confirm approver for preserving the mora filter |
| Permitted use, privacy, and sensitive-field review | Compliance / Data Protection | Compliance team | Confirm reviewer and evidence required |
| Data warehouse ownership and monthly batch execution | TI / Data Engineering | Data and engineering own the warehouse and production run | Confirm technical owner and access route |
| Financial definitions and validation of campaign economics | Pending | No Finance representative is identified in the source material | Name accountable area and confirm cost/margin definitions |

## Decisions and open items

### Supported by the provided brief

- The model predicts propensity to contract Crédito Ya, not credit approval, credit amount, or default.
- The score supplements campaign prioritization and does not change Risk eligibility or final approval.
- The existing campaign capacity and stated success metrics are planning references.
- The pilot, cutoff, extraction, and 60-day outcome window are as stated above.

### Pending confirmation

- Individual owners and the named lead for each accountable area.
- Finance ownership and the definitions of costs and net margin used in the success measures.
- Confirmation of the 120,000-contact capacity and campaign launch dates.
- Risk and Compliance approval of eligibility scenarios, permitted purpose, and candidate features.
- TI confirmation of production access, source locations, and monthly batch requirements.

## Review status

This draft is not sponsor-approved. Do not treat the proposed area assignments as confirmed commitments or mark the kickoff task complete until the sponsor and relevant area representatives review them.
