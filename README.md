# UK Business Survival Analysis

**MTL-SOLO-DA-058 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days · One participant**

## 1. What you are building

A business support service must decide where to focus follow-up research before designing advice programmes. Published business survival data gives a comparable starting point but entrants from different years have different follow-up lengths.

Your task: **Compare one consistent business birth cohort's published survival rate across selected UK geographies and/or industries to identify areas for further review.**

**Who needs your work?** Economic development officer at a fictional local business support service. At the end, your evidence should help them answer: Which three supported segments show weaker survival relative to a stated comparator, and what additional evidence should be collected?

This is a bounded, simulated professional assignment using published data. You are not expected to build a production system, and you do not need a team or a paid service.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [Amended 2025 reference workbook (849 KB)](https://www.ons.gov.uk/file?uri=%2Fbusinessindustryandtrade%2Fbusiness%2Factivitysizeandlocation%2Fdatasets%2Fbusinessdemographyreferencetable%2Fcurrent%2Fbusinessdemographyexceltables2025.xlsx)
- [ONS release and previous editions](https://www.ons.gov.uk/businessindustryandtrade/business/activitysizeandlocation/datasets/businessdemographyreferencetable)



**Dataset:** [ONS Business Demography, UK reference tables, 2025 workbook (or latest comparable archived workbook)](https://www.ons.gov.uk/businessindustryandtrade/business/activitysizeandlocation/datasets/businessdemographyreferencetable).

1. Go to the [ONS Business demography reference table](https://www.ons.gov.uk/businessindustryandtrade/business/activitysizeandlocation/datasets/businessdemographyreferencetable).
2. Under **Current edition**, download the XLSX workbook (publisher listing at review: approximately 849 KB, 2025 edition with amendment). If ONS replaces it, record the release date, amendment and exact workbook used.
3. Open the workbook and read notes. Find the business survival table; inspect cohort birth year, follow-up horizon, industry/geography, eligible births and survival rate/count. Choose one cohort, one horizon and one axis (geography OR industry), using a comparable published benchmark.

**What to look for:** Birth cohort year; follow-up horizon; geography or SIC group; published survival percentage; cohort size/surviving enterprises if supplied; status/footnotes. Map exact workbook columns and separate published totals from detailed rows.

**Data scope:** One ONS workbook vintage, one birth cohort, one follow-up horizon, and one geographic OR industry comparator axis. Do not combine incomparable cohorts or survey measures.

**Licence and attribution:** UK Open Government Licence as specified at https://www.data.gov.uk/dataset/3001e82d-e8d1-4317-a491-1b54d809e490/business_demography; credit Office for National Statistics, Business Demography, UK; OGL v3, subject to stated exceptions. Record the exact file, version, acquisition date, licence, hash where applicable and original source in your source manifest. Keep raw files locally; do not automatically publish them. See the [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md).

## 3. Questions your work must answer

1. Which eligible areas or industries have the lowest survival rates for the same cohort and horizon?
2. How large is the percentage-point gap to the selected published comparator?
3. Which three groups should be prioritised for further research, and what factors cannot be determined from these data?

These questions guide the analysis or build; the final recommendation should answer each with measured evidence, not assumed results.

## 4. How to complete the project

| Stage | What to do |
|---|---|
| 1. Read definitions | Identify the precise workbook sheet, table, cohort, follow-up horizon, denominator and suppression notes. Record the chosen comparator. |
| 2. Prepare a tidy table | Remove subtotals, repeated headers and incompatible cohorts; retain official rates or derive only from matching eligible count definitions. |
| 3. Analyse gaps | Calculate survival rate minus comparator in percentage points, rank eligible groups and report exclusions and coverage. |
| 4. Visualise and check | Create two or three charts; independently compare five source cells, gap arithmetic and sorting. |
| 5. Recommend | Give three evidence-linked review priorities and missing evidence such as business characteristics or economic conditions. Do not claim causal effects. |

**First checkpoint:** You can locate an actual survival-rate cell, its cohort, horizon and unit, and identify a compatible comparator.

**Tools:** Excel/LibreOffice or Python with pandas and openpyxl; use reproducible transformations and retain the original workbook. If you are new to the tools, start with the [guided walkthrough](project/GETTING_STARTED.md), which includes setup, checkpoints and troubleshooting. Learn the relevant concepts using [ONS business demography dataset notes](https://www.ons.gov.uk/businessindustryandtrade/business/activitysizeandlocation/datasets/businessdemographyreferencetable) · [Pandas Excel input](https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html).

## 5. What you must submit

- **D1:** `data/metadata/SOURCE_MANIFEST.md` + `docs/01-discovery/requirements.md` — workbook vintage, definitions and comparison design.
- **D2:** `analysis/survival_analysis.py`/notebook or reproducible Power Query/SQL — selected tidy table and gap logic.
- **D3:** `outputs/survival_comparison.csv` + two or three charts — rates, gaps and sample/coverage context.
- **D4:** `docs/03-validation/test_results.csv` — 5 source comparisons, eligibility, arithmetic and sorting.
- **D5:** `docs/04-handover/recommendation.md` — three priorities with evidence and next data required.
- **D6:** `submission/FINAL_SUBMISSION.md` and `CONTRIBUTIONS.md` — final commit/tag, evidence links, run instructions and assistance disclosure.

The [deliverables guide](project/DELIVERABLES.md) specifies the contents and evidence required for each deliverable. An editable report or runnable code is required where specified; screenshots alone are not enough.

## 6. How you know you have finished

- A single consistent cohort and follow-up horizon used; rates not confused with business deaths or insolvencies.
- At least five values checked against source; revisions and suppressed data handled.
- Comparator and percentage-point calculations correct; no unweighted aggregation claims.
- Three priorities trace to observations, with no causal or programme-impact claim.
- All five specified validation tests have recorded results (pass, fail or blocked with evidence).
- All required metrics have measured values and denominators, and the recommendation follows the evidence.
- Another person can reproduce the work from your instructions.

**Metrics to report:** Survival rate; Gap; Eligible coverage; Review ranking. See [success metrics and targets](project/SUCCESS_METRICS.md) for exact formulas and proposed decision thresholds. A model that misses a proposed target can still be a good submission if evidence is honest and the decision is justified; do not invent results.

**Illustrative example (not actual data):** A published 3-year survival rate of 55% against comparator 70% is −15 percentage points. Do not infer that a support scheme caused the gap or call it sector-wide if geography only.

## 7. Where to find the detailed instructions

| Read when | Document |
|---|---|
| Before you begin | [Guided walkthrough](project/GETTING_STARTED.md) • [Business case study](project/BUSINESS_CONTEXT.md) |
| Planning your work | [Project brief](project/PROJECT_BRIEF.md) • [Requirements and traceability](project/REQUIREMENTS_TRACEABILITY.md) • [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Building | [Local build guide](project/LOCAL_BUILD_GUIDE.md) • [Deliverables](project/DELIVERABLES.md) |
| Testing your work | [Success metrics](project/SUCCESS_METRICS.md) • [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) |
| Before submitting | [Assessment rubric](project/ASSESSMENT_RUBRIC.md) • [Submission guide](submission/SUBMISSION_GUIDE.md) |

## 8. Submit your own work

This is the master challenge repository. Create your own delivery repository named `MTL-SOLO-DA-058-<your-handle>` (or equivalent), follow the repository structure, invite your designated Mettelo reviewer, complete the [final submission template](submission/FINAL_SUBMISSION.md), tag `v1.0-mettelo-submission` and submit its URL. Follow the [solo contribution standard](CONTRIBUTIONS.md); declare assistance and do not commit credentials, environments or large raw files.

**Scope boundary:** No insolvency prediction, lending decision, business-level data, causal analysis or claims that support programmes will increase survival.

---
**Mettelo — Built for What’s Next**
