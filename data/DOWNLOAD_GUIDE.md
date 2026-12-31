# Download and access guide

**Recommended — use the verified snapshot already included.** Open [population.csv](raw/population.csv) and [urban_share.csv](raw/urban_share.csv), then choose **Download raw file**, or use **Code → Download ZIP** on the repository and extract it. No external download is needed for the mandatory data. From the extracted repository root, run `python scripts/check_inputs.py` (Python 3.11+; no additional packages). Two scoped World Development Indicators CSVs, four countries × five years each (40 non-null indicator cells). Population 445 bytes; urban share 707 bytes. Publisher ZIPs and metadata preserved; source data last updated 16 December 2026. Derived CSVs retain original value strings without rounding. The publisher links below remain available as fallback.

## Recommended acquisition and readiness

[Latest data-readiness review](READINESS_STATUS.md) — verified checks, row counts and fingerprints.

**Alternative bulk CSV ZIPs:** [population](https://api.worldbank.org/v2/en/indicator/SP.POP.TOTL?downloadformat=csv) and [urban share](https://api.worldbank.org/v2/en/indicator/SP.URB.TOTL.IN.ZS?downloadformat=csv). Extract main API_*.csv indicator table, not metadata files; save as population.csv and urban_share.csv. Use identical countries/years; readiness check handles both formats.

Use the verified publisher snapshot included in the repository. If missing, use the official fallback in the data guide; no unrelated substitutes. Run `python scripts/check_inputs.py` from repository root. The helper validates the supplied snapshot without overwriting. If a canonical file is missing, use the publisher fallback below; `--download` attempts the listed official API endpoints only. See [participant checklist](../project/PARTICIPANT_CHECKLIST.md). When actual source cannot open, stop and use documented publisher alternatives.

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
1. Download and extract the repository ZIP; the canonical inputs are in `data/raw/`. Open those files first. Only if they are missing, use the official publisher fallback above; never download an entire national dataset unnecessarily.
2. Check content: CSV → spreadsheet or Python csv reader; JSON → JSON parser, JSONL → one JSON object per line; SQLite → DB Browser or Python sqlite3, confirm schema. If file contains HTML or login/error screen, retry the alternative publisher route. For GitHub text files select Download raw file.
3. If the direct URL fails use the indicated publisher route with the same release, date, fields and scope; never silently substitute unrelated or differently dated data. Verify byte size, actual extension and first five records (or fixture entries).
4. Record source URL, acquisition date, exact source edition, filename, bytes, SHA-256, rights, observed counts and baseline anomalies in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
5. **First successful checkpoint:** Open both supplied CSVs (or equivalent official JSON responses); inspect GBR for 2023 in each indicator and verify units. Start T01 only after source manifest is complete.

**Fields to inspect:** Bundled CSV fields: Country Name, Country Code, Indicator Name, Indicator Code, 2019–2023. Unpivot years to countryiso3code, date, value, indicator.id (or use official JSON fields directly); population persons, urban share percent. Null not zero, urban share difference in percentage points.

If all official routes fail, stop and report exact source/filename, URL, error, date and attempts to Mettelo. Do not invent data or claim success. See [troubleshooting](../resources/TROUBLESHOOTING.md).

## Snapshot provenance

Two scoped World Development Indicators CSVs, four countries × five years each (40 non-null indicator cells). Population 445 bytes; urban share 707 bytes. Publisher ZIPs and metadata preserved; source data last updated 16 December 2026. Derived CSVs retain original value strings without rounding.

World Bank World Development Indicators, SP.POP.TOTL and SP.URB.TOTL.IN.ZS; credit World Bank and United Nations Population Division, national statistics offices and Eurostat as detailed in the original indicator metadata. World Bank data generally CC BY 4.0 with source-specific terms; retain metadata and check exceptions before public redistribution.

## Reuse and attribution
- World Bank population JSON: World Bank data licensing defaults CC BY 4.0 with extra terms and indicator-specific exceptions; cite underlying provider, verify metadata before redistribution.
- World Bank urban share JSON: Same World Bank licensing conditions; use local source, no rehosting before verification.
Do not publish full external raw datasets or model weights without verified licence and approval. Keep synthetic data clearly identified. Model/tool licensing is separate from data rights. See [source register](SOURCE_REGISTER.md).
