# Acceptance criteria

| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 10 matched tasks completed or failures explicitly included; timing records observable and not fabricated. |
| AC2 | Population and percentage points correctly distinguished; 5 reference values reconciled to publisher; missing cells labelled. |
| AC3 | Median paired time difference and quality for both methods reported; illustrative savings separate from measured data. |
| AC4 | Any recommendation requires no introduced critical factual errors in released outputs and no accuracy deterioration; if not met recommend revise/retain. |


## Metric contract
paired time change=manual minutes−assisted minutes incl validation; median paired difference; accuracy=correct facts / required facts incl missing errors; assumed yearly benefit=time difference × frequency × hourly cost minus costs, labelled scenario.

## Procedure
1. Freeze scope and expected results before scoring. Do not feed reference answers to model/validator.
2. Execute every required case, record failure/time-out and keep full denominator.
3. Independently inspect at least five applicable source/fixture checks. For a workbook trace evidence to original input.
4. Save actual vs expected, pass/fail, evidence path and reason using [test template](../templates/TEST_RESULTS.md).
5. Clean rerun representative cases; report actual command, date and outcome. No fabricated pass.

A below-threshold model can be an honest completed evaluation; do not recommend release if target fails. Mandatory safety/source/reproducibility failures are incomplete until resolved.

## Participant completion gate

20 timed attempts across ten pairs; 5 values independently checked; no fabricated time; no introduced critical errors or deterioration in accuracy for adopt recommendation; costs explicitly hypothetical.

Validate the [output contract](../templates/OUTPUT_CONTRACT.md). Pilot targets are decision rules, not achieved results. Retain full failure denominators.
