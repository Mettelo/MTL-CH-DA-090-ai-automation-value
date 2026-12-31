# Source register

## Verified bundled snapshot
Two scoped World Development Indicators CSVs, four countries × five years each (40 non-null indicator cells). Population 445 bytes; urban share 707 bytes. Publisher ZIPs and metadata preserved; source data last updated 16 December 2026. Derived CSVs retain original value strings without rounding.

World Bank World Development Indicators, SP.POP.TOTL and SP.URB.TOTL.IN.ZS; credit World Bank and United Nations Population Division, national statistics offices and Eurostat as detailed in the original indicator metadata. World Bank data generally CC BY 4.0 with source-specific terms; retain metadata and check exceptions before public redistribution.

[population.csv](raw/population.csv) and [urban_share.csv](raw/urban_share.csv)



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
