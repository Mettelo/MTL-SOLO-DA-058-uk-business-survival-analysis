# Project Brief — MTL-IND-DA-008

## 1. Business context
A business support service must decide where to focus follow-up research before designing advice programmes. Published business survival data gives a comparable starting point but entrants from different years have different follow-up lengths.

## 2. Problem statement
Compare one consistent business birth cohort's published survival rate across selected UK geographies and/or industries to identify areas for further review.

## 3. Primary user and decision
Economic development officer at a fictional local business support service.

Which three supported segments show weaker survival relative to a stated comparator, and what additional evidence should be collected?

## 4. Data scope and grain
ONS Business Demography, UK reference tables, 2025 workbook (or latest comparable archived workbook) — [source](https://www.ons.gov.uk/businessindustryandtrade/business/activitysizeandlocation/datasets/businessdemographyreferencetable).

Download the amended 2025 reference workbook from the dataset page. Use published survival tables and matching cohort counts where available; read table footnotes and geography/industry coverage. Freeze one cohort and one follow-up horizon (e.g. 3-year survival only if published for that cohort). Do not mix provisional and revised vintages.

Birth cohort year; follow-up horizon; geography or SIC group; published survival percentage; cohort size/surviving enterprises if supplied; status/footnotes. Map exact workbook columns and separate published totals from detailed rows.

## 5. Required work
### 1. Work package 1
Locate survival table and note ONS definition, units, cohort/period, revisions and coverage. Select one comparison axis supported by table (geography OR industry), one cohort and one horizon.

### 2. Work package 2
Reshape selected workbook into tidy rows; preserve missing/suppressed values and exclude aggregate totals from detail ranking. Check duplicates and numeric parsing.

### 3. Work package 3
Rank eligible segments by published survival percentage and calculate percentage-point gap versus published UK or appropriate comparator. Show denominator where available and flag small cohorts.

### 4. Work package 4
Validate at least five cells against workbook; do not calculate a composite rate by averaging percentages unless valid weights and coverage are documented.

### 5. Work package 5
Build two or three charts and a focused review list with evidence, plausible questions (not causal explanations) and next data needed.

## 6. Technology and delivery constraints
Python/pandas, Excel/LibreOffice, SQL or Power BI optional. Use free/local tooling for the core. Record versions and local setup instructions, keep raw inputs unchanged, make configuration portable and limit data to the specified scope. Explain any deviations before interpreting results.

## 7. Out of scope
No insolvency prediction, lending decision, business-level data, causal analysis or claims that support programmes will increase survival.

## 8. Definition of success
- A single consistent cohort and follow-up horizon used; rates not confused with business deaths or insolvencies.
- At least five values checked against source; revisions and suppressed data handled.
- Comparator and percentage-point calculations correct; no unweighted aggregation claims.
- Three priorities trace to observations, with no causal or programme-impact claim.
A new reviewer can follow your instructions to obtain the same permitted data/subset, reproduce the evidence and understand its relevance to the decision. See [acceptance criteria](ACCEPTANCE_CRITERIA.md).

## 9. Suggested timeline
Days 1–2: source and discovery; days 3–5: implementation; days 6–8: validation and analysis; remaining time: documentation and submission. Keep total effort within 7–10 days.
