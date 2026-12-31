# Requirements

Should a human-reviewed AI-assisted reporting workflow be adopted, revised or retained as manual?

## Functional
- FR1: Open both bundled indicators; extract 4 countries × 5 years × 2 indicators (40 possible cells); check metadata, null counts and units. Freeze sources and prepare verified reference answers for 10 tasks separately.
- FR2: Define manual workflow (spreadsheet/query + writing) and assisted workflow (same source facts + local model + human validation). Set same task constraints, output format and timing rules; include validation/rework time.
- FR3: Run all 10 paired tasks with alternating method order (odd manual first, even assisted first) and reset state. Capture actual minutes and errors; do not invent timings or omit failed attempts.
- FR4: Score both outputs against reference answers: numeric facts, units, missingness, unsupported claims. Compare median paired time change, accuracy and rework. Model hypothetical value using stated hourly cost and usage volume with low/base/high assumptions.
- FR5: Recommend adopt/revise/retain manual based on accuracy and measured time; report single-operator learning effects, model download/setup exclusions and uncertainty.

## Non-functional
- Free/local tooling; versioned source/config and repeatable execution.
- Immutable inputs; source lineage, counts, rights, scope and unknowns recorded.
- Appropriate privacy, security and safety boundary in brief; no secrets or production access.
- Editable implementation and stakeholder-friendly outputs with dates/units; no screenshots-only submission.
- Do not fabricate results, remove failed tests or conflate release targets with actual results.

## Acceptance
| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 10 matched tasks completed or failures explicitly included; timing records observable and not fabricated. |
| AC2 | Population and percentage points correctly distinguished; 5 reference values reconciled to publisher; missing cells labelled. |
| AC3 | Median paired time difference and quality for both methods reported; illustrative savings separate from measured data. |
| AC4 | Any recommendation requires no introduced critical factual errors in released outputs and no accuracy deterioration; if not met recommend revise/retain. |

