# International Football Match Results & Goalscorers Dataset (1872–Present)

> Over 45,000 international football matches, shootouts, and goalscorers since 1872 — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-98,777-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`98,777` total rows, `0.8 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/international-football-results-1872-present/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `results.parquet` | 50,093 | 0.35 MB | [Download Parquet](https://github.com/open-data-benchmarks/international-football-results- |
| `goalscorers.parquet` | 47,914 | 0.43 MB | [Download Parquet](https://github.com/open-data-benchmarks/international-football-results- |
| `shootouts.parquet` | 734 | 0.01 MB | [Download Parquet](https://github.com/open-data-benchmarks/international-football-results- |
| `former_names.parquet` | 36 | 0.00 MB | [Download Parquet](https://github.com/open-data-benchmarks/international-football-results- |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `results.parquet` | 50,093 | 0.35 MB | date, home_team, away_team, home_score, away_score |
| `goalscorers.parquet` | 47,914 | 0.43 MB | date, home_team, away_team, team, scorer |
| `shootouts.parquet` | 734 | 0.01 MB | date, home_team, away_team, winner, first_shooter |
| `former_names.parquet` | 36 | 0.00 MB | current, former, start_date, end_date |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/international-football-results-1872-present/releases/download/v2026.12/results.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("results.parquet")
```

## Schema Preview (`results.parquet`)

| Column | Parquet Type |
| --- | --- |
| `date` | `VARCHAR` |
| `home_team` | `VARCHAR` |
| `away_team` | `VARCHAR` |
| `home_score` | `VARCHAR` |
| `away_score` | `VARCHAR` |
| `tournament` | `VARCHAR` |
| `city` | `VARCHAR` |
| `country` | `VARCHAR` |
| `neutral` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-soccer-d&utm_source=github&utm_medium=dataset&utm_campaign=international-football-results-1872-present) for structured `news` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset martj42/international-football-results-from-1872-to-2017 and original public platform records) and enriched with reproducible refresh tooling._
