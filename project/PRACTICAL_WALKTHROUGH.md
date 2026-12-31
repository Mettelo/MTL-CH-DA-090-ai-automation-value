# Practical implementation walkthrough

This is step-by-step guidance, not completed solution code. Ten paired reporting tasks over fixed 2019–2023 World Bank indicators and four countries (GBR, NGA, KEN, GHA). One participant compares manual and assisted workflows on identical frozen inputs; no causal claim or unobserved realised savings.

## Phase 0 — make inputs ready
Open both supplied CSVs (or equivalent official JSON responses); inspect GBR for 2023 in each indicator and verify units. Start T01 only after source manifest is complete. Complete [source manifest](../data/metadata/SOURCE_MANIFEST.md); record file hashes, field mapping and baseline counts before selecting evaluation examples.

### First practical check: acquire and inspect both indicators
For the bundled CSVs, open `data/raw/population.csv` and `data/raw/urban_share.csv` in Excel/LibreOffice; confirm four unique country rows and five year columns. For the optional JSON API fallback, run:

```sh
python -c "import json; a=json.load(open('data/raw/population.json')); print(a[0]); print(a[1][0])"
```

If using publisher CSV ZIP fallback instead of the bundled files, save extracted indicator tables as population.csv and urban_share.csv, **not** JSON. World Bank download CSV often includes metadata rows before headers; inspect top rows and use the actual header (Country Code, indicator columns and years). Filter GBR/NGA/KEN/GHA and 2019–2023. Use null/blank as missing. In a workbook or script pivot to one row per country-year-indicator and validate 40 possible cells before starting tasks. For T01 calculate reference manually, then time manual and assisted outputs independently; don't count setup time as task time without explicit disclosure.

## Phase 1 — Prepare

Open both bundled indicators; extract 4 countries × 5 years × 2 indicators (40 possible cells); check metadata, null counts and units. Freeze sources and prepare verified reference answers for 10 tasks separately.

**Checkpoint:** Open both supplied CSVs (or equivalent official JSON responses); inspect GBR for 2023 in each indicator and verify units. Start T01 only after source manifest is complete.

## Phase 2 — Design

Define manual workflow (spreadsheet/query + writing) and assisted workflow (same source facts + local model + human validation). Set same task constraints, output format and timing rules; include validation/rework time.

**Checkpoint:** Save decisions and working artefact; verify one example independently.

## Phase 3 — Build and execute

Run all 10 paired tasks with alternating method order (odd manual first, even assisted first) and reset state. Capture actual minutes and errors; do not invent timings or omit failed attempts.

**Checkpoint:** Record commands, settings and raw evidence before scoring.

## Phase 4 — Validate and compare

Score both outputs against reference answers: numeric facts, units, missingness, unsupported claims. Compare median paired time change, accuracy and rework. Model hypothetical value using stated hourly cost and usage volume with low/base/high assumptions.

**Checkpoint:** Reconcile actual vs expected including failures; retain denominators.

## Phase 5 — Review and hand over

Recommend adopt/revise/retain manual based on accuracy and measured time; report single-operator learning effects, model download/setup exclusions and uncertainty.

**Checkpoint:** Link to evidence and write honest stakeholder decision with limitations.


## Metrics
paired time change=manual minutes−assisted minutes incl validation; median paired difference; accuracy=correct facts / required facts incl missing errors; assumed yearly benefit=time difference × frequency × hourly cost minus costs, labelled scenario.

| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 10 matched tasks completed or failures explicitly included; timing records observable and not fabricated. |
| AC2 | Population and percentage points correctly distinguished; 5 reference values reconciled to publisher; missing cells labelled. |
| AC3 | Median paired time difference and quality for both methods reported; illustrative savings separate from measured data. |
| AC4 | Any recommendation requires no introduced critical factual errors in released outputs and no accuracy deterioration; if not met recommend revise/retain. |


Save clean rerun instructions. If criterion unmet, report gap rather than claim readiness.
