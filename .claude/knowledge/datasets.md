# Datasets — Stanford Open Policing Project

**Source:** Stanford Open Policing Project (SOPP) — <https://github.com/stanford-policylab/opp>

**Seeded from:** [`project_overview.md`](../../project_overview.md) on 2026-04-16. Raw CSVs live outside the repo (gitignored under `data/raw/`).

---

## Jurisdiction inventory (10 analysis datasets + 1 dropped)

| Tier | Dataset | Period | `speed` cov. | `posted_speed` cov. | Officer ID | `subject_race` cov. | Special notes |
|:---:|---|---|---:|---:|:---:|---:|---|
| 1 | **Statewide, MI** | 2001-07 to 2016-05 | 30.5% | 30.5% | ✅ | ⚠️ sparse; use `raw_Race` (97.8%) | **Has `charged_speed` at 91.7%** — bumping directly observable; "transparency regime" |
| 1 | Garland, TX | 2012-01 to 2019-06 | 49.8% | 49.8% | ✅ | 100% | Highest speed coverage; take `max` across duplicate rows |
| 1 | Oklahoma City, OK | 2011-01 to 2020-11 | 31.3% | 31.3% | ✅ | 99.7% | No Hispanic classification |
| 1 | Plano, TX | 2012-01 to 2015-12 | 12.6% | 13.3% | ✅ (partial) | 100% | Messy; `officer_id` only partially populated |
| 2 | Statewide, NY | 2010-01 to 2017-12 | 33.4% | 33.4% | ❌ | 100% (from `raw_RACE`) | Citations only |
| 2 | Statewide, MS | 2013-01 to 2016-07 | 34.9% | 34.9% | ❌ | 99.9% | No Hispanic classification |
| 2 | Tulsa, OK | 2009-01 to 2016-12 | 38.6% | 41.0% | ❌ | 99.0% | Citations only |
| 2 | Houston, TX | 2014-01 to 2020-11 | 29.9% | 30.8% | ❌ | 79.8% | Zeros recoded to NA |
| 2 | San Antonio, TX | 2012-01 to 2020-06 | 52.0% | 52.0% | ❌ | 99.9% | Possible duplicate records with different speeds |
| 2 | Madison, WI | 2007-09 to 2020-06 | 23.0% | 23.0% | ❌ | 98.9% | 2007 & late 2017 partial |
| — | ~~Wichita, KS~~ | 2006-01 to 2020-05 | — | 31.2% | ❌ | 93.4% | **No `speed` field — dropped** |

---

## Tier definitions

- **Tier 1** (officer ID + clean race + speed): **Statewide MI, Garland TX, Oklahoma City OK, Plano TX.** Support within-officer fixed-effects identification.
- **Tier 2** (clean race + speed, no officer ID): **Statewide NY, Statewide MS, Tulsa OK, Houston TX, San Antonio TX, Madison WI.** SEs cluster at `department × month` per the spec.
- **Tier 3** (dropped): **Wichita KS** — no `speed` field, cannot construct the running variable.

## Michigan's special role

Michigan is the **centerpiece** of the analysis. The presence of `charged_speed` means officer-level speed discounting is **directly observable** on the citation record — a transparency regime. Cross-state comparison of bunching magnitudes against Michigan's direct bumping rate becomes a quasi-natural policy experiment: does mandated transparency discipline officer discretion, and does it reduce demographic disparities in leniency?

---

## Core variables to extract (per dataset, minimum)

| Category | Columns |
|---|---|
| Speed | `speed`, `posted_speed`, `charged_speed` (MI only) |
| Running variable | `speed_over = speed − posted_speed`; `charged_over = charged_speed − posted_speed` (MI only) |
| Demographics | `subject_race`, `subject_sex`, `subject_age` |
| Identifiers | `officer_id` or `officer_id_hash` (where available); `department_id`; `county_name` |
| Time | `date`, `time` (for time-of-day FE) |
| Violation filter | `violation` (to filter to speeding-only stops) |
| Outcome | `citation_issued`, `warning_issued`, `outcome` |
| Controls | `vehicle_registration_state` (in-state vs. out-of-state), `vehicle_year` |
| MI raw (for threshold verification) | `Felony`, `Misdemeanor`, `CivilInfraction`, `raw_Race` |

## Sample restrictions (post-cleaning)

Applied per-dataset in Stage 0:

- Speeding-related violations only (filter `violation` text on keywords: `speed`, `speeding`, `mph`, and state-specific statute codes — **document the rule per state in the `/speeding-filter-audit` output**)
- Non-missing `speed` and `posted_speed`
- `speed_over ∈ [1, 30]` (drop extreme values likely to be data errors)

---

## Download protocol

```bash
# From project_overview.md § Data
git clone https://github.com/stanford-policylab/opp.git
cd opp
./download -t csv -l                          # list locations
./download -t csv -s MI -o data/raw           # fetch one state
./download -t csv -c 'garland' -o data/raw    # fetch one city
```

Consult the per-location processing scripts under `opp/lib/states/<state>/<city>.R` and `opp/data_readme.md` for jurisdiction-specific gotchas — the top-level README does not document all of them.

---

## Extensions

_Awaiting user-supplied additions (e.g., additional jurisdictions, updated coverage numbers after your own load, per-state violation-code inventories, missingness diagnostics)._
