# Getting started

## Setup
Spreadsheet/pandas, basic rates/percentages, process measurement, analytical writing.

**Recommended tools:** Excel/LibreOffice, Python optional, local Ollama/Qwen or another locally available approved model; no paid API required. Actual AI inference required for AI comparison.

Install [Python](https://www.python.org/downloads/) (3.11 recommended). From repository root run `python -m venv .venv`; activate with `.venv\\Scripts\\Activate.ps1` (Windows PowerShell) or `source .venv/bin/activate` (macOS/Linux). Install chosen dependencies in this environment and record actual versions in requirements.txt.
Install [Ollama](https://ollama.com/download). Run `ollama pull qwen2.5:1.5b`, then `ollama run qwen2.5:1.5b "Reply with READY"`. Record `ollama list` and `ollama --version`. CPU is acceptable; allow time and disk storage. 

Create your own delivery repository or local copy. Record master commit, tool versions and scope. Do not commit weights, raw restricted data or secrets.

## First session (60–90 minutes excluding downloads/setup)
1. Read [brief](PROJECT_BRIEF.md) and [deliverables](DELIVERABLES.md).
2. Open the bundled inputs using the [download guide](../data/DOWNLOAD_GUIDE.md). Run `python scripts/check_inputs.py` from the repository root; complete the source manifest.
3. Inspect actual fields: Bundled CSV fields: Country Name, Country Code, Indicator Name, Indicator Code, 2019–2023. Unpivot years to countryiso3code, date, value, indicator.id (or use official JSON fields directly); population persons, urban share percent. Null not zero, urban share difference in percentage points.
4. **Checkpoint:** Open both supplied CSVs (or equivalent official JSON responses); inspect GBR for 2023 in each indicator and verify units. Start T01 only after source manifest is complete.
5. Save a short evidence note with observed source counts and resolved issues; don't start implementation until required files open.

## Recommended sequence
1. Open both bundled indicators; extract 4 countries × 5 years × 2 indicators (40 possible cells); check metadata, null counts and units. Freeze sources and prepare verified reference answers for 10 tasks separately.
2. Define manual workflow (spreadsheet/query + writing) and assisted workflow (same source facts + local model + human validation). Set same task constraints, output format and timing rules; include validation/rework time.
3. Run all 10 paired tasks with alternating method order (odd manual first, even assisted first) and reset state. Capture actual minutes and errors; do not invent timings or omit failed attempts.
4. Score both outputs against reference answers: numeric facts, units, missingness, unsupported claims. Compare median paired time change, accuracy and rework. Model hypothetical value using stated hourly cost and usage volume with low/base/high assumptions.
5. Recommend adopt/revise/retain manual based on accuracy and measured time; report single-operator learning effects, model download/setup exclusions and uncertainty.

Use [practical walkthrough](PRACTICAL_WALKTHROUGH.md) and keep expected case outcomes separate from model input.
