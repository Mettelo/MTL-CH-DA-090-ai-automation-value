# Deliverables specification

Create these in your delivery repository (not the master brief).

| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | data/processed/indicator_table.csv; config/measurement_plan.md | Frozen source cells, 10 reference answers, time and quality rules. |
| D2 | analysis/manual/; analysis/assisted/; config/prompt.txt | 20 actual task outputs with evidence of real model inference for assisted runs. |
| D3 | outputs/paired_measurements.csv; outputs/value_scenarios.csv | 10 matched pairs, time incl review, factual errors, rework, hypothetical cost sensitivity. |
| D4 | reports/business_case.md | Measured vs forecast outcomes, visual comparison, limitations and decision. |


D1: source/fixture version, rights, retrieval date/hash, observed counts, stakeholder decision and assumptions. D2: executable entry point or editable workbook with refresh/run steps and actual software versions. D3: case IDs, actual and expected results, failures, traceable evidence and reconciliations; retain full denominator. D4: 1–2 page stakeholder recommendation for Head of management information, measured results, limitations and next actions, demonstration.

## Submission extras
- Delivery README with setup/run instructions and D1–D4 file mapping.
- reports/final_submission.md using [template](../templates/FINAL_SUBMISSION.md).
- reports/test_report.md using [test template](../templates/TEST_RESULTS.md).
- reports/self_assessment.md with rubric evidence links.

Equivalent editable formats acceptable if mapped explicitly. Do not commit external raw data unless rights permit redistribution and Mettelo approves; use source manifest and retrieval instructions.

**Derived-data handover:** data/processed is ignored by default to avoid accidentally publishing source-derived personal or restricted data. For a small approved non-sensitive derived artefact, explicitly add it with `git add -f data/processed/<filename>` only after rights/checks; otherwise provide the manifest, schema, small permitted example and reproducible processing command instead. Do not force-add an entire raw or processed directory.

## Exact submission evidence

Use the [output contract](../templates/OUTPUT_CONTRACT.md) and blank CSV headers. 20 timed attempts across ten pairs; 5 values independently checked; no fabricated time; no introduced critical errors or deterioration in accuracy for adopt recommendation; costs explicitly hypothetical.
