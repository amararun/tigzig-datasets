# TigZig datasets

**Most datasets refresh daily or several times a day.** Each group page shows every dataset's schedule. Last checked 23 Dec 2026.

Free data downloads from TigZig: Indian mutual funds and SIF, global macro and markets, Indian listed-company signals, and ball-by-ball cricket. No sign-up is needed. The files are hosted on tigzig.com and this repository is the index.

| Group | What it holds | Datasets |
|---|---|---|
| [MFPRO](mf/) | Indian mutual funds from AMFI: daily NAV for every scheme since 2006, scheme details and data-quality notes. | 10 |
| [SIF (Specialized Investment Funds)](sif/) | Indian Specialized Investment Funds from AMFI: daily NAV for every SIF scheme since the category began in October 2025, the scheme master, quarterly average AUM, scheme details and a list of open data issues. | 5 |
| [TREMOR](tremor/) | Global macro, credit, valuation and market series (FDIC, NCUA, FRED, NY Fed, MoSPI, RBI, OECD, ECB and others), plus data behind the TREMOR tools. | 28 |
| [VIGIL](vigil/) | Indian listed-company signals from NSE filings: credit ratings, insider trades, pledges, takeovers, encumbrance, surveillance flags and related party transactions. | 12 |
| [CRICKET](cricket/) | Ball-by-ball cricket from Cricsheet: Tests, ODIs, T20s and the IPL, men's and women's, with match info and a player registry. | 12 |
| [NEWS](news/) | Headlines and short summary lines from 70+ public RSS feeds of news publishers, central banks and agencies, each scored for relevance to a macro and credit analyst. | 1 |

## How to get the files

Every dataset page links straight to its files: CSV, Parquet and single-file SQLite or DuckDB databases. Each link is a plain download, so a browser, curl, wget or a Python script can fetch it. Parquet files also support HTTP range reads, so engines such as DuckDB or polars can query them in place without downloading the whole file.

- Browse every dataset: https://www.tigzig.com/downloads
- The same catalog as JSON, for scripts and AI agents: https://api.tigzig.com/downloads

## Also on Kaggle and Hugging Face

- [IPL & International Cricket Dataset, Daily (Kaggle)](https://www.kaggle.com/datasets/amarharolikar/ipl-international-cricket-ball-by-ball)
- [IPL and International Cricket Ball-by-Ball Dataset, Updated Daily (Hugging Face)](https://huggingface.co/datasets/amarharolikar/ipl-international-cricket-ball-by-ball)
- [India Mutual Fund NAV History (AMFI), Daily (Kaggle)](https://www.kaggle.com/datasets/amarharolikar/india-mutual-fund-nav-history)
- [India Mutual Fund NAV History (AMFI), Updated Daily (Hugging Face)](https://huggingface.co/datasets/amarharolikar/india-mutual-fund-nav-history)
- [Trump Stock Trades and Financial Disclosures (Kaggle)](https://www.kaggle.com/datasets/amarharolikar/trump-stock-trades-financial-disclosures)
- [Trump Stock Trades and Financial Disclosures (Hugging Face)](https://huggingface.co/datasets/amarharolikar/trump-stock-trades-financial-disclosures)
- [India BRSR Workforce, Pay and Complaints Data (Kaggle)](https://www.kaggle.com/datasets/amarharolikar/india-brsr-esg-data)
- [India BRSR Workforce, Pay and Complaints Data (Hugging Face)](https://huggingface.co/datasets/amarharolikar/india-brsr-esg-data)
- [India Corporate Filings and Red Flags, Daily (Kaggle)](https://www.kaggle.com/datasets/amarharolikar/india-corporate-filings-red-flags)
- [India Corporate Filings and Red Flags (NSE), Updated Daily (Hugging Face)](https://huggingface.co/datasets/amarharolikar/india-corporate-filings-red-flags)
- [India FPI, FII, DII and Mutual Fund Flows (Kaggle)](https://www.kaggle.com/datasets/amarharolikar/india-fpi-fii-dii-mutual-fund-flows)
- [India FPI, FII, DII and Mutual Fund Flows (Hugging Face)](https://huggingface.co/datasets/amarharolikar/india-fpi-fii-dii-mutual-fund-flows)
- [India Bank Credit by Sector (RBI), Monthly (Kaggle)](https://www.kaggle.com/datasets/amarharolikar/india-bank-credit-by-sector-rbi)
- [India Bank Credit by Sector (RBI), Monthly (Hugging Face)](https://huggingface.co/datasets/amarharolikar/india-bank-credit-by-sector-rbi)
- [US Bank and Household Debt Data (Kaggle)](https://www.kaggle.com/datasets/amarharolikar/us-bank-credit-union-household-debt)
- [US Bank and Household Debt Data (FDIC, New York Fed) (Hugging Face)](https://huggingface.co/datasets/amarharolikar/us-bank-credit-union-household-debt)
- [Business and Financial News Headlines, Daily (Kaggle)](https://www.kaggle.com/datasets/amarharolikar/financial-news-headlines-daily)
- [Business and Financial News Headlines, Updated Daily (Hugging Face)](https://huggingface.co/datasets/amarharolikar/financial-news-headlines-daily)
- [US Futures Positions by Trader Group, CFTC (Kaggle)](https://www.kaggle.com/datasets/amarharolikar/us-futures-positions-cftc)
- [US Futures Positions by Trader Group, CFTC (Hugging Face)](https://huggingface.co/datasets/amarharolikar/us-futures-positions-cftc)

## Terms

Each group page names its source and links to its terms. Every dataset is provided as is, with no guarantee of accuracy, completeness or availability.

## About

Published by Amar Harolikar at TigZig, a toolkit built by an analyst, for analysts: free data tools, APIs and datasets. More at [tigzig.com](https://www.tigzig.com). [LinkedIn](https://www.linkedin.com/in/amarharolikar)
