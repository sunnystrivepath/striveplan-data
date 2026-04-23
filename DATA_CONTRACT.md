# StrivePlan Data Contract (v1.0)

**Author:** StrivePlan engineering
**Date:** 2026-04-23
**Status:** **LOCKED** — decisions signed off by Sunny 2026-04-23. Changes require a version bump.
**Review target:** 20 minutes.

## Locked decisions (from Q1–Q7 review)

| # | Question | Decision |
|---|---|---|
| Q1 | Data repo location | **Separate public GitHub repo `striveplan-data`** |
| Q2 | Public vs private | **Public** (raw + derived + seeds; no PII, no editorial restriction on the Mitty 118 list) |
| Q3 | Week-of-4/27 dashboard preserved | **Yes** — uses existing dataset #1 untouched |
| Q4 | Mitty Top 118 becomes canonical college seed | **Yes** — deprecate the 59 prototype colleges |
| Q5 | Load raw UC datasets into Supabase as reference | **Yes** — files remain source of truth, Supabase is a replica |
| Q6 | UC discipline taxonomy frozen as UC publishes | **Yes** — no editorial renaming |
| Q7 | Historical depth grows each year | **Yes** — schema must append, never replace |

---

## TL;DR

- **Perplexity hasn't produced the new 3 datasets yet → perfect.** We lock the contract before data lands.
- **Flat files in `strivepath-data/` are the source of truth.** Supabase is a replica loaded from the files. Public dashboards consume the files directly. No drift possible.
- **Stable external IDs everywhere:** IPEDS for colleges, NCES for schools + districts, FIPS for counties, 3-letter UC codes for campuses. Never a UUID as a cross-system key.
- **My current schema has two real reconciliation costs**: (1) `colleges` + `districts` tables have no external ID columns → need migration 0029 to add them and backfill. (2) I have no `schools` table at all → needs migration 0030. Both are ~2 hours each. Everything else fits.
- **Three things Perplexity should stop / never do.** Listed in §4.

Below: open questions for you → recommendations → stop-doing list → details.

---

## 1. Open questions for you

Answer in any order. Each changes what I write next.

**Q1 — Who owns the data repo?**
Proposed: a **new, separate GitHub repo `striveplan-data`** (not inside the product repo). Reasons: (a) public dashboards can depend on it without pulling the whole product, (b) different release cadence, (c) Perplexity/analysts don't need product code. Alternative: a subfolder in the product repo. Which?

**Q2 — Public or private repo?**
The raw UC Information Center data is public. The Mitty-Top-118 filter is a proprietary editorial choice (yours). I'd make it **public** for the raw datasets (trust = the product, per your non-negotiable) but keep **editorial derived datasets private** initially. Agree?

**Q3 — Weekly publishing cadence survival**
You said "current week is week-of-4/27" and reconciliation must not break it. **My read: the week-of-4/27 dashboard uses dataset #1 (`uc_discipline_trends`) which already exists and doesn't need to change.** Reconciliation only affects the product's Supabase schema + future dataset intake. Confirm this matches your understanding?

**Q4 — Where does `Mitty Top 118` fit?**
My `colleges` table currently has 59 colleges, seeded from the HTML prototype. The Mitty Top 118 is a **larger, editorially curated list**. Proposal: **make Mitty Top 118 the canonical seed** and deprecate my 59. But the prototype's 59 includes selectivity/yield fields that may not be in the 118 list yet. Confirm?

**Q5 — Store the raw UC pulls inside Supabase, or keep them file-only?**
Three datasets are appendable facts (trends, admits-by-HS, county rollups). Storing them in Supabase lets the product query them (e.g. "show UC yield trend on the college detail page"). But it also means duplicate storage + load overhead. Recommendation: **load them all into Supabase** as read-only reference tables. Files stay as source of truth. Agree?

**Q6 — Discipline taxonomy**
UC publishes a specific set of discipline groups (Engineering, Social Sciences, etc.). There are ~11 per your description. I'd lock those exactly as UC publishes them — **no editorial collapsing** (e.g. don't merge "Engineering" and "Computer Science"). Perplexity should NOT remap. Confirm?

**Q7 — Historical depth**
You said 2019–2025 (7 years). For the county/HS dataset, is 7 years the plan forever, or are we planning to extend each year? If yes, the schema needs a `year` column with no upper bound (already in my proposal) — just flagging so Perplexity doesn't hard-code 7.

---

## 2. Strongest recommendations

### R1. Files = source of truth. Supabase = replica.

```
striveplan-data/                    (separate GitHub repo)
├── raw/                            Untouched source pulls; 1 subfolder per dataset
│   └── uc_discipline_trends/
│       ├── 2026-04-20.json         (dated pulls — never edit historical files)
│       └── README.md
├── derived/                        Aggregations + joins ready for dashboards
│   └── uc_discipline_trends_by_campus_year.csv
├── metadata/                       One .meta.json per dataset (see §5)
│   └── uc_discipline_trends.meta.json
├── schemas/                        JSON Schema per derived dataset (contract enforcement)
│   └── uc_discipline_trends.schema.json
├── seeds/                          Supabase-ready .csv files (loaded by scripts/load-*.mjs)
│   ├── uc_campuses.csv             9 rows
│   ├── uc_disciplines.csv          ~11 rows
│   ├── ca_counties.csv             58 rows (full CA, filter to 9 Bay Area at query time)
│   ├── high_schools.csv            200–280 rows (Bay Area filter; NCES-keyed)
│   └── colleges_mitty_top118.csv   118 rows (IPEDS-keyed)
├── DATA_CONTRACT.md                this file
└── README.md
```

**Why this shape:** one pull per week lands in `raw/` dated; a transform script produces `derived/` + updates `metadata/`; the product's `scripts/load-*.mjs` scripts sync Supabase reference tables from the files. Nothing in the product writes back to the files. Ever.

### R2. Canonical external IDs — lock today, never change

| Entity | ID column | Source | Example |
|---|---|---|---|
| UC campus | `campus_code` | UC's own 3-letter code | `UCB`, `UCLA`, `UCSD`, `UCD`, `UCI`, `UCSB`, `UCSC`, `UCR`, `UCM` |
| UC discipline | `discipline_slug` | snake_case of UC's published label | `engineering`, `social_sciences`, `arts_humanities`, `biological_sciences`, `physical_sciences`, `computer_science`, `business`, `education`, `interdisciplinary`, `undeclared`, `other` (final list confirmed when Perplexity ships) |
| High school | `nces_school_id` | NCES Common Core of Data (public schools) + PSS (private) | `063441006123` (12-digit) |
| County | `fips_county_code` | US Census FIPS | `06085` (Santa Clara, CA); 5-digit state+county |
| College (4-yr) | `ipeds_unitid` | IPEDS UNITID from NCES | `110635` (Stanford); 6-digit |

**Rules:**
- Every dataset that references one of these entities MUST use the external ID.
- Supabase tables get BOTH a UUID PK (for internal FKs) AND a `NOT NULL UNIQUE` external-ID column.
- Cross-dataset joins always happen on the external ID, never the UUID.
- If a record doesn't have an external ID (e.g. a college missing from IPEDS), document the exception in metadata; don't invent one.

### R3. `metadata/<dataset>.meta.json` format

Every dataset — raw or derived — gets exactly one meta file in this shape:

```json
{
  "name": "uc_discipline_trends",
  "version": "1.0.0",
  "description": "UC admissions by campus × year × discipline, 2019–2025.",
  "source": {
    "organization": "University of California Office of the President",
    "url": "https://www.universityofcalifornia.edu/about-us/information-center",
    "page": "Admissions — Discipline",
    "license": "Public data"
  },
  "pulled_at": "2026-04-20T14:00:00-07:00",
  "pulled_by": "Perplexity research",
  "row_count": 737,
  "schema_ref": "schemas/uc_discipline_trends.schema.json",
  "primary_key": ["campus_code", "year", "discipline_slug"],
  "refresh_cadence": "annual (UC refreshes ~November)",
  "known_issues": [
    "UCM discipline breakdowns start 2021 (Merced was small before)."
  ]
}
```

### R4. Schema stability rule

Once a dataset is in `derived/` and has a meta file, its column names + types are **frozen**. Changes require either (a) a minor version bump + addition of new columns (never rename/remove), or (b) a major bump + new file name (`foo_v2.csv`). The old file stays around until dashboards migrate.

---

## 3. "Stop doing this" list for Perplexity

Before Perplexity produces the 3 new datasets, tell them:

**Don't invent IDs.**
- For colleges: use **IPEDS UNITID** (lookup at https://nces.ed.gov/collegenavigator/). Every 4-year college has one.
- For high schools: use **NCES School ID** (lookup at https://nces.ed.gov/ccd/schoolsearch/). Public + charter via CCD; private via PSS (also has IDs).
- For counties: use **5-digit FIPS** (CA counties are `06001`–`06115`, odd numbers).
- For UC campuses: use the **3-letter codes** UC itself uses.

**Don't collapse or rename UC's published discipline labels.**
Keep the 11 groups exactly as UC publishes them. Editorial rollups (e.g. "STEM vs humanities") happen in `derived/`, never in `raw/`.

**Don't mix raw and derived.**
Raw pulls are one row per source record, zero aggregation, zero filtering. Dated file name (`2026-04-20.json`). Aggregations go into a separate `derived/` file generated by a transform script that's committed to the repo.

**Don't embed metadata in data rows.**
Source URL, pull date, row count — all in the `.meta.json`, never repeated inside every row.

**Don't output one giant file for the HS × UC × year dataset.**
280 schools × 9 UCs × 7 years = 17,640 rows. That's fine as one CSV. But don't produce 280 separate files. One CSV per dataset.

**Don't include PII.**
Public UC Information Center data is already redacted. If Perplexity is pulling from any secondary source, scrub anything below aggregate level.

---

## 4. Current product data model (honest assessment)

Current Supabase tables that touch reference data:

| Table | Rows | Has external ID? | Source of truth | Honest notes |
|---|---|---|---|---|
| `colleges` | 59 | ❌ (UUID only, name-unique) | HTML prototype seed | Improvised. Fields are a grab-bag from the prototype: `avg_gpa`, `avg_sat`, `percent_aid`, `greek_life`, etc. Not CDS-sourced. Not standardized. |
| `college_cds` | 32 | FK to `colleges.id` | HTML prototype | Only has a subset of CDS fields. `factors` and `rounds` are free-form JSONB. Fine for the product UI; not queryable outside. |
| `districts` | 54 | ❌ (UUID, name+state unique) | Hand-seeded in migration 0012 | Improvised. No NCES IDs. |
| `summer_programs` | 105 | ❌ | Prototype + consultant-added | Pure reference library, not tied to outcomes. |
| `competitions` | 69 | ❌ | Prototype + consultant-added | Same. |
| `schools` (HS) | — | N/A | **Does not exist** | Students currently type a free-text `school` in their profile. No FK, no dedup. |
| `student_profiles.school` | — | free text | — | This needs to become `school_id FK → schools.id` so we can aggregate outcomes by school. Part of migration 0030. |

**Where I improvised:**
- No external IDs on any reference table — everything was local-UUID-only. Fine for an MVP product, fatal for a unified data layer.
- The `colleges` schema mirrors the prototype's UI needs, not CDS canonical fields.
- `districts` was hand-typed from memory of California districts; only ~54 of 900+ CA districts exist.

**Where I was intentional:**
- Every reference table has a `name` unique index so it's safe to upsert from a seed script.
- Every family-scoped table (tasks, courses, colleges-per-student, etc.) is UUID-PK with FK to `families`. That stays.
- Audit log + RLS policies are production-grade and don't need changes for this contract.

---

## 5. Schema reconciliation — dataset by dataset

### Dataset 1: `uc_discipline_trends` (EXISTS, 737 rows)

**Your schema:** `{campus, year, discipline, applicants, admits, enrolled, admit_rate, yield_rate}`

**Reconciled schema (derived/ + Supabase):**

```
uc_admissions_by_campus_year_discipline {
  campus_code:       text   (FK → uc_campuses.campus_code)  e.g. 'UCB'
  year:              int    (2019..2025)
  discipline_slug:   text   (FK → uc_disciplines.discipline_slug)
  applicants:        int
  admits:            int
  enrolled:          int
  admit_rate:        numeric(5,4)   (decimal, e.g. 0.1432)
  yield_rate:        numeric(5,4)
  PK: (campus_code, year, discipline_slug)
}
```

**Changes from your current:**
- `campus` → `campus_code` using UC 3-letter codes
- `discipline` → `discipline_slug` using frozen snake_case labels
- Store rates as decimals, not percentages (avoids the "is 14.32 or 0.1432?" ambiguity)

**Supabase impact:** New table `uc_admissions_by_campus_year_discipline`. New reference tables `uc_campuses` (9 rows) + `uc_disciplines` (11 rows). ~30 min of migration writing.

**Perplexity rework:** rename 2 columns in the JSON output (campus→campus_code, discipline→discipline_slug). ~5 min.

---

### Dataset 2: `mitty_top118_colleges` (EXISTS, 118 rows)

**Your format:** Markdown list of 118 college names.

**Reconciled schema:**

```
colleges {
  id:                 uuid PK
  ipeds_unitid:       int  UNIQUE NOT NULL        (6-digit IPEDS)
  name:               text
  mitty_tier:         text (nullable)              'mitty_top_118' for these 118
  is_uc:              boolean                      (computed: IPEDS ∈ UC set)
  ... existing columns retained for back-compat ...
}
```

**Changes:**
- Add `ipeds_unitid` column to `colleges`. Backfill existing 59 rows manually (small).
- Insert ~60 new rows (118 − 59 overlap = new additions, needs dedup by name).
- Add `mitty_tier` tag so the dashboard can filter.

**Supabase impact:** Migration 0029 adds column + unique index + inserts. Backfilling the 59 existing rows with IPEDS manually: **~1 hour of research** (can be done from the NCES college navigator; I can automate if Perplexity has the IPEDS for all 118).

**Perplexity rework:** output `mitty_top118_colleges.csv` with columns `ipeds_unitid,name` (minimum). Any extra fields like URL/state are welcomed.

---

### Dataset 3: `uc_admits_by_hs_uc_year` (COMING, ~17,640 rows)

**Your schema as-described:** UC admits per Bay Area HS × UC × year (2019–2025).

**Reconciled schema:**

```
uc_admissions_by_school_year_campus {
  nces_school_id:   text   (FK → high_schools.nces_school_id, 12-digit)
  campus_code:      text   (FK → uc_campuses.campus_code)
  year:             int
  applicants:       int
  admits:           int
  enrolled:         int
  admit_rate:       numeric(5,4)
  yield_rate:       numeric(5,4)
  PK: (nces_school_id, campus_code, year)
}

high_schools {
  nces_school_id:   text PK
  name:             text
  city:             text
  state:            text  default 'CA'
  fips_county_code: text  (FK → ca_counties.fips_county_code)
  school_type:      text  ('public' | 'private' | 'charter')
  enrollment:       int   (most-recent reported, optional)
}
```

**Supabase impact:** Migration 0030 creates `high_schools` + `uc_admissions_by_school_year_campus`. **~2 hours including RLS + seed-loader.**

**Perplexity rework:** output two files: `high_schools.csv` (one row per school, keyed by NCES ID) and `uc_admits_by_hs.csv` (the facts). See §6 for exact column order.

---

### Dataset 4: `bay_area_county_rollups` (COMING, derived)

**Your schema as-described:** 9 counties × 9 UCs × 7 years = 567 rows, derived from #3.

**Reconciled schema:** pure aggregation, doesn't need its own input — it's SELECT-able from #3.

```
uc_admissions_by_county_year_campus {
  fips_county_code: text
  campus_code:      text
  year:             int
  schools_reporting: int
  applicants:       int
  admits:           int
  enrolled:         int
  admit_rate:       numeric(5,4)
  yield_rate:       numeric(5,4)
  PK: (fips_county_code, campus_code, year)
}
```

**Supabase impact:** either a materialized view over #3 (fastest query; 30 min) or a separate table loaded by a transform script (more flexible; 1 hr). Recommend the **materialized view**.

**Perplexity rework:** none. Derived entirely from #3.

---

### Dataset 5: `sat_act_submission_rates` (COMING, 118 rows)

**Your schema as-described:** % submitting SAT/ACT, 25/50/75 percentile ranges, test-optional vs blind policy per college in the Mitty 118.

**Reconciled schema:** extends the existing `college_cds` table:

```sql
alter table college_cds
  add column ipeds_unitid         int references colleges(ipeds_unitid),
  add column cds_year              text,
  add column policy                text check (policy in
    ('required','test_optional','test_blind','test_flexible')),
  add column pct_submitting_sat    numeric(4,3),
  add column pct_submitting_act    numeric(4,3),
  add column sat_ebrw_p25          int,
  add column sat_ebrw_p50          int,
  add column sat_ebrw_p75          int,
  add column sat_math_p25          int,
  add column sat_math_p50          int,
  add column sat_math_p75          int,
  add column act_comp_p25          int,
  add column act_comp_p50          int,
  add column act_comp_p75          int;
```

**Supabase impact:** migration 0031. Existing 32 CDS rows survive (add NULL columns). ~30 min.

**Perplexity rework:** output `college_cds_test_scores.csv` keyed by `ipeds_unitid` with those exact columns.

---

## 6. Exact file formats Perplexity should produce

Commit these shapes to the repo as `schemas/*.schema.json` (JSON Schema). Perplexity gets a link to each and outputs the matching CSV/JSON.

### `raw/uc_discipline_trends/YYYY-MM-DD.json`
Already-existing shape. Don't change.

### `derived/uc_admissions_by_campus_year_discipline.csv`
```
campus_code,year,discipline_slug,applicants,admits,enrolled,admit_rate,yield_rate
UCB,2025,engineering,12345,1234,678,0.1000,0.5494
...
```

### `seeds/uc_campuses.csv`
```
campus_code,name,city,founded
UCB,University of California Berkeley,Berkeley,1868
UCLA,University of California Los Angeles,Los Angeles,1919
...
```

### `seeds/uc_disciplines.csv`
```
discipline_slug,label
engineering,Engineering
social_sciences,Social Sciences
...
```

### `seeds/ca_counties.csv` (all 58, filter by `is_bay_area`)
```
fips_county_code,name,is_bay_area
06001,Alameda,true
06013,Contra Costa,true
06041,Marin,true
06055,Napa,true
06075,San Francisco,true
06081,San Mateo,true
06085,Santa Clara,true
06095,Solano,true
06097,Sonoma,true
06003,Alpine,false
...
```

### `seeds/high_schools.csv`
```
nces_school_id,name,city,state,fips_county_code,school_type,enrollment
063441006123,Archbishop Mitty High School,San Jose,CA,06085,private,1700
...
```

### `derived/uc_admits_by_hs.csv`
```
nces_school_id,campus_code,year,applicants,admits,enrolled,admit_rate,yield_rate
063441006123,UCB,2025,45,12,5,0.2667,0.4167
...
```

### `derived/college_cds_test_scores.csv`
```
ipeds_unitid,cds_year,policy,pct_submitting_sat,pct_submitting_act,sat_ebrw_p25,sat_ebrw_p50,sat_ebrw_p75,sat_math_p25,sat_math_p50,sat_math_p75,act_comp_p25,act_comp_p50,act_comp_p75
110635,2024-25,test_optional,0.350,0.180,730,760,780,760,790,800,33,34,35
...
```

---

## 7. Cost of reconciliation

| Change | Cost | Why |
|---|---|---|
| Create `striveplan-data` repo + folder structure + this contract | 1 hr | Already mostly drafted in this doc |
| Migration 0029: add `ipeds_unitid` to `colleges`; backfill 59 rows | 2 hrs | IPEDS lookup is 5s per college; ~30 min + migration writing |
| Migration 0030: new `high_schools`, `uc_campuses`, `uc_disciplines`, `ca_counties`, `uc_admissions_by_school_year_campus`, `uc_admissions_by_campus_year_discipline` tables + RLS + seeds | 3 hrs | Largest piece; bundling 4 reference tables + 2 fact tables into one migration for atomicity |
| Migration 0031: extend `college_cds` with SAT/ACT columns | 30 min | Pure column additions |
| `scripts/load-*.mjs` seed loaders (one per derived file) | 2 hrs | Reuse existing pattern from `seed-colleges.mjs` |
| RLS tests for new reference tables | 1 hr | All `auth.uid() IS NOT NULL` read, admin-write; template exists |
| Update `family_members.school` FK + backfill | 1 hr | Students currently have free-text school; migrate to `school_id` with a best-effort text-match backfill |
| **Total** | **~10 hrs** | One focused day, spread over ~3 days with user review |

**If you agree to this contract as-is, all 10 hours are in the product repo.** Zero Perplexity rework needed — Perplexity just produces files in the shapes documented in §6.

**If you want to deviate** (e.g. use UUIDs instead of external IDs, or keep data file-only without Supabase replication), tell me in §1 — some of these items go away and others grow.

---

## 8. What this contract does NOT cover (deferred)

- **Weekly pull automation.** Once files are in the repo, who runs the transform? For now, manual — you or Perplexity drops a new dated raw file, re-runs the transform, commits. A GitHub Action for this is a later chore.
- **Materialized view refresh strategy.** For dataset #4, Supabase needs a refresh trigger (cron job) when the underlying tables change. Minor; can ship with default "refresh on load-script completion."
- **Dashboard integration patterns.** Out of scope for this contract — dashboards just consume `derived/*.csv` or query Supabase directly.
- **Editorial scoring models** (e.g. "fit score", "reach/target/safety"). Those live in the product, sourced from but not stored in the data layer.

---

## 9. Next steps (after you review)

1. You answer Q1–Q7 in §1 (~5 min).
2. I create the `striveplan-data` GitHub repo with this file + folder skeleton + schemas (~30 min).
3. You hand §3 + §6 to Perplexity as the output contract.
4. Once #3 dataset lands, I write migrations 0029–0031 in the product repo and load from the files.
5. Public dashboards consume `derived/*.csv` directly, untouched by the product load cycle.

Ready for your answers. Nothing else moves until you sign off on Q1–Q7.
