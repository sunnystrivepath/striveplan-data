# raw/uc_discipline_trends/

Dated pulls from the UC Information Center "Fall admissions by discipline" report.

## Files

- `YYYY-MM-DD.json` — a single pull on that date. Never edit historical files.

## Schema of each JSON file

An array of records. Each record:

```json
{
  "campus": "UCLA",
  "year": 2025,
  "discipline": "Arts & Humanities",
  "applicants": 5913,
  "admits": 781,
  "enrolled": 276,
  "admit_rate": 13.21,
  "yield_rate": 35.34
}
```

Notes:

- `campus` is UC's display name; rekey to `campus_code` when producing derived outputs.
- `discipline` is UC's published label; rekey to `discipline_slug` per the seeds file.
- `admit_rate` and `yield_rate` are percentages (0–100) as UC publishes them. Derived files convert to decimals (0–1).
- `yield_rate` is often missing in the raw; the transform imputes it from `enrolled / admits`.

## Source

- Organization: University of California Office of the President
- URL: https://www.universityofcalifornia.edu/about-us/information-center/admissions-residency-and-ethnicity
- License: Public data
- Refresh cadence: annual (UC refreshes ~November each year)
