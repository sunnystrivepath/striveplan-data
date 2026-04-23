# striveplan-data

Source-of-truth datasets powering [StrivePlan](https://striveplan.vercel.app)
and the public college-admissions dashboards at
[mystrivepath.com](https://mystrivepath.com).

All data here is public (IPEDS / NCES / UC Information Center / Common Data
Set). No PII. The repo is versioned in git so dashboards and the product
replica stay aligned.

## What's here

- **[`DATA_CONTRACT.md`](./DATA_CONTRACT.md)** — the contract governing what
  goes where, canonical IDs, and how new data is added. Read this first.
- `raw/` — untouched source pulls, one subfolder per dataset, one file per
  dated pull. Never edited.
- `derived/` — aggregations + joins ready for dashboards. Produced by a
  transform script committed to this repo.
- `seeds/` — Supabase-ready CSVs loaded by
  [`scripts/load-*.mjs`](https://github.com/sunnystrivepath/striveplan)
  in the product repo.
- `metadata/` — one `<dataset>.meta.json` per dataset with source URL, pull
  date, row count, schema link.
- `schemas/` — JSON Schema per derived dataset. These are the contract.

## Canonical entity IDs (locked)

| Entity | ID | Source |
|---|---|---|
| UC campus | 3-letter `campus_code` | UC's own abbreviation (`UCB`, `UCLA`, …) |
| UC discipline | `discipline_slug` | snake_case of UC's published label |
| High school | 12-digit `nces_school_id` | NCES CCD (public/charter) + PSS (private) |
| California county | 5-digit `fips_county_code` | US Census FIPS |
| 4-year college | 6-digit `ipeds_unitid` | IPEDS UNITID from NCES |

Every dataset that references one of these entities uses the external ID, not
a local UUID. Never invent an ID.

## Refresh cadence

- **UC Information Center data:** annual, ~November. A new dated file appears
  in `raw/<dataset>/YYYY-MM-DD.json`.
- **Common Data Set (college test scores):** per college, whenever that
  college publishes a new CDS. Dated pull file per college per year.
- **NCES school/district directory:** biennial.

## How to query this data outside the product

Everything is CSV or JSON. Open in a notebook, a SQL client (DuckDB reads CSV
directly), or Excel. No credentials needed.

```bash
# Example — DuckDB over the derived CSVs
duckdb
> SELECT campus_code, year, SUM(admits) AS total_admits
  FROM read_csv_auto('derived/uc_admissions_by_campus_year_discipline.csv')
  WHERE year = 2025
  GROUP BY 1, 2
  ORDER BY total_admits DESC;
```

## Contributing new data

1. Drop the source pull in `raw/<dataset-name>/YYYY-MM-DD.<ext>`.
2. Update or create `metadata/<dataset-name>.meta.json`.
3. If the dataset is new, add a JSON Schema in `schemas/`.
4. Run the transform script (once we have one) to regenerate `derived/`.
5. Open a PR. The data contract enforces schema stability.

See [`DATA_CONTRACT.md §3`](./DATA_CONTRACT.md) for the "stop doing this" list
given to data contributors.
