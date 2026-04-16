# Traffic Stop Leniency Bunching Analysis — Project Overview

## Research question

Do police officers differentially grant "speed discounting" leniency across driver demographics? Specifically: conditional on being pulled over for speeding, are certain demographic groups systematically more likely to have their recorded/charged speed bumped down to just below a penalty threshold (typically 10 mph over the limit)?

## Background & motivation

This project revisits an undergraduate econometrics paper. The original design used an RDD-style approach with dummies at each integer speed value as the running variable, aggregated the data to ~30 bin-level observations, and attempted a McCrary-style manipulation test. This approach failed for two reasons:

1. **Wrong tool for a discrete running variable.** McCrary assumes a continuous running variable; recorded speed-over-limit is integer-valued with mass points at the cutoff. The correct tools are density tests for discrete running variables (Frandsen 2017) or honest RDD inference (Kolesár & Rothe 2018).
2. **Throwing away individual-level variation.** Collapsing to 30 bins destroyed all within-bin variation and prevented the use of covariates, officer fixed effects, and individual-level heterogeneity estimation.

The revised design reframes the question as a **bunching / excess mass** problem at the individual level, exploits within-officer variation where possible, and uses all 11 SOPP datasets containing speed information.

## Data

**Source:** Stanford Open Policing Project (SOPP), cleaned CSVs.

**Repo:** <https://github.com/stanford-policylab/opp> — ships with a `./download` shell script and an R entry point (`opp.R`) that fetches the standardized data from Stanford's servers. The full corpus is ~10 GB; we only need the 10 datasets listed below. Use the CLI's state/city filters to avoid pulling everything:

```bash
git clone https://github.com/stanford-policylab/opp.git
cd opp
./download -t csv -l                          # list all available csv locations
./download -t csv -s MI -o /path/to/data      # pull just Michigan statewide
./download -t csv -s NY -o /path/to/data      # repeat per state
./download -t csv -c 'garland'                # or pull a specific city by regex
```

For our 10 target datasets, a single shell script should iterate through the list and download each. The repo's per-location processing scripts (`lib/states/<state>/<city>.R`) and `data_readme.md` are worth consulting for jurisdiction-specific gotchas — they often document edge cases that aren't in the top-level readme.

Eleven datasets contain both `speed` (detected) and `posted_speed` (speed limit) fields. Michigan additionally contains `charged_speed` — the speed written on the citation, which may differ from `speed` when officers discount.

### Dataset inventory

| Dataset | Period | speed coverage | posted coverage | Officer ID | Subject race | Notes |
|---|---|---|---|---|---|---|
| **Statewide, MI** | 2001-07 to 2016-05 | 30.5% | 30.5% | ✅ | ⚠️ `subject_race` sparse; `raw_Race` 97.8% | **Has `charged_speed` at 91.7%** — bumping directly observed |
| Statewide, NY | 2010-01 to 2017-12 | 33.4% | 33.4% | ❌ | ✅ 100% (from `raw_RACE`) | Citations only |
| Statewide, MS | 2013-01 to 2016-07 | 34.9% | 34.9% | ❌ | ✅ 99.9% | No Hispanic classification |
| Oklahoma City, OK | 2011-01 to 2020-11 | 31.3% | 31.3% | ✅ | ✅ 99.7% | No Hispanic classification |
| Tulsa, OK | 2009-01 to 2016-12 | 38.6% | 41.0% | ❌ | ✅ 99.0% | Citations only |
| Garland, TX | 2012-01 to 2019-06 | 49.8% | 49.8% | ✅ | ✅ 100% | Highest speed coverage; max across duplicate rows |
| Houston, TX | 2014-01 to 2020-11 | 29.9% | 30.8% | ❌ | ✅ 79.8% | Zeros recoded to NA |
| Plano, TX | 2012-01 to 2015-12 | 12.6% | 13.3% | ✅ | ✅ 100% | Messy; officer_id partially populated |
| San Antonio, TX | 2012-01 to 2020-06 | 52.0% | 52.0% | ❌ | ✅ 99.9% | Possible duplicate records with different speeds |
| Madison, WI | 2007-09 to 2020-06 | 23.0% | 23.0% | ❌ | ✅ 98.9% | 2007 & late 2017 partial |
| Wichita, KS | 2006-01 to 2020-05 | — | 31.2% | ❌ | ✅ 93.4% | **No `speed` field — cannot compute running variable, likely drop** |

**Tier 1** (officer ID + clean race + speed): Statewide MI, Garland TX, Oklahoma City OK, Plano TX
**Tier 2** (clean race + speed, no officer ID): Statewide NY, Statewide MS, Tulsa OK, Houston TX, San Antonio TX, Madison WI
**Tier 3** (drop): Wichita KS

### The Michigan angle

Michigan is the centerpiece of the analysis and also generates its own policy story. The `SpeedCharged` field implies Michigan requires officers to record the discount explicitly — i.e., the discounting is *observable to supervisors and auditors*. This may discipline officer behavior and shrink the discount overall, which is itself informative:

- Michigan = **transparency regime**: discounting is documented on the record
- Other 10 states = **opaque regime**: discounting is only inferable from the shape of the speed distribution

Cross-state comparison of bunching magnitudes (and its heterogeneity by demographics) then becomes a natural policy experiment: does mandated transparency reduce discretionary leniency, and does it reduce differential treatment?

## Core variables to extract

Per-dataset minimum:

- **Speed variables**: `speed`, `posted_speed`, and for MI also `charged_speed`
- **Running variable**: construct `speed_over = speed - posted_speed` (and for MI, `charged_over = charged_speed - posted_speed`)
- **Demographics**: `subject_race`, `subject_sex`, `subject_age`
- **Identifiers**: `officer_id` or `officer_id_hash` where available; `department_id`, `county_name`
- **Time**: `date` (and `time` for time-of-day FE if needed)
- **Violation filter**: `violation` — needed to restrict to speeding-only stops
- **Outcome**: `citation_issued`, `warning_issued`, `outcome`
- **Controls**: `vehicle_registration_state` (in-state vs. out-of-state), `vehicle_year`

For Michigan specifically, pull from the raw data where needed: `Felony`, `Misdemeanor`, `CivilInfraction` (to verify the 10-over cutoff produces a discrete penalty change).

## Analysis plan

### Stage 0: Data pipeline

1. Clone the `stanford-policylab/opp` repo and use `./download -t csv -s <STATE>` to fetch the 10 target datasets (skip Wichita). Store the raw CSVs outside the project repo (they're large; `.gitignore` them).
2. For each dataset, produce a standardized analysis file with consistent column names, restricted to:
   - Speeding-related violations (filter on `violation` text — keywords: "speed", "speeding", "mph", statute codes as appropriate per state)
   - Non-missing `speed` and `posted_speed`
   - Reasonable speed_over range (e.g., 1 to 30 mph over — drop extreme values that may be data errors)
3. Harmonize race categories across datasets (white/Black/Hispanic/Asian/Other). Document every recoding decision.
4. Produce a summary stats table across all datasets: N stops, N speeding stops, N with speed recorded, race distribution.

### Stage 1: Descriptive / diagnostic

1. Plot histograms of `speed_over` for each dataset. Visually inspect:
   - Is there a clear bunching mass at 9 mph over?
   - Does the density show the expected drop from 9 → 10?
   - Are there other bunching points (5-over, 14-over, 19-over) suggesting other thresholds?
2. For Michigan: plot `speed_over` (detected) vs. `charged_over` overlaid. Compute the fraction of stops where `charged_speed < speed` (direct bumping rate).
3. Overlay histograms by race within each dataset — visual inspection of differential bunching.
4. Check speed-field missingness patterns. Is missingness concentrated in non-speeding stops (good)? Or does it correlate with demographics/officers/location (bad)?

### Stage 2: Formal bunching estimation

**For the 10 non-MI datasets (indirect bunching):**

Estimate the counterfactual density at `speed_over = 9` using a polynomial fit to the density away from the cutoff (standard Chetty et al. / Kleven bunching approach):

- Fit polynomial of degree k to bin counts in a window around the cutoff, excluding bins near 9–10
- Counterfactual mass at 9 = polynomial prediction
- Excess mass = observed − counterfactual at 9; missing mass = counterfactual − observed at 10, 11, ...
- Bootstrap standard errors
- Run separately by race × dataset; test equality of excess mass ratios across groups

**For Michigan (direct bunching):**

Define `bumped_i = 1[charged_speed_i < speed_i & charged_speed_i - posted_speed_i == 9]` (or more generally, `bumped_i = 1[charged_speed_i < speed_i]`). Then regress:

```
bumped_i = α + β·race_i + γ·X_i + δ_o(i) + ε_i
```

with officer fixed effects `δ_o(i)` where `o(i)` is officer ID. This is the cleanest identification in the project.

Robustness: also estimate the *magnitude* of the discount (`speed_i - charged_speed_i`) conditional on being in a bumping-eligible range.

### Stage 3: Formal inference

Use discrete-running-variable-appropriate methods:

- **Frandsen (2017)** density test for manipulation at the cutoff, by race subgroup
- **Kolesár & Rothe (2018)** honest RDD CIs where RDD framing is appropriate
- Cluster SEs at officer level (Tier 1) or department × month (Tier 2)

### Stage 4: Cross-state comparison

- Compare excess-mass-at-9 ratios across all 11 datasets
- Compare differential bunching (race-heterogeneity coefficient) across datasets
- **Key comparison**: Michigan's bunching rate vs. the others. If MI exhibits less bunching, this is suggestive evidence that the transparency requirement disciplines officer discretion.
- **Key comparison 2**: Michigan's differential bunching by race vs. other states'. If MI shows less demographic disparity in bunching, transparency may also reduce differential treatment.

### Stage 5: Policy framing

Write up findings with attention to:
- Magnitude of leniency (fraction of stops where speed is discounted)
- Demographic heterogeneity in leniency
- The Michigan natural experiment interpretation
- Policy implications for mandated officer transparency

## Technical requirements

- Language: R
- Core packages:
  - `tidyverse` (dplyr, tidyr, readr, purrr, ggplot2) for data wrangling and plotting
  - `data.table` for large-file reads where `readr` is slow (SOPP CSVs can be multi-GB)
  - `arrow` for writing intermediate parquet files
  - `fixest` for high-dimensional fixed-effects regressions (officer FE, clustered SEs, interactions) — this is the workhorse for the Michigan within-officer specifications
  - `modelsummary` for regression tables
- Specialized econometrics:
  - `rdrobust` — Calonico-Cattaneo-Titiunik RDD inference, supports discrete running variables
  - `rddensity` — Cattaneo-Jansson-Ma manipulation test (Frandsen-style alternative with better implementation)
  - `RDHonest` — Kolesár & Rothe honest RDD confidence intervals
  - `bunching` (Jakob Egholt Søgaard) — canonical Chetty-style bunching estimator in R, including bootstrapped SEs. Alternatively, hand-roll with polynomial fits for full control.
- Reproducibility: `renv` for package version pinning; `here` for path management; `targets` strongly recommended for the pipeline (it's the R analogue of Make / Snakemake and handles invalidation cleanly across the multi-stage analysis)
- Version control: git
- Project structure:
  ```
  /data
    /raw          # SOPP CSVs as downloaded
    /interim      # per-dataset cleaned .parquet files
    /final        # harmonized analysis file
  /R
    /01_download  # scripts to pull SOPP data
    /02_clean     # per-dataset cleaning
    /03_harmonize # build harmonized analysis file
    /04_descriptive
    /05_bunching
    /06_inference
    /07_plots
  /output
    /tables
    /figures
  /paper
  _targets.R      # pipeline definition if using {targets}
  renv.lock
  ```

## Open methodological questions to resolve early

1. **Michigan race variable**: before anything else, inspect `raw_Race` in Michigan. Is it recoverable for >80% of speeding stops, even if SOPP's cleaned `subject_race` is sparse? This determines whether MI carries the main analysis or a supporting role.

2. **Violation filter precision**: each state encodes speeding violations differently. Need to inspect unique values of `violation` in each dataset and construct a defensible inclusion rule. Document this in an appendix.

3. **The 10-over assumption**: the 10-over threshold as a meaningful penalty jump is jurisdiction-specific. Verify by state — some states have a 15-over or 20-over threshold instead, or additional thresholds (e.g., 25-over = reckless driving). For MI, use the `CivilInfraction`/`Misdemeanor`/`Felony` raw columns to identify actual penalty-schedule discontinuities empirically rather than assuming 10-over.

4. **Selection into recording speed**: when `speed` is populated only 30% of the time, understand the selection. If it's populated only for radar-clocked stops and missing for visual-estimate stops, that's a specific subsample with its own interpretation. Cross-tab missingness against officer, time, location.

5. **Officer ID quality**: SOPP notes that in some datasets, officer IDs are non-unique across agencies or require `officer_id_hash` combined with other identifiers. Verify per-dataset that within-officer FE is actually identifying within-person variation.

## Key references

- **Feigenberg & Miller** — bunching analysis of police discretion in traffic stops (the SOPP readme links to this; the JMP version). This is the closest prior work and needs to be read first; the project's marginal contribution must be articulated against it.
- **Kolesár & Rothe (2018, AER)** — honest RDD inference with discrete running variables
- **Frandsen (2017)** — manipulation test for discrete running variables
- **Chetty, Friedman, Olsen, Pistaferri (2011)** — bunching estimator methodology
- **Kleven (2016)** — bunching estimators review
- **Anwar & Fang (2006)** — own-race bias tests in police search decisions (if officer demographics available)
- **Goncalves & Mello (2021, AER)** — closely related work on traffic stop discretion and racial bias

## Deliverables

1. Harmonized analysis dataset covering all 11 jurisdictions
2. Reproducible pipeline (one-command replication from raw data)
3. Descriptive figures per dataset
4. Bunching estimates by race for all datasets
5. Cross-dataset comparison figure / table
6. Paper draft with Michigan as centerpiece and cross-state transparency comparison as the policy contribution
