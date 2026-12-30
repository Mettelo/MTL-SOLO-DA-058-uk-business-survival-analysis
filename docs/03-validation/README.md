# Validation and assurance

Run all tests in [acceptance criteria](../../project/ACCEPTANCE_CRITERIA.md), complete `test_results.csv` with actual results, and attach independently calculated evidence. Record evaluator, timestamp, environment, defects and retests. Do not convert NOT RUN to PASS without proof.

| Test ID | Procedure | Expected observable result |
|---|---|---|
| T1 Cohort | Inspect selected table for cohort and horizon; simulate mixed cohort row. | Reject incomparable row from ranking. |
| T2 Suppression | Fixture missing/suppressed value. | Retain status; never zero or rank. |
| T3 Spot check | Five source rows and selected comparator. | Exact agreement with source. |
| T4 Percentage points | Example 55% versus 70% comparator. | −15 pp, not −15% relative. |
| T5 Ranked list | Recompute sort and tie-break independently. | Same ranked segments and clear comparator/eligibility. |

Report K1–K4 per [success metrics](../../project/SUCCESS_METRICS.md).