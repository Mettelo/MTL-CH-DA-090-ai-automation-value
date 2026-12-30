# Data acquisition

**Start with [Download and access guide](DOWNLOAD_GUIDE.md)** for file-specific steps, alternative routes and checks.

World Bank WDI population (SP.POP.TOTL) and urban population share (SP.URB.TOTL.IN.ZS), 2019–2023; provided ten-task benchmark and blank measurement log.

- [World Bank population JSON](https://api.worldbank.org/v2/country/GBR;NGA;KEN;GHA/indicator/SP.POP.TOTL?date=2019:2023&format=json&per_page=100) — [alternative](https://data.worldbank.org/indicator/SP.POP.TOTL); filename data/raw/population.json.
- [World Bank urban share JSON](https://api.worldbank.org/v2/country/GBR;NGA;KEN;GHA/indicator/SP.URB.TOTL.IN.ZS?date=2019:2023&format=json&per_page=100) — [alternative](https://data.worldbank.org/indicator/SP.URB.TOTL.IN.ZS); filename data/raw/urban_share.json.

- [report_tasks.csv](samples/report_tasks.csv)
- [measurement_log.csv](samples/measurement_log.csv)

**Required fields:** API response [metadata, rows], rows.countryiso3code, date, value, indicator.id; population persons, urban share percent. Null not zero, urban share difference in percentage points.

Keep originals under raw/ and working results under processed/. See [dictionary](DATA_DICTIONARY.md), [source register](SOURCE_REGISTER.md) and [manifest](metadata/SOURCE_MANIFEST.md). Use supplied fixture labels only for evaluation. No real client information. External files not bundled unless listed.
