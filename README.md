# Macao Tourism and Hotel Accommodation Recovery

CISC7204 · Class D · Team 05

## Start here

- [Main analysis notebook](Macao_Tourism_Recovery_Aligned.ipynb)
- [Historical offline snapshot](START_HERE_Results_and_Figures.html) (original Figures 01–14)

## Research design

The panel contains 108 months from January 2017 to December 2025. The primary comparison retains 2017–2019 and 2023–2025 same-month means. The focused endpoint compares 2025 with 2019. Individual recovery years remain visible. RQ1 concerns recovery levels, RQ2 monthly distribution, and RQ3 arrivals–occupancy associations across three periods. Visitor composition provides supporting evidence.

## Folder structure

- data/: validated monthly input, official annual occupancy, annual accommodation context, corrected MICE inputs and provenance.
- raw/core/: 18 original official visitor and accommodation Excel files.
- raw/mice/: original MICE workbooks supporting the corrected quarterly series.
- figures/: 16 numbered PNG figures. Figures 01–08 cover period comparisons and supporting analyses; 09–11 cover the endpoint and recovery under both benchmarks; 12 shows the core period-specific associations; 13 is accommodation context; 14 is corrected MICE context. Figures 15 and 16 cover visitor composition and STL.
- tables/: 19 numbered CSV result tables.
- validation/: cross-check report, quarterly differences and verification outputs.
- scripts/prepare_core_data.py: rebuilds the monthly panel from original Excel files.
- run_analysis.py: rebuilds baseline Figures 01–14 and Tables 01–17 without Jupyter.

## Reproduce the analysis

Use Python 3.12 and run these commands from this project directory:

```sh
python -m pip install -r requirements.txt
python run_analysis.py
jupyter lab
```

To reconstruct the core data from the original workbooks first:

```sh
python scripts/prepare_core_data.py
python run_analysis.py
```

All notebook code cells have been executed in sequence in a fresh variable namespace. Rebuilding the core panel from the included 18 workbooks reproduced all five indicators for all 108 months. Annual accommodation, official annual occupancy and corrected MICE series are retained as prepared inputs with provenance; their extraction is not performed by run_analysis.py.

## Definitions and source language

Count indicators measure trips or registrations. Occupancy is recorded on a 0–100 percentage scale. Hotel guests include resident guests and differ from overnight visitor trips. The selected revised 2019 guest total is 14,102,425.

Table 02 contains an unweighted mean of monthly occupancy rates; table 11 contains official annual occupancy. The annual endpoint figure uses the official annual values. An index of 100 matches the stated benchmark. Raw-count correlations and index correlations are different measures.

MICE participants are participants and attendees under the overall-table definition, not just visiting tourists. MICE is not a concert series. source_markets_internal_check_only.csv has passed internal reconciliation but has not undergone a complete independent cell-level check, so it is not used in formal figures. Hong Kong and the regional map are outside the unified core analysis.

All project-authored explanations are in English. Original official workbooks, sheet names and verbatim source quotations in table_notes.json retain their original multilingual text to preserve provenance. The data extraction code necessarily retains Chinese header-matching strings.

## Regional map coverage

The teammate's original map covers 13 selected destinations and compares 2024 with 2019. It does not cover every Asian destination, and arrival definitions differ. Missing data must be distinguished from zero recovery. Such a map may be used as explicitly labelled supplementary context, with a source/definition note; it should not be used for a complete regional ranking or as evidence for the core 2025 comparison. No map is included in this package.

The original teammate folder is unchanged. Copy or extract this whole directory together. Start the notebook from the project root. The HTML is a snapshot of the included results; re-running Python updates PNG and CSV outputs, and the HTML must be regenerated separately to reflect later changes.

## RQ3 occupancy regression

From the project root, run:

```sh
python scripts/analyze_occupancy.py
python scripts/check_rq3_sensitivity.py
```

Table 18 reports the phase and month specifications and HAC lag checks. Table 19 reports the comparison with year fixed effects and the recovery-only sample. Table 18 coefficients are per million visitor trips. Table 19 coefficients are per 100,000 visitor trips. Both express occupancy differences in percentage points.

## Final report analysis

Use the notebook to regenerate Figure 15 (visitor composition waterfall), Figure 16 (exploratory STL), and the RQ3 regression tables. After running the notebook, run python rq1-composition/reproduce_rq1_composition.py to regenerate the RQ1 composition table and check Figure 15 against the input counts. The included SVG is the reviewed vector export. See dashboard/README.md for the interactive dashboard. The offline HTML is the earlier baseline snapshot.

