# Download and access guide

Start here before implementation. Source links are publisher-listed or constructed from official documented API queries. Not every binary/API endpoint has been end-to-end downloaded by Mettelo; open and check actual inputs before commencing.

## Recommended acquisition and readiness

[Latest data-readiness review](READINESS_STATUS.md) — verified checks and outstanding external transfer status.

**Alternative bulk CSV ZIPs:** [population](https://api.worldbank.org/v2/en/indicator/SP.POP.TOTL?downloadformat=csv) and [urban share](https://api.worldbank.org/v2/en/indicator/SP.URB.TOTL.IN.ZS?downloadformat=csv). Extract main API_*.csv indicator table, not metadata files; save as population.csv and urban_share.csv. Use identical countries/years; readiness check handles both formats.

Live publisher dataset is required; if request fails use alternative in data guide. No unrelated substitutes. Run `python scripts/check_inputs.py --download` from repository root. The optional helper checks format, field names, minimum record counts and hashes without overwriting. --download attempts only the listed official endpoints and does not certify availability. --prepare copies/builds local publisher inputs. See [participant checklist](../project/PARTICIPANT_CHECKLIST.md). When actual source cannot open, stop and use documented publisher alternatives.

## Required inputs
World Bank WDI population (SP.POP.TOTL) and urban population share (SP.URB.TOTL.IN.ZS), 2019–2023; provided ten-task benchmark and blank measurement log.

### Included starter files (no third-party data download needed for these)
- [report_tasks.csv](samples/report_tasks.csv)
- [measurement_log.csv](samples/measurement_log.csv)

Click a file → Download raw file or clone/download ZIP of repository. Keep originals read-only; expected results are evaluation oracles, never model inputs. The fictional fixtures are not actual company data.

### World Bank population JSON

[Direct download or API](https://api.worldbank.org/v2/country/GBR;NGA;KEN;GHA/indicator/SP.POP.TOTL?date=2019:2023&format=json&per_page=100) · [Alternative official route](https://data.worldbank.org/indicator/SP.POP.TOTL)

Indicator page → Download CSV, extract ZIP, select same four ISO3 countries and 2019–2023. Preserve nulls. If using CSV alternative, use population.csv rather than JSON.

For direct JSON route save to `data/raw/population.json`; for CSV alternative save to `data/raw/population.csv`. Browser text response: save actual file, not a web page. In repository root run:

```sh
curl -L --fail --retry 3 "https://api.worldbank.org/v2/country/GBR;NGA;KEN;GHA/indicator/SP.POP.TOTL?date=2019:2023&format=json&per_page=100" -o "data/raw/population.json"
```

On Windows use `curl.exe`. Rights: World Bank data licensing defaults CC BY 4.0 with extra terms and indicator-specific exceptions; cite underlying provider, verify metadata before redistribution.

### World Bank urban share JSON

[Direct download or API](https://api.worldbank.org/v2/country/GBR;NGA;KEN;GHA/indicator/SP.URB.TOTL.IN.ZS?date=2019:2023&format=json&per_page=100) · [Alternative official route](https://data.worldbank.org/indicator/SP.URB.TOTL.IN.ZS)

Same CSV download route and time/country filtering; check percentage units and per-indicator metadata. If using CSV alternative, use urban_share.csv rather than JSON.

For direct JSON route save to `data/raw/urban_share.json`; for CSV alternative save to `data/raw/urban_share.csv`. Browser text response: save actual file, not a web page. In repository root run:

```sh
curl -L --fail --retry 3 "https://api.worldbank.org/v2/country/GBR;NGA;KEN;GHA/indicator/SP.URB.TOTL.IN.ZS?date=2019:2023&format=json&per_page=100" -o "data/raw/urban_share.json"
```

On Windows use `curl.exe`. Rights: Same World Bank licensing conditions; use local source, no rehosting before verification.


## Where to go and what to do
1. Create `data/raw/` and `data/processed/` locally if missing. Download each required file using the exact route above; do not download an entire national dataset or repository unnecessarily. If an official ZIP is offered, extract it locally before opening files.
2. Check content: CSV → spreadsheet or Python csv reader; JSON → JSON parser, JSONL → one JSON object per line; SQLite → DB Browser or Python sqlite3, confirm schema. If file contains HTML or login/error screen, retry the alternative publisher route. For GitHub text files select Download raw file.
3. If the direct URL fails use the indicated publisher route with the same release, date, fields and scope; never silently substitute unrelated or differently dated data. Verify byte size, actual extension and first five records (or fixture entries).
4. Record source URL, acquisition date, exact source edition, filename, bytes, SHA-256, rights, observed counts and baseline anomalies in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
5. **First successful checkpoint:** Load both JSON files; inspect one GBR 2023 record for each indicator and verify units. Start T01 only after source manifest is complete.

**Fields to inspect:** API response [metadata, rows], rows.countryiso3code, date, value, indicator.id; population persons, urban share percent. Null not zero, urban share difference in percentage points.

If all official routes fail, stop and report exact source/filename, URL, error, date and attempts to Mettelo. Do not invent data or claim success. See [troubleshooting](../resources/TROUBLESHOOTING.md).

## Reuse and attribution
- World Bank population JSON: World Bank data licensing defaults CC BY 4.0 with extra terms and indicator-specific exceptions; cite underlying provider, verify metadata before redistribution.
- World Bank urban share JSON: Same World Bank licensing conditions; use local source, no rehosting before verification.
Do not publish full external raw datasets or model weights without verified licence and approval. Keep synthetic data clearly identified. Model/tool licensing is separate from data rights. See [source register](SOURCE_REGISTER.md).
