# Project brief

## Business problem
Managers want to automate routine analytical briefings but lack credible evidence of time savings, accuracy, rework and operating cost.

**Scenario:** A simulated economic reporting unit. **Decision owner:** Head of management information. Fictional professional assignment, not a live commission.

## Decision
Should a human-reviewed AI-assisted reporting workflow be adopted, revised or retained as manual?

## Scope
Ten paired reporting tasks over fixed 2019–2023 World Bank indicators and four countries (GBR, NGA, KEN, GHA). One participant compares manual and assisted workflows on identical frozen inputs; no causal claim or unobserved realised savings.

**Delivery window:** 5–7 days (10–16 hours)

## Work packages
1. Open both bundled indicators; extract 4 countries × 5 years × 2 indicators (40 possible cells); check metadata, null counts and units. Freeze sources and prepare verified reference answers for 10 tasks separately.
2. Define manual workflow (spreadsheet/query + writing) and assisted workflow (same source facts + local model + human validation). Set same task constraints, output format and timing rules; include validation/rework time.
3. Run all 10 paired tasks with alternating method order (odd manual first, even assisted first) and reset state. Capture actual minutes and errors; do not invent timings or omit failed attempts.
4. Score both outputs against reference answers: numeric facts, units, missingness, unsupported claims. Compare median paired time change, accuracy and rework. Model hypothetical value using stated hourly cost and usage volume with low/base/high assumptions.
5. Recommend adopt/revise/retain manual based on accuracy and measured time; report single-operator learning effects, model download/setup exclusions and uncertainty.

## Outputs
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | data/processed/indicator_table.csv; config/measurement_plan.md | Frozen source cells, 10 reference answers, time and quality rules. |
| D2 | analysis/manual/; analysis/assisted/; config/prompt.txt | 20 actual task outputs with evidence of real model inference for assisted runs. |
| D3 | outputs/paired_measurements.csv; outputs/value_scenarios.csv | 10 matched pairs, time incl review, factual errors, rework, hypothetical cost sensitivity. |
| D4 | reports/business_case.md | Measured vs forecast outcomes, visual comparison, limitations and decision. |


Out of scope: production deployment, unrelated analysis, paid services, real confidential or personal data, unsupported claims. See [acceptance](ACCEPTANCE_CRITERIA.md). A negative result is valid if honestly evidenced and release is deferred where required.
