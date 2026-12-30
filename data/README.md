# Data Sources and Acquisition

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


## Required dataset
**ONS Business Demography, UK reference tables, 2025 workbook (or latest comparable archived workbook)**

https://www.ons.gov.uk/businessindustryandtrade/business/activitysizeandlocation/datasets/businessdemographyreferencetable

## Acquisition steps
Download the amended 2025 reference workbook from the dataset page. Use published survival tables and matching cohort counts where available; read table footnotes and geography/industry coverage. Freeze one cohort and one follow-up horizon (e.g. 3-year survival only if published for that cohort). Do not mix provisional and revised vintages.

1. Record publisher, exact selected dataset/file/version URL and date of access before processing.
2. Preserve the source file locally in `data/raw/`; inspect the original headers and source notes. For generated sample data retain version/seed/configuration. Record file size and SHA-256 where practical.
3. Record the fixed scope/subset, data grain, field mapping and actual rows retained. Save derived or cleaned records to `data/processed/`; use relative/configurable paths.
4. Complete the [source manifest](metadata/SOURCE_MANIFEST.md) and data dictionary. If the official download changes or necessary fields are unavailable, stop and report it before using an alternative; use only documented fallback options in the brief.

## Key fields and grain
Birth cohort year; follow-up horizon; geography or SIC group; published survival percentage; cohort size/surviving enterprises if supplied; status/footnotes. Map exact workbook columns and separate published totals from detailed rows.

## Licence and attribution
UK Open Government Licence as specified at https://www.data.gov.uk/dataset/3001e82d-e8d1-4317-a491-1b54d809e490/business_demography; credit Office for National Statistics, Business Demography, UK; OGL v3, subject to stated exceptions.

For CC BY 4.0 information see https://creativecommons.org/licenses/by/4.0/. For OGL see https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/. Record any asset-specific exception and keep upstream notices if redistribution is permitted. Source-link access is used by default: this specification does not mirror raw data, and does not give permission to redistribute files beyond their upstream licences. No personal/confidential data may be added; no re-identification. Keep business context clearly labelled as fictional.

## Data handling
Do not commit bulk source data, model weights, secrets or personal information. Record acquisition and transformation commands. Preserve source codes and note missingness, revisions, measurement definition, sampling and limitations. A small derived aggregate may be included if licence and privacy checks permit it.


## Source freeze and data quality checkpoint
Read [source register](SOURCE_REGISTER.md) before acquisition. Record exact URI/version, bytes/hash, file/member name, observed schema/rows and licence notices. Complete field mapping and freeze project scope before analysis. No raw files are bundled by this master.


## Practical first steps

Follow the [main README's dataset instructions](../README.md#2-start-here-get-the-data) and the [guided walkthrough](../project/GETTING_STARTED.md#milestone-1--first-working-session-3090-minutes-excluding-large-downloadsinstallation) for the exact publisher navigation, file selection and first inspection. Record observed source version before work. Provider-listed links may change; large downloads have not been executed as part of this specification update.
