# Source manifest — complete locally before analysis

| Source / fixture | Official URL or local path | Edition / commit | Retrieved UTC | Actual filename | Bytes | SHA-256 | Licence / attribution | Observed rows | Fields and units | Redistribution decision |
|---|---|---|---|---|---:|---|---|---:|---|---|
| | | | | | | | | | | |

- [ ] Every required file opens correctly.
- [ ] At least five source or fixture records inspected.
- [ ] Actual counts, fields, missingness and scope recorded.
- [ ] Rights, attribution, versions and hash recorded.
- [ ] First checkpoint: Open both supplied CSVs (or equivalent official JSON responses); inspect GBR for 2023 in each indicator and verify units. Start T01 only after source manifest is complete.
- [ ] Any unresolved download blocker reported with exact route and error.

## Mettelo verified baseline (31 December 2026)
Two scoped World Development Indicators CSVs, four countries × five years each (40 non-null indicator cells). Population 445 bytes; urban share 707 bytes. Publisher ZIPs and metadata preserved; source data last updated 16 December 2026. Derived CSVs retain original value strings without rounding.

World Bank World Development Indicators, SP.POP.TOTL and SP.URB.TOTL.IN.ZS; credit World Bank and United Nations Population Division, national statistics offices and Eurostat as detailed in the original indicator metadata. World Bank data generally CC BY 4.0 with source-specific terms; retain metadata and check exceptions before public redistribution.

See [readiness report](../READINESS_STATUS.md) for exact SHA-256, byte counts and verification results. Participant should record actual acquisition date and local hash; publisher metadata remains in original archive where supplied.
