# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project aims to follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- MIT license.
- English README (`README.en.md`) alongside the German README.
- `CONTRIBUTING.md`, issue templates, and a pull request template.
- CI matrix across Python 3.11, 3.12, and 3.13.

## [1.0.0] - 2026-08-13

### Added
- End-to-end ETL pipeline (extract, transform, load, report) for synthetic
  airport operations data.
- Eleven explicit data-quality rules (DQ001–DQ011) with rejected-record
  tracking and quality-issue reporting.
- KPI reports by airline, route, day, and month, plus an executive summary
  and a Markdown management summary.
- Power BI star-schema export (fact and dimension tables, DAX measures,
  Power Query scripts, model guide).
- Optional PostgreSQL loading with schema, views, and analysis queries.
- Deterministic demo-data generator (800 rows, seed 42).
- Unit test suite and GitHub Actions CI (compile, tests, pipeline smoke test).
