# Source register

## World Bank population JSON
- [Direct](https://api.worldbank.org/v2/country/GBR;NGA;KEN;GHA/indicator/SP.POP.TOTL?date=2019:2023&format=json&per_page=100)
- [Publisher](https://data.worldbank.org/indicator/SP.POP.TOTL)
- Rights and attribution: World Bank data licensing defaults CC BY 4.0 with extra terms and indicator-specific exceptions; cite underlying provider, verify metadata before redistribution.

## World Bank urban share JSON
- [Direct](https://api.worldbank.org/v2/country/GBR;NGA;KEN;GHA/indicator/SP.URB.TOTL.IN.ZS?date=2019:2023&format=json&per_page=100)
- [Publisher](https://data.worldbank.org/indicator/SP.URB.TOTL.IN.ZS)
- Rights and attribution: Same World Bank licensing conditions; use local source, no rehosting before verification.


## Local fixture inventory
- [report_tasks.csv](samples/report_tasks.csv)
- [measurement_log.csv](samples/measurement_log.csv)

## Technical references (not data)
- [World Bank API docs](https://datahelpdesk.worldbank.org/knowledgebase/articles/898599-indicator-api-queries)
- [World Bank data licensing](https://datacatalog.worldbank.org/public-licenses)
- [Local model](https://ollama.com/library/qwen2.5:1.5b)

Record actual retrieval date, hash, edition, terms, attribution and redistribution decision in [manifest](metadata/SOURCE_MANIFEST.md). Publisher listings/documented API queries are not proof of actual binary download success. Confirm each file opens; preserve original and keep external data local until rights verified.
