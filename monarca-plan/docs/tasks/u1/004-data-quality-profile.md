# Pilot Data Quality Profile — Preliminary

Status: Preliminary analysis of the fictional July 2026 pilot, authorized for local analysis by the user. This does not close TASK-004: source inventory and formal access/privacy evidence remain pending.

## Source and scope

- Source: `monarca_clientes_campana.csv`, provided with the Monarca student guide and Internal Solution Brief.
- Campaign date: July 15, 2026.
- Extraction date: November 20, 2026.
- Grain: one row per customer, according to the student guide.
- The raw CSV was analyzed from the session attachment; it was not copied into the repository. This report contains only aggregate statistics.

## Structural checks

| Check | Result |
| --- | ---: |
| Data rows | 5,000 |
| Columns | 14 |
| Unique customer IDs | 5,000 |
| Duplicate rows | 0 |
| Blank cells | 0 |
| Target positives (`tomo_credito = 1`) | 375 |
| Target rate | 7.50% |

The observed target count and rate match the brief's reference of 375 positive outcomes among 5,000 records.

## Field profile

The identifier is text; `ciudad` and `canal_preferido` are categorical. The remaining fields are integer-valued. Binary fields contain only 0 and 1.

| Numeric field | Min | P25 | Median | P75 | Max | Distinct |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `edad` | 18 | 27 | 34 | 41 | 70 | 51 |
| `antiguedad_meses` | 1 | 10 | 17 | 26 | 72 | 72 |
| `ingreso_mensual_cop` | 1,300,000 | 1,822,000 | 2,621,000 | 3,742,000 | 23,639,000 | 2,801 |
| `saldo_promedio_3m_cop` | 38,000 | 488,000 | 924,000 | 1,725,000 | 25,342,000 | 2,484 |
| `transacciones_mes` | 0 | 5 | 8 | 12 | 34 | 34 |
| `score_crediticio` | 300 | 589 | 650 | 712 | 950 | 486 |
| `mora_12m` | 0 | 0 | 0 | 0 | 1 | 2 |
| `credito_previo` | 0 | 0 | 0 | 1 | 1 | 2 |
| `abrio_campana_anterior` | 0 | 0 | 0 | 1 | 1 | 2 |
| `pagos_credito_monarca_90d` | 0 | 0 | 0 | 0 | 3 | 4 |
| `tomo_credito` | 0 | 0 | 0 | 0 | 1 | 2 |

Categorical counts:

| Field | Counts |
| --- | --- |
| `ciudad` | Bogotá 1,682; Medellín 876; Cali 587; Barranquilla 522; Bucaramanga 289; Otra 1,044 |
| `canal_preferido` | App 3,401; Web 1,041; SMS 558 |

Binary counts:

| Field | 0 | 1 |
| --- | ---: | ---: |
| `mora_12m` | 4,301 | 699 |
| `credito_previo` | 3,491 | 1,509 |
| `abrio_campana_anterior` | 3,216 | 1,784 |
| `tomo_credito` | 4,625 | 375 |

## Descriptive target rates

These are descriptive rates in the pilot, not causal effects.

| Field / value | Records | Target rate |
| --- | ---: | ---: |
| `ciudad`: Bogotá | 1,682 | 7.02% |
| `ciudad`: Medellín | 876 | 8.90% |
| `ciudad`: Cali | 587 | 6.64% |
| `ciudad`: Barranquilla | 522 | 7.47% |
| `ciudad`: Bucaramanga | 289 | 7.61% |
| `ciudad`: Otra | 1,044 | 7.57% |
| `canal_preferido`: App | 3,401 | 8.17% |
| `canal_preferido`: Web | 1,041 | 6.34% |
| `canal_preferido`: SMS | 558 | 5.56% |
| `mora_12m`: 0 | 4,301 | 8.58% |
| `mora_12m`: 1 | 699 | 0.86% |
| `credito_previo`: 0 | 3,491 | 5.07% |
| `credito_previo`: 1 | 1,509 | 13.12% |
| `abrio_campana_anterior`: 0 | 3,216 | 3.30% |
| `abrio_campana_anterior`: 1 | 1,784 | 15.08% |

Differences between groups should not be interpreted as causal or used to change Risk eligibility policy. The mora field's use in eligibility remains a Risk decision.

## Data-quality findings and cautions

1. No missing cells, duplicate rows, duplicate IDs, or out-of-domain binary values were found in the provided file.
2. The target is imbalanced (7.5% positive); later model evaluation should emphasize ranking and minority-class metrics rather than accuracy alone.
3. `pagos_credito_monarca_90d` is measured relative to the November 20 extraction, after the July 15 campaign cutoff. Exclude it from pilot predictors unless point-in-time evidence proves an alternative historical value was available at the cutoff.
4. Income and balance maxima are high relative to their medians. The brief says the file is clean, but the units, source definitions, and treatment of extreme values should still be confirmed before modeling; no rows were removed or altered.
5. This profile does not validate production-source lineage, privacy approvals, or representativeness beyond what the provided brief states.

## Reproducibility

The checks were run locally against the provided CSV using row/column counts, per-field missingness, duplicate and unique-ID checks, integer ranges and quantiles, categorical counts, and target rates by category/binary value. No individual row values or customer identifiers are included here.
