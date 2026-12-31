# Measuring the Business Value of AI Automation

**MTL-CH-DA-090 · Mettelo Industry Challenge · Data analytics / business process improvement · Beginner–Intermediate · 5–7 days (10–16 hours) · Independent or optional peer review**

## Business problem
Managers want to automate routine analytical briefings but lack credible evidence of time savings, accuracy, rework and operating cost.

**Scenario:** A simulated economic reporting unit. **Decision owner:** Head of management information. Fictional professional assignment, not a live commission.

## Decision
Should a human-reviewed AI-assisted reporting workflow be adopted, revised or retained as manual?

## Scope
Ten paired reporting tasks over fixed 2019–2023 World Bank indicators and four countries (GBR, NGA, KEN, GHA). One participant compares manual and assisted workflows on identical frozen inputs; no causal claim or unobserved realised savings.

## Start here
- **[Participant checklist — follow in order](project/PARTICIPANT_CHECKLIST.md)**: input validation, work sequence, evidence contract and success gate. 
- [Data download and access guide](data/DOWNLOAD_GUIDE.md) — exact files, direct and alternative routes, local paths, rights and data readiness checks.
- [Getting started](project/GETTING_STARTED.md) — prerequisites, setup and first checkpoint.

**Data ready to use:** [population.csv](data/raw/population.csv) and [urban_share.csv](data/raw/urban_share.csv). Download the whole repository via **Code → Download ZIP**, extract it, and run `python scripts/check_inputs.py` from the extracted folder. Two scoped World Development Indicators CSVs, four countries × five years each (40 non-null indicator cells). Population 445 bytes; urban share 707 bytes. Publisher ZIPs and metadata preserved; source data last updated 16 December 2026. Derived CSVs retain original value strings without rounding. See [data readiness](data/READINESS_STATUS.md) and [download guide](data/DOWNLOAD_GUIDE.md).

**Data:** World Bank WDI population (SP.POP.TOTL) and urban population share (SP.URB.TOTL.IN.ZS), 2019–2023; provided ten-task benchmark and blank measurement log.

- Publisher fallback: [World Bank population JSON](https://api.worldbank.org/v2/country/GBR;NGA;KEN;GHA/indicator/SP.POP.TOTL?date=2019:2023&format=json&per_page=100) — [alternative](https://data.worldbank.org/indicator/SP.POP.TOTL); save as `data/raw/population.json`.
- Publisher fallback: [World Bank urban share JSON](https://api.worldbank.org/v2/country/GBR;NGA;KEN;GHA/indicator/SP.URB.TOTL.IN.ZS?date=2019:2023&format=json&per_page=100) — [alternative](https://data.worldbank.org/indicator/SP.URB.TOTL.IN.ZS); save as `data/raw/urban_share.json`.
- [report_tasks.csv](data/samples/report_tasks.csv)
- [measurement_log.csv](data/samples/measurement_log.csv)

**Prerequisites:** Spreadsheet/pandas, basic rates/percentages, process measurement, analytical writing.

**Tools:** Excel/LibreOffice, Python optional, local Ollama/Qwen or another locally available approved model; no paid API required. Actual AI inference required for AI comparison.

**First checkpoint:** Open both supplied CSVs (or equivalent official JSON responses); inspect GBR for 2023 in each indicator and verify units. Start T01 only after source manifest is complete.

## What to do
1. Open both bundled indicators; extract 4 countries × 5 years × 2 indicators (40 possible cells); check metadata, null counts and units. Freeze sources and prepare verified reference answers for 10 tasks separately.
2. Define manual workflow (spreadsheet/query + writing) and assisted workflow (same source facts + local model + human validation). Set same task constraints, output format and timing rules; include validation/rework time.
3. Run all 10 paired tasks with alternating method order (odd manual first, even assisted first) and reset state. Capture actual minutes and errors; do not invent timings or omit failed attempts.
4. Score both outputs against reference answers: numeric facts, units, missingness, unsupported claims. Compare median paired time change, accuracy and rework. Model hypothetical value using stated hourly cost and usage volume with low/base/high assumptions.
5. Recommend adopt/revise/retain manual based on accuracy and measured time; report single-operator learning effects, model download/setup exclusions and uncertainty.

Follow [practical walkthrough](project/PRACTICAL_WALKTHROUGH.md) and [requirements](project/REQUIREMENTS.md).

## Deliverables
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | data/processed/indicator_table.csv; config/measurement_plan.md | Frozen source cells, 10 reference answers, time and quality rules. |
| D2 | analysis/manual/; analysis/assisted/; config/prompt.txt | 20 actual task outputs with evidence of real model inference for assisted runs. |
| D3 | outputs/paired_measurements.csv; outputs/value_scenarios.csv | 10 matched pairs, time incl review, factual errors, rework, hypothetical cost sensitivity. |
| D4 | reports/business_case.md | Measured vs forecast outcomes, visual comparison, limitations and decision. |

See [detailed handover requirements](project/DELIVERABLES.md) and [exact output fields and blank schemas](templates/OUTPUT_CONTRACT.md). An editable application, code or workbook and actual test evidence are required; screenshots alone do not qualify.

## Success criteria
| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 10 matched tasks completed or failures explicitly included; timing records observable and not fabricated. |
| AC2 | Population and percentage points correctly distinguished; 5 reference values reconciled to publisher; missing cells labelled. |
| AC3 | Median paired time difference and quality for both methods reported; illustrative savings separate from measured data. |
| AC4 | Any recommendation requires no introduced critical factual errors in released outputs and no accuracy deterioration; if not met recommend revise/retain. |


**Metrics:** paired time change=manual minutes−assisted minutes incl validation; median paired difference; accuracy=correct facts / required facts incl missing errors; assumed yearly benefit=time difference × frequency × hourly cost minus costs, labelled scenario.

Targets are assessment/pilot criteria, not achieved outcomes. A transparent below-target evaluation can satisfy the challenge if evidence is complete and release is not recommended. See [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [rubric](project/ASSESSMENT_RUBRIC.md).

## Suggested schedule
Session 1: open and inspect bundled data; sessions 2–3: implement minimum workflow; sessions 4–5: test/reconcile; final session: recommendation, demo and self-assessment.

## Resources
- [World Bank API docs](https://datahelpdesk.worldbank.org/knowledgebase/articles/898599-indicator-api-queries)
- [World Bank data licensing](https://datacatalog.worldbank.org/public-licenses)
- [Local model](https://ollama.com/library/qwen2.5:1.5b)

## Submission
Use your own delivery repository; preserve this master. Follow [submission template](templates/FINAL_SUBMISSION.md) and [troubleshooting](resources/TROUBLESHOOTING.md). No paid service is required. This is a brief and starter pack, not a completed solution.
