# MTL-IND-DA-008 — UK Business Survival Analysis

**Mettelo Individual Project** | Data Analytics | Beginner–Intermediate | 7–10 days | 1 participant

## Challenge
A business support service must decide where to focus follow-up research before designing advice programmes. Published business survival data gives a comparable starting point but entrants from different years have different follow-up lengths.

Compare one consistent business birth cohort's published survival rate across selected UK geographies and/or industries to identify areas for further review.

## Business decision
Which three supported segments show weaker survival relative to a stated comparator, and what additional evidence should be collected?

## Core objectives
1. Locate survival table and note ONS definition, units, cohort/period, revisions and coverage. Select one comparison axis supported by table (geography OR industry), one cohort and one horizon.
2. Reshape selected workbook into tidy rows; preserve missing/suppressed values and exclude aggregate totals from detail ranking. Check duplicates and numeric parsing.
3. Rank eligible segments by published survival percentage and calculate percentage-point gap versus published UK or appropriate comparator. Show denominator where available and flag small cohorts.
4. Validate at least five cells against workbook; do not calculate a composite rate by averaging percentages unless valid weights and coverage are documented.
5. Build two or three charts and a focused review list with evidence, plausible questions (not causal explanations) and next data needed.

## Official / published dataset
[ONS Business Demography, UK reference tables, 2025 workbook (or latest comparable archived workbook)](https://www.ons.gov.uk/businessindustryandtrade/business/activitysizeandlocation/datasets/businessdemographyreferencetable)

UK Open Government Licence as specified at https://www.data.gov.uk/dataset/3001e82d-e8d1-4317-a491-1b54d809e490/business_demography; credit Office for National Statistics, Business Demography, UK; OGL v3, subject to stated exceptions.

Raw data is sourced from the provider using the acquisition instructions, not bundled in this specification repo. Use the specified manageable subset. Source metadata must be captured before analysis.

## Core deliverables
- Tidy reproducible cohort comparison data and analysis notebook/SQL.
- Two or three labelled charts with percentage-point differences.
- One-page economic development investigation memo.

## Recommended stack
Python/pandas, Excel/LibreOffice, SQL or Power BI optional.

The core solution must be achievable without a required paid API, cloud subscription or production deployment. A local/free equivalent is acceptable. Timebox optional extensions; do not expand the scope.

## Start here
- [Business case study](project/BUSINESS_CONTEXT.md)
- [Project brief](project/PROJECT_BRIEF.md)
- [Required deliverables](project/DELIVERABLES.md)
- [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md)
- [Repository structure](project/REPOSITORY_STRUCTURE.md)
- [Data acquisition and source licence](data/README.md)
- [Individual contribution standard](CONTRIBUTIONS.md)
- [Submission guide](submission/SUBMISSION_GUIDE.md)
- [Final submission template](submission/FINAL_SUBMISSION.md)

## Individual submission
This repository is the challenge specification. Create your own delivery repository named `MTL-IND-DA-008-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, follow the repository structure, complete the final submission template, tag `v1.0-mettelo-submission`, and submit its URL. Work independently and declare external or AI-assisted contributions. Do not submit credentials or large raw files.

## Scope boundary
No insolvency prediction, lending decision, business-level data, causal analysis or claims that support programmes will increase survival.

---
**Mettelo — Built for What’s Next**
