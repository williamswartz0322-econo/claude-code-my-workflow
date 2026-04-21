# Notation Registry — Traffic Stop Leniency

**Scope:** all R scripts, paper drafts, and slide material for this project. When introducing a new symbol or redefining an existing one, update this file.

**Seeded from:** [`project_overview.md`](../../project_overview.md) on 2026-04-16.

---

## Symbols

| Symbol | Meaning | Domain / scope | Units | Introduced |
|---|---|---|---|---|
| `speed` | Officer-detected speed (mph) | All 10 datasets | integer mph | SOPP raw |
| `posted_speed` | Posted speed limit at stop location (mph) | All | integer mph | SOPP raw |
| `charged_speed` | Speed written on citation (may be < `speed`) | Michigan only | integer mph | SOPP raw (MI) |
| `speed_over` | Running variable: `speed − posted_speed` | All | integer mph | `project_overview.md` §Core variables |
| `charged_over` | MI-only running variable: `charged_speed − posted_speed` | Michigan | integer mph | `project_overview.md` §Core variables |
| `bumped_i` | Indicator = `1[charged_speed_i < speed_i]` (or the ==9 variant) | Michigan | {0,1} | `project_overview.md` §Stage 2 |
| `α` | Intercept in MI bumping regression | MI Stage-2 | probability | §Stage 2 |
| `β` | Race coefficient vector in MI bumping regression | MI Stage-2 | Δ probability | §Stage 2 |
| `γ` | Covariate coefficient vector in MI bumping regression | MI Stage-2 | — | §Stage 2 |
| `δ_{o(i)}` | Officer fixed effect for observation *i* (`o(i)` = officer of *i*) | Tier-1 datasets | — | §Stage 2 |
| `ε_i` | Residual | All regressions | — | §Stage 2 |
| Excess mass | Observed count − counterfactual count at `speed_over = 9` | Stage-2 non-MI | count (or share) | §Stage 2 |
| Missing mass | Counterfactual − observed at `speed_over ≥ 10` | Stage-2 non-MI | count (or share) | §Stage 2 |
| Bunching ratio | Excess mass ÷ missing mass (or excess ÷ counterfactual at cutoff) | Stage-2 non-MI | unitless | §Stage 2 |
| `k` | Polynomial degree for counterfactual density fit | Stage-2 non-MI | integer | §Stage 2 |

---

## Naming conventions

| Artifact | Convention | Example |
|---|---|---|
| R objects | `snake_case`; dataframes end in `_df`; lists of models end in `_mods` | `mi_bumping_df`, `tier1_mods` |
| Bunching estimates | `bunch_<state>_<subgroup>` | `bunch_mi_black`, `bunch_tx_gar_white` |
| Counterfactual fits | `cf_<state>_k<k>` | `cf_ny_k4` (polynomial degree 4) |
| Running-variable columns | `speed_over` / `charged_over` verbatim (never `dspeed`, `excess`, etc.) | — |
| Race coding | Post-harmonization: `race` ∈ {`white`, `black`, `hispanic`, `asian`, `other`, `na`} | — |

---

## Extensions

_Awaiting user-supplied additions. Append below; do not edit the Symbols table above without also updating any scripts that rely on it._
