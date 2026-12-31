# Start here — participant checklist

## 1. Input setup
The mandatory data is already included. Open the repository ZIP or the individual files linked in the [download guide](../data/DOWNLOAD_GUIDE.md). External sources are fallback only.
Clone the repository or use Code → Download ZIP and extract. Open terminal in folder containing README.md. Use the verified publisher snapshot included in the repository. If missing, use the official fallback in the data guide; no unrelated substitutes.

| Required file | Format | Minimum input count/check |
| --- | --- | --- |
| data/raw/population.csv (or population.json) | CSV / JSON | 20 country-year values |
| data/raw/urban_share.csv (or urban_share.json) | CSV / JSON | 20 country-year values |
| data/samples/report_tasks.csv | csv | 10 |
| data/samples/measurement_log.csv | csv | 20 |


Optional Python 3.11+ standard-library helper: `python scripts/check_inputs.py`. No packages required for this input check. It opens inputs, checks required fields/counts and prints SHA-256; never overwrites. Non-coding participants can inspect files manually. A failed input check is a blocker; follow [download guide](../data/DOWNLOAD_GUIDE.md). Complete source manifest, including licence and actual counts. **Alternative bulk CSV ZIPs:** [population](https://api.worldbank.org/v2/en/indicator/SP.POP.TOTL?downloadformat=csv) and [urban share](https://api.worldbank.org/v2/en/indicator/SP.URB.TOTL.IN.ZS?downloadformat=csv). Extract main API_*.csv indicator table, not metadata files; save as population.csv and urban_share.csv. Use identical countries/years; readiness check handles both formats.


## 2. Work sequence
Obtain 2 World Bank indicators in JSON or CSV, four ISO3 countries × five years × two indicators. Freeze 40 cells including nulls; prepare independent references for T01–T10. Alternate execution order, time manual and genuine assisted workflow including verification/rework. Score outputs using common facts and units; compare paired medians and low/base/high hypothetical annual net value.

## 3. Deliver evidence
[Detailed deliverables](DELIVERABLES.md), [exact output contract](../templates/OUTPUT_CONTRACT.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md). Submit editable work and actual test results, not just screenshots or empty templates. Record errors, never invent results.

## 4. Completion gate
20 timed attempts across ten pairs; 5 values independently checked; no fabricated time; no introduced critical errors or deterioration in accuracy for adopt recommendation; costs explicitly hypothetical.

[Assessment rubric](ASSESSMENT_RUBRIC.md). Honest below-pilot outcomes may complete the evaluation; unresolved input, mandatory safety and reproducibility failures cannot count as passes.
