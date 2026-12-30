# Local build and reproducibility guide

## Recommended workflow
Download amended 2025 Business Demography reference workbook. Use pandas/openpyxl or Excel/LibreOffice to record sheet and exact cell reference with cohort and horizon. Preserve source rounding and suppressions, use original published comparator. Analyse one axis; no data scraping or proprietary sources.

## A practical two-week schedule
Day 1–2: verify source terms, record source freeze, profile and approve fixed scope. Day 3–5: implement R2–R3 and verify core artefact. Day 6–8: evaluate/validate T1–T5, reconcile K1–K4; remaining days: fix critical defects, clean rerun and complete sponsor recommendation. No new infrastructure requirements.

## Participant run contract
Record OS, local hardware where relevant, Python/runtime and exact dependency versions after testing (do not fabricate version pins). In your delivery README document exact commands or GUI steps for source acquire/restore, setup, transform/train/load, produce outputs, test/reconcile and reproduce/refresh. If script-based, include a command that runs the core task from the approved input/config and a separate evaluation/check command. Free equivalents allowed if all evidence reproduced.

## Output contract
`outputs/survival_comparison.csv`: cohort_year, horizon_years, segment, geography_or_sic, rate_pct, cohort_count_if_available, comparator, comparator_rate_pct, gap_pp, status, review_rank; preserve source sheet/row reference.

## Recovery
Missing input or incompatible schema: fail visibly, record error, recheck source and approved fallback. Do not overwrite raw files. Fix calculation/validation defects and rerun affected output. For model projects do not tune on held-out results; if changes follow review, declare post-test revision and new evaluation as appropriate. Record runtime actually observed, not promised service levels.