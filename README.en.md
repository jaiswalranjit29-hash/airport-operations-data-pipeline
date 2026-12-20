# Airport Operations Data Pipeline

[![Python CI](https://github.com/jaiswalranjit29-hash/airport-operations-data-pipeline/actions/workflows/python-tests.yml/badge.svg)](https://github.com/jaiswalranjit29-hash/airport-operations-data-pipeline/actions/workflows/python-tests.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[Deutsche Version](README.md)

> A compact end-to-end data-engineering pipeline that validates, cleans,
> models, and analyses synthetic airport operations data.

The pipeline uses **Python** and **pandas** for ETL, documents data-quality
problems traceably, produces KPI reports, prepares a star schema for
**Power BI**, and can optionally load validated data into **PostgreSQL**.

📌 **Note:** This repository is a reproducible **portfolio project**, not a
production aviation system. All flight data included is synthetic.

## Demo results

The bundled demo dataset is generated deterministically and contains
**800 synthetic flight records over six months**.

| Metric | Result |
|---|---:|
| Records read | 800 |
| Accepted records | 728 |
| Rejected records | 72 |
| Data-quality issues found | 72 |
| Acceptance rate | 91.00 % |
| Passengers on valid flights | 136,120 |
| Airlines | 8 |
| Routes | 12 |

A typical pipeline run ends with:

```text
Pipeline completed | extracted=800 | valid=728 | rejected=72 | issues=72
```

## Pipeline architecture

```text
Synthetic / your own CSV input
               |
               v
        Extract (pandas)
               |
               v
   Normalise + validate + enrich
               |
        +------+-------------------+
        |                          |
        v                          v
  Valid flight data         Rejected records
        |                          |
        |                          v
        |                  Data-quality log
        |
        +-----------+--------------+
                    |
          +---------+----------+----------------+
          |                    |                |
          v                    v                v
    KPI / CSV reports    Power BI tables    PostgreSQL
                                           (optional)
```

1. **Extract** – `src/extract.py` reads a non-empty CSV into a pandas DataFrame.
2. **Transform** – `src/transform.py` normalises text values, validates
   required fields, rejects invalid rows, computes delays, assigns delay
   categories, and adds reporting fields.
3. **Quality tracking** – rejected records become traceable quality-issue
   entries with a rule code, quality dimension, severity, workflow status,
   and a reference to the source row.
4. **Load** – cleaned data, rejected records, quality issues, KPI reports,
   and Power BI tables are written as CSV files.
5. **Database load (optional)** – with `--with-db`, the PostgreSQL schema is
   created and dimensions and flight facts are upserted via `psycopg`.
6. **Reporting** – KPI views by airline, route, day, and month, plus
   executive, quality, and delay reports including a Markdown management
   summary.

## Data-quality rules

| Rule | Dimension | Check | Severity |
|---|---|---|---|
| DQ001 | Completeness | Missing flight ID | High |
| DQ002 | Validity | Invalid flight ID format | Medium |
| DQ003 | Uniqueness | Duplicate flight ID | High |
| DQ004 | Completeness | Missing airline | High |
| DQ005 | Validity | Invalid origin airport code | High |
| DQ006 | Validity | Invalid destination airport code | High |
| DQ007 | Consistency | Origin equals destination | High |
| DQ008 | Validity | Invalid scheduled timestamp | High |
| DQ009 | Completeness | Missing actual time on a non-cancelled flight | Medium |
| DQ010 | Validity | Invalid flight status | High |
| DQ011 | Validity | Passenger count is not a non-negative integer | High |

A non-cancelled flight counts as delayed when its computed delay exceeds
`DELAY_THRESHOLD_MINUTES` (default **15 minutes**).

## Quickstart

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m src.main
python -m unittest discover -s tests -v
```

Use your own CSV with the same required columns via `--input`:

```bash
python -m src.main --input path/to/flights.csv
```

Regenerate the demo data deterministically:

```bash
python scripts/generate_demo_data.py --rows 800 --seed 42 --output data/raw/flights_raw.csv
python -m src.main
```

## PostgreSQL (optional)

Set the connection values in your shell, then run with `--with-db`:

```bash
export DB_HOST=localhost
export DB_PORT=5432
export DB_USER=postgres
export DB_PASSWORD="your_password"
export DB_NAME=airport_data
python -m src.main --with-db
```

The pipeline executes `sql/01_postgresql_schema.sql` automatically and loads
dimension tables, fact tables, quality issues, and pipeline-run metadata.
Reporting views live in `sql/02_views.sql`; `sql/03_analysis_queries.sql`
contains analytical examples (CTEs, window functions) and
`sql/04_data_quality_queries.sql` covers quality monitoring.

## Outputs

- `data/processed/flights_clean.csv` – accepted, enriched flight records
- `data/rejected/flights_rejected.csv` – rejected source records with reasons
- `data/rejected/quality_issues.csv` – one traceable entry per detected issue
- `reports/executive_summary.csv` – headline operational and quality KPIs
- `reports/airline_kpis.csv`, `reports/route_kpis.csv` – performance by airline and route
- `reports/daily_kpis.csv`, `reports/monthly_kpis.csv` – time-based KPI trends
- `reports/data_quality_summary.csv` – grouped failed-rule analysis
- `reports/delay_statistics.csv` – descriptive delay statistics
- `reports/management_summary.md` – compact management summary
- `data/powerbi/` – BI-ready fact and dimension tables

Column-level detail is in `docs/data_dictionary.md`.

## Tests and CI

The test suite covers transformation and validation rules, duplicate
detection, cancelled-flight handling, KPI/report aggregations, executive
metric reconciliation, quality-issue generation, star-schema export, and the
all-records-rejected edge case.

GitHub Actions runs on every push and pull request across Python 3.11–3.13:
compilation, unit tests, and a full pipeline smoke test on the demo data.

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
