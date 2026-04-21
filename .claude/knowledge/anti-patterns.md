# Anti-Patterns — Traffic Stop Leniency

**Seeded from:** [`project_overview.md`](../../project_overview.md) on 2026-04-16.

Each entry: what the anti-pattern is, why it's wrong, the correct approach, and where in the spec it's called out.

---

## AP1 — McCrary density test on a discrete running variable

- **Wrong:** Apply `DCdensity` / McCrary (2008) to `speed_over` to test for manipulation at the 10-over cutoff.
- **Why wrong:** McCrary assumes a *continuous* running variable with a smooth density under H₀. `speed_over` is integer-valued with mass points at every integer — the test's asymptotic theory does not apply and p-values are unreliable.
- **Correct:** Use **`rddensity`** (Cattaneo-Jansson-Ma, a Frandsen-style test with better finite-sample behavior) or the **Frandsen (2017)** test for discrete running variables. Report both where bandwidth choices differ.
- **Source:** `project_overview.md` §Background & motivation.

## AP2 — Collapsing to bin-level observations

- **Wrong:** Aggregate stops to ~30 bin-level counts and run regressions at the bin level (the original undergraduate-thesis approach).
- **Why wrong:** Destroys within-bin variation, prevents inclusion of officer fixed effects and covariates, and collapses the individual-level heterogeneity the project cares about (differential bunching by race).
- **Correct:** Keep the analysis at the individual-stop level. Use `fixest::feols` for high-dim FE on the micro data; use the `bunching` package (Søgaard) or hand-rolled polynomial fits for the counterfactual density — but estimate excess mass from the micro distribution, not from pre-aggregated bins.
- **Source:** `project_overview.md` §Background & motivation.

## AP3 — Trusting `subject_race` in Michigan without inspecting `raw_Race`

- **Wrong:** Use SOPP's cleaned `subject_race` directly for MI heterogeneity analyses.
- **Why wrong:** SOPP's MI cleaning produces a sparse `subject_race`. The raw field `raw_Race` covers 97.8% of MI stops. Ignoring `raw_Race` would drop the jurisdiction that anchors the whole project.
- **Correct:** Before any MI analysis, inspect `raw_Race` coverage *on the speeding subsample*. Document the recoding (`raw_Race` → harmonized `race`) explicitly — ideally as the output of `/harmonize-race`.
- **Source:** `project_overview.md` §Open methodological questions #1.

## AP4 — Fuzzy violation filter

- **Wrong:** Filter speeding stops with a one-liner like `str_detect(violation, "speed")` without inspecting state-specific encoding.
- **Why wrong:** Each jurisdiction encodes speeding differently (free-text vs. statute code vs. a mix). A lazy regex either drops real speeding stops or includes non-speeding violations, both of which bias the bunching estimator.
- **Correct:** For each dataset, run `unique(violation)` / value-count tables, build an explicit inclusion rule (keywords + statute codes), document the rule in an appendix, and audit via `/speeding-filter-audit`.
- **Source:** `project_overview.md` §Open methodological questions #2.

## AP5 — Assuming 10-over is the penalty threshold in every jurisdiction

- **Wrong:** Use `speed_over = 9` as the bunching point universally.
- **Why wrong:** Penalty schedules are state-specific. Some jurisdictions have primary thresholds at 15-over or 20-over, plus additional steps (25-over reckless, etc.). The bunching point depends on where the penalty actually jumps.
- **Correct:** Verify the threshold empirically per jurisdiction. For **Michigan specifically**, the raw data contain `CivilInfraction`, `Misdemeanor`, and `Felony` flags — tabulate these against `speed_over` to identify the actual discontinuity points before writing `bumping` calls. Keep 10-over as the working assumption, but report a sensitivity analysis.
- **Source:** `project_overview.md` §Open methodological questions #3.

## AP6 — Ignoring selection into `speed` being recorded

- **Wrong:** Run the bunching estimator on `speed`-complete stops and treat it as a random sample of speeding stops.
- **Why wrong:** `speed` is populated 12–52% of the time depending on jurisdiction. If missingness is correlated with officer discretion, shift, or driver race, the bunching sample is not representative.
- **Correct:** Cross-tab `is.na(speed)` against officer (Tier-1), time of day, location, and driver race. Report the selection mechanism you're willing to assume and — if conditional independence is implausible — fit the estimator on the subset where missingness is plausibly exogenous (e.g., radar-clocked stops only).
- **Source:** `project_overview.md` §Open methodological questions #4.

## AP7 — Trusting `officer_id` without uniqueness verification

- **Wrong:** Use `officer_id` as the FE variable without checking whether it uniquely identifies a single officer.
- **Why wrong:** SOPP documents that in some datasets, `officer_id` values are recycled across agencies or require composite keys with `department_id` / `officer_id_hash`. Using the raw field blurs within-officer identification with between-officer comparisons.
- **Correct:** For each Tier-1 dataset, verify `officer_id` (or a composite key) uniquely identifies one officer within a meaningful time window. Use `officer_id_hash` when SOPP provides one. Report officer-count diagnostics in `/bunching-estimate`'s output.
- **Source:** `project_overview.md` §Open methodological questions #5.

---

## Extensions

_Awaiting user-supplied additions. When you discover a new pitfall, add it here with the same shape (Wrong / Why / Correct / Source), and update `MEMORY.md` with a `[LEARN:econometrics]` entry linking back to this file._
