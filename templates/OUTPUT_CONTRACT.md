# Exact submission output contract

Minimum required output fields and grain. CSV UTF-8 headers, JSONL one JSON object per line; rates 0–1 unless labelled percent; missing values blank/null with reason. These templates are not answers. Populate actual results. Other D1–D4 files in [deliverables](../project/DELIVERABLES.md) remain required.

| Output path | Required keys/columns | Grain |
| --- | --- | --- |
| data/processed/indicator_table.csv | country_code,year,indicator_code,value,unit,source_file | 40 unique cells; preserve nulls |
| outputs/paired_measurements.csv | task_id,manual_minutes,assisted_minutes,paired_minutes_saved,manual_required_facts,manual_correct_facts,assisted_required_facts,assisted_correct_facts,manual_critical_errors,assisted_critical_errors,status | 10 paired results; failures retained |
| outputs/value_scenarios.csv | scenario,minutes_saved,annual_task_count,hourly_cost,currency,annual_operating_cost,annual_hypothetical_net_value,assumption | low/base/high; divide minutes by 60 for hourly cost |


## Review
20 timed attempts across ten pairs; 5 values independently checked; no fabricated time; no introduced critical errors or deterioration in accuracy for adopt recommendation; costs explicitly hypothetical.

Report scope, data and licence, methodology, measured results, failed checks, limitations and evidence-backed recommendation. Record actual tool version and rerun command. For source-restricted derived files provide reproducible build plus small approved evidence rather than republishing.
