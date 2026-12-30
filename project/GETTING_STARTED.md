# Getting started — UK Business Survival Analysis

This guide is designed for a participant who has completed a course or bootcamp and is starting their first independently delivered professional project. It provides a path, not a completed solution.

## Before you start

- Read the [main README](../README.md) and [business case](BUSINESS_CONTEXT.md).
- Basic prerequisites: familiarity with files, Git/GitHub, and the tools named below. It is fine to learn one unfamiliar tool during the assignment.
- Create your own delivery repository; preserve the specification and document the master commit you used. Keep data local and never publish secrets.
- Excel/LibreOffice or Python with pandas and openpyxl; use reproducible transformations and retain the original workbook.
- For Python work, create an isolated environment (`python -m venv .venv`); activate it on your OS, install the packages your chosen method requires and record tested versions in `requirements.txt` or equivalent. For GUI tools, record product/version and save an editable project file.
- Learning references: [ONS business demography dataset notes](https://www.ons.gov.uk/businessindustryandtrade/business/activitysizeandlocation/datasets/businessdemographyreferencetable) · [Pandas Excel input](https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html).

## Milestone 1 — First working session (30–90 minutes, excluding large downloads/installation)

1. Go to the [ONS Business demography reference table](https://www.ons.gov.uk/businessindustryandtrade/business/activitysizeandlocation/datasets/businessdemographyreferencetable).
2. Under **Current edition**, download the XLSX workbook (publisher listing at review: approximately 849 KB, 2025 edition with amendment). If ONS replaces it, record the release date, amendment and exact workbook used.
3. Open the workbook and read notes. Find the business survival table; inspect cohort birth year, follow-up horizon, industry/geography, eligible births and survival rate/count. Choose one cohort, one horizon and one axis (geography OR industry), using a comparable published benchmark.

1. Confirm your file can be opened (or queried) and inspect the first few rows or records.
2. Write down the field names, units, source date, data grain and apparent quality issues. Record source provenance in the [data source documentation](../data/README.md).
3. Confirm your first checkpoint: **You can locate an actual survival-rate cell, its cohort, horizon and unit, and identify a compatible comparator.** If this fails, resolve it before building.

## Milestone 2 — Decide the scope and success measures (day 1–2)

Write `docs/01-discovery/requirements.md` in your own repository. In plain language, record the decision, stakeholder, scope, inputs, outputs and how you will verify them.

- Decision: Select three business-support research priorities based on weaker comparable survival rates; not infer reasons or programme effectiveness.
- Bounded scope: One ONS workbook vintage, one birth cohort, one follow-up horizon, and one geographic OR industry comparator axis. Do not combine incomparable cohorts or survey measures.
- Required questions:
  - Which eligible areas or industries have the lowest survival rates for the same cohort and horizon?
  - How large is the percentage-point gap to the selected published comparator?
  - Which three groups should be prioritised for further research, and what factors cannot be determined from these data?
- Record KPI definitions before analysis, using [success metrics](SUCCESS_METRICS.md). Freeze sample/split choices before scoring where applicable.

## Milestone 3 — Build and investigate (days 2–5, extend within timebox if needed)

### Step 1: Read definitions
Identify the precise workbook sheet, table, cohort, follow-up horizon, denominator and suppression notes. Record the chosen comparator.

### Step 2: Prepare a tidy table
Remove subtotals, repeated headers and incompatible cohorts; retain official rates or derive only from matching eligible count definitions.

### Step 3: Analyse gaps
Calculate survival rate minus comparator in percentage points, rank eligible groups and report exclusions and coverage.

Save reproducible code, queries or editable report files and intermediate evidence. Keep a short log of decisions and issues; don't copy an existing fully completed solution.

## Milestone 4 — Validate the result (days 5–7)

Create two or three charts; independently compare five source cells, gap arithmetic and sorting.

Run and record these project-specific checks:

- **T1 Cohort:** Inspect selected table for cohort and horizon; simulate mixed cohort row. Expected: Reject incomparable row from ranking.
- **T2 Suppression:** Fixture missing/suppressed value. Expected: Retain status; never zero or rank.
- **T3 Spot check:** Five source rows and selected comparator. Expected: Exact agreement with source.
- **T4 Percentage points:** Example 55% versus 70% comparator. Expected: −15 pp, not −15% relative.
- **T5 Ranked list:** Recompute sort and tie-break independently. Expected: Same ranked segments and clear comparator/eligibility.

A failure is a finding, not something to hide. Record exact observations, remediation and retest or mark the check blocked with an explanation. Keep source facts, fixtures and assumptions visibly separate.

## Milestone 5 — Communicate and submit (final days)

Give three evidence-linked review priorities and missing evidence such as business characteristics or economic conditions. Do not claim causal effects.

- D1: `data/metadata/SOURCE_MANIFEST.md` + `docs/01-discovery/requirements.md` — workbook vintage, definitions and comparison design.
- D2: `analysis/survival_analysis.py`/notebook or reproducible Power Query/SQL — selected tidy table and gap logic.
- D3: `outputs/survival_comparison.csv` + two or three charts — rates, gaps and sample/coverage context.
- D4: `docs/03-validation/test_results.csv` — 5 source comparisons, eligibility, arithmetic and sorting.
- D5: `docs/04-handover/recommendation.md` — three priorities with evidence and next data required.
- D6: complete the final submission and contribution record, with reviewer access.

Re-run from your documented setup, confirm links open, and apply the [assessment rubric](ASSESSMENT_RUBRIC.md). Submit following the [submission guide](../submission/SUBMISSION_GUIDE.md).

## Common difficulties

If tables are suppressed or not comparable, exclude those rows and record why. Do not confuse percentage-point gaps with relative percentage changes or mix different birth years.

If a publisher changes a download, document the original link, observed change and approved alternative before continuing. The source links are provider pointers, not a guarantee that every environment can download or restore the data. Do not manufacture missing source records.

## Worked interpretation (illustrative, not project output)

A published 3-year survival rate of 55% against comparator 70% is −15 percentage points. Do not infer that a support scheme caused the gap or call it sector-wide if geography only.

Your submission should contain your own observed values and a clear decision based on them.
