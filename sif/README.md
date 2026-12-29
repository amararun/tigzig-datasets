# SIF (Specialized Investment Funds)

Indian Specialized Investment Funds from AMFI: daily NAV for every SIF scheme since the category began in October 2025, the scheme master, quarterly average AUM, scheme details and a list of open data issues.

Source: AMFI (Association of Mutual Funds in India).

Browse on tigzig.com: https://www.tigzig.com/downloads#app-sif · JSON for this group: https://api.tigzig.com/downloads/sif

Documentation:

- For people: https://www.tigzig.com/apis/sif
- For AI agents: https://api.tigzig.com/mf/v1/openapi.json

| Dataset | What it holds | Updated | Files |
|---|---|---|---|
| **SIF average AUM by quarter**<br>[Docs](https://sif.tigzig.com/README.txt) | One row per SIF scheme per quarter: AMFI's quarterly average AUM, in Rs lakhs as filed and in Rs crore. | weekly | [csv](https://api.tigzig.com/downloads/sif_aaum.csv) · [parquet](https://api.tigzig.com/downloads/sif_aaum.parquet) |
| **SIF NAV history, every scheme, every day**<br>[Docs](https://sif.tigzig.com/README.txt) | One row per SIF scheme per date, every NAV AMFI has published since the category began in October 2025. | twice daily | [csv](https://api.tigzig.com/downloads/sif_nav.csv) · [parquet](https://api.tigzig.com/downloads/sif_nav.parquet) |
| **SIF scheme details: open data issues**<br>[Docs](https://sif.tigzig.com/README.txt) | The open issues behind blanks or as-filed values in the SIF scheme details file: funds with no scheme document at AMFI, TER filings that stopped, manager entries not split. A row disappears once the issue clears. | 3x daily | [csv](https://api.tigzig.com/downloads/sif_data_quality.csv) · [parquet](https://api.tigzig.com/downloads/sif_data_quality.parquet) |
| **SIF scheme details: scheme document, expense ratio, fund size**<br>[Docs](https://sif.tigzig.com/README.txt) | One row per SIF scheme, latest values only: what the fund's scheme summary document at AMFI says (managers, launch date, benchmark, risk band, exit load, terms), the latest TER and base expense ratio, and the latest quarterly average AUM with its quarter. Same first 62 columns as the MF scheme details file. COLUMN ORDER CHANGED on 28 December 2026 in the scheme master and the scheme details file. Two columns are new, tigzig_fund_code and sebi_fund_code, and the id columns now stand first. The scheme master also has five columns that are always blank for SIF, to match the mutual fund list. Code that reads columns by name is not affected. Code that reads them by position must be updated. If you join the two files, take the columns they share from one file only. | 3x daily | [csv](https://api.tigzig.com/downloads/sif_scheme_details_latest.csv) · [parquet](https://api.tigzig.com/downloads/sif_scheme_details_latest.parquet) |
| **SIF scheme master**<br>[Docs](https://sif.tigzig.com/README.txt) | One row per SIF scheme: codes, ISINs, fund house, SEBI strategy, plan and option, first and latest NAV, and the latest quarterly average AUM. COLUMN ORDER CHANGED on 28 December 2026 in the scheme master and the scheme details file. Two columns are new, tigzig_fund_code and sebi_fund_code, and the id columns now stand first. The scheme master also has five columns that are always blank for SIF, to match the mutual fund list. Code that reads columns by name is not affected. Code that reads them by position must be updated. If you join the two files, take the columns they share from one file only. | twice daily | [csv](https://api.tigzig.com/downloads/sif_meta.csv) · [parquet](https://api.tigzig.com/downloads/sif_meta.parquet) |

Terms: https://api.tigzig.com/mf/v1/terms
Provided as is, with no guarantee of accuracy, completeness or availability.

[All groups](../README.md)
