# Required Deliverables — D1–D6

## Mandatory data readiness gate (part of acquisition/discovery deliverable)

Before analysis, include the actual file name(s), source URL/edition, access date, byte size/hash, field mapping, five-row/cell inspection and scope/filter counts in `data/metadata/SOURCE_MANIFEST.md`. Demonstrate the approved source was opened and the required fields exist. Follow [download and access guide](../data/DOWNLOAD_GUIDE.md). If blocked, log the URL, problem and attempted equivalent route and obtain reviewer approval before using a different dataset. No screenshot-only deliverable or fabricated result.


Every output must have an executable or editable artefact where relevant, evidence of the result, date and status. Equivalent formats/paths are accepted only with an explicit mapping in the final evidence index. This is a solo assignment; do not add enterprise or team-sized requirements. No completed values in this master are claimed.

| ID | Required output and minimum contents | Requirement / gate |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md` + `docs/01-discovery/requirements.md` — workbook vintage, definitions and comparison design. | R1, AC1 |
| D2 | `analysis/survival_analysis.py`/notebook or reproducible Power Query/SQL — selected tidy table and gap logic. | R2–R3, AC2 |
| D3 | `outputs/survival_comparison.csv` + two or three charts — rates, gaps and sample/coverage context. | R3–R4, AC3 |
| D4 | `docs/03-validation/test_results.csv` — 5 source comparisons, eligibility, arithmetic and sorting. | R4, AC4 |
| D5 | `docs/04-handover/recommendation.md` — three priorities with evidence and next data required. | R5, AC5 |
| D6 | `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, all D/AC/T/K evidence, setup commands, reviewer access and assistance declaration. | AC6 |

## D1 — Discovery and source freeze
Before implementing, record the problem, R1–R5, decision, exact source/file/version, licence/credit, rights exceptions, scope, grain, data types, missing/suppressed rules, original SHA-256 and count/period, selected fields and predeclared metric or evaluation rules. Provide a source manifest and explain deviations. Do not use undocumented alternative data.

## D2 — Core implementation
`analysis/survival_analysis.py`/notebook or reproducible Power Query/SQL — selected tidy table and gap logic.

`outputs/survival_comparison.csv`: cohort_year, horizon_years, segment, geography_or_sic, rate_pct, cohort_count_if_available, comparator, comparator_rate_pct, gap_pp, status, review_rank; preserve source sheet/row reference.

Document actual commands, exact dependency versions, configuration and critical implementation decisions. Keep raw data unchanged. The deliverable must work on normal local equipment and not require paid infrastructure. Include open/refresh instructions for reports.

## D3 — Measurable outputs
`outputs/survival_comparison.csv` + two or three charts — rates, gaps and sample/coverage context.

| Metric | Formula / interpretation | Success target or reporting obligation |
|---|---|---|
| K1 — Survival rate | Published percentage at fixed cohort/horizon. | Five cells match source precision exactly. |
| K2 — Gap | Segment rate − comparator rate, in percentage points. | Independent calculation agrees. |
| K3 — Eligible coverage | Segments with published comparable rate / considered detail segments. | Report denominator, exclusions and suppressions. |
| K4 — Review ranking | Rank negative gaps using same comparator; handle ties and small/unknown denominators transparently. | 3 traceable priorities if available; no impact claim. |

Every reported metric must include observed result, unit, scope, denominator where applicable, source/implementation evidence and target status. A screenshot without data lineage and a file with no observed output are insufficient.

## D4 — Validation
Execute T1–T5 in [acceptance criteria](ACCEPTANCE_CRITERIA.md). Use `docs/03-validation/test_results.csv`; fill actual observations, evidence path, status, defect and retest. Include the independent reconciliation specified by the project. Illustrative fixture: A published 3-year survival rate of 55% against comparator 70% is −15 percentage points. Do not infer that a support scheme caused the gap or call it sector-wide if geography only.

## D5 — Sponsor handover
Provide a one-page recommendation (approximately 300–500 words) and runbook: 3 concrete findings with numbers/denominators or verified outputs, decision (Select three business-support research priorities based on weaker comparable survival rates; not infer reasons or programme effectiveness.), at least 2 next steps, at least 1 risk/unknown preventing a stronger claim, and actual target achievement/miss. If a target fails, recommend rework or retaining the existing process. Optional 3–5 minute walkthrough; not a prerequisite.

## D6 — Submission
Complete the final template with Git commit/tag, exact artefact paths, evidence for each D/AC/T/K identifier, cost, actual contribution and any external/AI assistance. Mettelo reviewer access required. No forced perfection or invented results.
