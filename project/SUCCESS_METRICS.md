# Success outcomes and measurement contract

**Business decision:** Select three business-support research priorities based on weaker comparable survival rates; not infer reasons or programme effectiveness.

**Tested scope:** One ONS workbook vintage, one birth cohort, one follow-up horizon, and one geographic OR industry comparator axis. Do not combine incomparable cohorts or survey measures.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Survival rate | Published percentage at fixed cohort/horizon. | Five cells match source precision exactly. |
| K2 — Gap | Segment rate − comparator rate, in percentage points. | Independent calculation agrees. |
| K3 — Eligible coverage | Segments with published comparable rate / considered detail segments. | Report denominator, exclusions and suppressions. |
| K4 — Review ranking | Rank negative gaps using same comparator; handle ties and small/unknown denominators transparently. | 3 traceable priorities if available; no impact claim. |

## Worked calculation (illustrative only)
A published 3-year survival rate of 55% against comparator 70% is −15 percentage points. Do not infer that a support scheme caused the gap or call it sector-wide if geography only.

## Completion versus usefulness
Hard gates: source rights/provenance, required outputs, no fabricated results, test integrity, correct calculations, reproducibility and business recommendation. Proposed prototype performance targets (accuracy, coverage, forecast improvement) test a hypothesis; a miss requires a candid documented outcome, not a manipulated result. No claim of production performance or savings without measured evidence.

Record each K1–K4 in `outputs/metrics.csv` or equivalent with metric_id, scope, method, numerator, denominator, value, unit, target, status, evidence_path. Use blank/NA only where a ratio is undefined or a metric unsupported; state reason. Do not count unavailable data as zero.