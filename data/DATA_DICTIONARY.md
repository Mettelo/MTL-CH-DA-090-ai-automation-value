# Data dictionary — initial contract

**Grain and source:** World Bank WDI population (SP.POP.TOTL) and urban population share (SP.URB.TOTL.IN.ZS), 2019–2023; provided ten-task benchmark and blank measurement log.

**Expected fields:** Bundled CSV fields: Country Name, Country Code, Indicator Name, Indicator Code, 2019–2023. Unpivot years to countryiso3code, date, value, indicator.id (or use official JSON fields directly); population persons, urban share percent. Null not zero, urban share difference in percentage points.

## Field-level reference

countryiso3code/date/indicator.id/value: key and null-safe fact; SP.POP.TOTL: persons; SP.URB.TOTL.IN.ZS: percent; differences in percentage points, not percent growth. task_id: T01–T10; ALL: four countries; method/order: manual/assisted alternating.

Confirm the actual source columns and types. Complete this table for every required and derived field before implementation.

| Observed field | Meaning / unit | Source type | Working type | Null / unknown rule | Key / join role | Non-sensitive example |
|---|---|---|---|---|---|---|
| | | | | | | |

Profile counts, unique keys, missingness, unexpected types and exclusions. Distinguish source baseline exceptions from injected defects. Test oracle fields are never model inputs. See [metric definitions](../project/ACCEPTANCE_CRITERIA.md).
