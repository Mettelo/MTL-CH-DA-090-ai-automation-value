# Data acquisition

**Recommended — use the verified snapshot already included.** Open [population.csv](raw/population.csv) and [urban_share.csv](raw/urban_share.csv), then choose **Download raw file**, or use **Code → Download ZIP** on the repository and extract it. No external download is needed for the mandatory data. From the extracted repository root, run `python scripts/check_inputs.py` (Python 3.11+; no additional packages). Two scoped World Development Indicators CSVs, four countries × five years each (40 non-null indicator cells). Population 445 bytes; urban share 707 bytes. Publisher ZIPs and metadata preserved; source data last updated 16 December 2026. Derived CSVs retain original value strings without rounding. The publisher links below remain available as fallback.


**Start with [Download and access guide](DOWNLOAD_GUIDE.md)** for file-specific steps, alternative routes and checks.

World Bank WDI population (SP.POP.TOTL) and urban population share (SP.URB.TOTL.IN.ZS), 2019–2023; provided ten-task benchmark and blank measurement log.

- Publisher fallback: [World Bank population JSON](https://api.worldbank.org/v2/country/GBR;NGA;KEN;GHA/indicator/SP.POP.TOTL?date=2019:2023&format=json&per_page=100) — [alternative](https://data.worldbank.org/indicator/SP.POP.TOTL); filename data/raw/population.json.
- Publisher fallback: [World Bank urban share JSON](https://api.worldbank.org/v2/country/GBR;NGA;KEN;GHA/indicator/SP.URB.TOTL.IN.ZS?date=2019:2023&format=json&per_page=100) — [alternative](https://data.worldbank.org/indicator/SP.URB.TOTL.IN.ZS); filename data/raw/urban_share.json.

- [report_tasks.csv](samples/report_tasks.csv)
- [measurement_log.csv](samples/measurement_log.csv)

**Required fields:** Bundled CSV fields: Country Name, Country Code, Indicator Name, Indicator Code, 2019–2023. Unpivot years to countryiso3code, date, value, indicator.id (or use official JSON fields directly); population persons, urban share percent. Null not zero, urban share difference in percentage points.

Keep originals under raw/ and working results under processed/. See [dictionary](DATA_DICTIONARY.md), [source register](SOURCE_REGISTER.md) and [manifest](metadata/SOURCE_MANIFEST.md). Use supplied fixture labels only for evaluation. No real client information. The verified snapshot above is bundled; external links are fallback only.
