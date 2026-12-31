# Data-readiness review — 31 December 2026

**Status: PASS — verified bundled mandatory inputs (4/4).**

Two scoped World Development Indicators CSVs, four countries × five years each (40 non-null indicator cells). Population 445 bytes; urban share 707 bytes. Publisher ZIPs and metadata preserved; source data last updated 16 December 2026. Derived CSVs retain original value strings without rounding.

**Start:** [population.csv](raw/population.csv) and [urban_share.csv](raw/urban_share.csv). Open these files directly or download and extract the repository ZIP, then run `python scripts/check_inputs.py`. No separate publisher download needed. The original publisher-named uploads remain available; use the canonical filenames for project work.

```text
OK data/raw/population.csv records: 20 bytes: 445 sha256: bc8832f772a129a516a3ee84aa81662f4d5807ed5d410302646a5e4513170c63
OK data/raw/urban_share.csv records: 20 bytes: 707 sha256: 0e021d41d18fbc41c2fa9a3cdc63f44694bfd12157226cd251940318a5fd8a8d
OK data/samples/report_tasks.csv records: 10 bytes: 732 sha256: 0884ab53c596cf95188ac8bbaf5ce6128c366f2270ae8240eaf4dbd23c95b7a6
OK data/samples/measurement_log.csv records: 20 bytes: 627 sha256: d1591a9cdc81818ee818111685297b283e10f3ff0bfeb9f51d773b4f46f58fbc
Input checks: 4 of 4 passed; format/fields/count only.
```

Scope and content checks: Two scoped World Development Indicators CSVs, four countries × five years each (40 non-null indicator cells). Population 445 bytes; urban share 707 bytes. Publisher ZIPs and metadata preserved; source data last updated 16 December 2026. Derived CSVs retain original value strings without rounding.

Attribution: World Bank World Development Indicators, SP.POP.TOTL and SP.URB.TOTL.IN.ZS; credit World Bank and United Nations Population Division, national statistics offices and Eurostat as detailed in the original indicator metadata. World Bank data generally CC BY 4.0 with source-specific terms; retain metadata and check exceptions before public redistribution.

Verified against the uploaded snapshots, not a fresh live publisher request. Input validation is not proof of participant deliverables, model performance, software installation or unrestricted public redistribution. See [download guide](DOWNLOAD_GUIDE.md) for official fallback routes.
