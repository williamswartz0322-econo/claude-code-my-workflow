# CLAUDE.md — Traffic Stop Leniency Bunching Analysis

**Project:** Traffic Stop Leniency Bunching Analysis
**Institution:** [YOUR INSTITUTION]
**Branch:** main
**Workflow mode:** Research (R, causal inference, bunching / RDD)
**Authoritative spec:** [project_overview.md](project_overview.md)

---

## Core Principles

- **Plan first** — enter plan mode before non-trivial tasks; save plans to `quality_reports/plans/`
- **Verify after** — run the code, inspect the output, confirm at the end of every task
- **Single source of truth** — [`project_overview.md`](project_overview.md) is authoritative for research design; `data/raw/` is authoritative for data; scripts in `scripts/R/` derive everything else
- **Replicate before extending** — see [`.claude/rules/replication-protocol.md`](.claude/rules/replication-protocol.md)
- **Quality gates** — nothing ships below 80/100 (60/100 for `explorations/`)
- **[LEARN] tags** — when corrected, append `[LEARN:category] wrong → right` to [MEMORY.md](MEMORY.md)

Cross-session context lives in [MEMORY.md](MEMORY.md); plans, specs, and session logs are in [quality_reports/](quality_reports/); field-specific knowledge is in [`.claude/knowledge/`](.claude/knowledge/).

---

## Folder Structure

```
traffic-leniency/
├── CLAUDE.md                    # This file
├── MEMORY.md                    # [LEARN] entries, cross-session memory
├── project_overview.md          # Authoritative research spec
├── Bibliography_base.bib        # Paper references
├── .claude/
│   ├── rules/                   # Workflow / quality / replication rules
│   ├── agents/                  # Specialist reviewers (domain, methods, ...)
│   ├── skills/                  # Slash commands (/review-r, /bunching-estimate, ...)
│   ├── knowledge/               # Notation registry, datasets, anti-patterns
│   └── hooks/                   # Session / compaction / stop hooks
├── data/                        # (gitignored; created on first pipeline run)
│   ├── raw/                     # SOPP CSVs as downloaded
│   ├── interim/                 # Per-dataset cleaned parquet
│   └── final/                   # Harmonized analysis file
├── scripts/
│   └── R/                       # 01_load → 07_plots pipeline
├── output/                      # (created on first run) tables/, figures/
├── paper/                       # (created later) manuscript
├── quality_reports/             # plans/, specs/, session_logs/, merges/, decisions/
├── explorations/                # Research sandbox (fast-track rules apply)
├── templates/                   # Session log, quality report, spec, skill templates
└── master_supporting_docs/      # Source papers for lit review
```

Slide scaffolding (`Slides/`, `Quarto/`, `Preambles/`, `Figures/`, `docs/`) is preserved dormant from the template but not used for this research project.

---

## Commands

```bash
# Full pipeline (once scripts are populated)
Rscript scripts/R/00_run_all.R

# One-off analysis step
Rscript scripts/R/03_analyze.R

# Package restore (after cloning or renv snapshot)
Rscript -e 'renv::restore()'

# Quality score (single R script)
python scripts/quality_score.py scripts/R/03_analyze.R

# Reproducibility audit (paper ↔ outputs tolerance check)
/audit-reproducibility paper/manuscript.tex
```

Surface-sync (`./scripts/check-surface-sync.sh`) and palette-sync (`./scripts/check-palette-sync.sh`) validate the upstream template's internal consistency; drift flags from template docs (README / guide / docs/) against this fork's project-specific content are expected and can be ignored here.

---

## Quality Thresholds (advisory)

| Score | Checkpoint | Meaning |
|-------|------|---------|
| 60 | `explorations/` | Fast-track threshold; lightweight experimentation |
| 80 | Commit (`scripts/`, `paper/`) | Good enough to save |
| 90 | PR / submission | Ready for external eyes |
| 95 | Excellence | Aspirational |

Enforced by `/commit` (halts + asks for override); not enforced by a git pre-commit hook.

---

## R Coding Conventions

Details in [`.claude/rules/r-code-conventions.md`](.claude/rules/r-code-conventions.md). Key tools:

| Tool | Use | When |
|------|-----|------|
| `renv` | Pin package versions | Repo-wide; snapshot after adding any dependency |
| `here` | Build paths relative to project root | Any file I/O in `scripts/R/` |
| `targets` | Pipeline orchestration + invalidation | Multi-stage work (clean → harmonize → estimate → plot) |
| `fixest::feols` | High-dim fixed effects + clustered SEs | Michigan officer-FE regressions, Tier-1 specifications |
| `modelsummary` | Regression tables | Final `.tex` / `.html` outputs in `output/tables/` |
| `rdrobust` / `rddensity` / `RDHonest` / `bunching` | RDD + bunching inference | Stage 2–3 estimators |
| `set.seed()` at top | Reproducibility | Every stochastic script (bootstrap, resampling) |

---

## Knowledge Base

Three files in [`.claude/knowledge/`](.claude/knowledge/), seeded from `project_overview.md`:

- [`notation-registry.md`](.claude/knowledge/notation-registry.md) — `speed_over`, `charged_over`, `bumped_i`, excess/missing mass, bunching ratio
- [`datasets.md`](.claude/knowledge/datasets.md) — the 10-jurisdiction inventory, tier definitions, variable columns, Michigan's transparency role
- [`anti-patterns.md`](.claude/knowledge/anti-patterns.md) — seven pitfalls called out in the spec (McCrary on discrete, bin-collapse, MI race recovery, violation filter, 10-over assumption, selection into speed, officer-ID quality)

Update when: new notation is introduced, a new dataset is added, or a new pitfall is uncovered during analysis.

---

## Skills Quick Reference

**Research workhorses** (use often):

| Command | What It Does |
|---------|--------------|
| `/review-r [file]` | R code quality review |
| `/data-analysis [dataset]` | End-to-end R analysis |
| `/audit-reproducibility [paper]` | Enforce replication tolerance on paper ↔ code |
| `/lit-review [topic]` | Literature search + synthesis |
| `/research-ideation [topic]` | RQs + hypotheses + empirical strategies |
| `/interview-me [topic]` | Interactive research-idea formalization |
| `/review-paper [file]` | Manuscript review (single / `--adversarial` / `--peer <journal>`) |
| `/respond-to-referees` | R&R cross-reference + response draft |
| `/seven-pass-review` | 7-parallel-agent manuscript review |
| `/verify-claims [file]` | Chain-of-Verification fact-check |
| `/validate-bib` | Cross-reference citations against `Bibliography_base.bib` |
| `/commit [msg]` | Stage, commit, PR, merge |
| `/learn [skill-name]` | Extract session discovery into persistent skill |
| `/deep-audit` | Repo-wide consistency audit |
| `/permission-check` | Diagnose permission-layer prompts |
| `/context-status` | Session health + context usage |

**Project-specific (scaffolded; specs pending user follow-up):**

| Command | What It Does |
|---------|--------------|
| `/bunching-estimate` | *(spec pending)* Run bunching estimator on speed-over-limit data |
| `/harmonize-race` | *(spec pending)* Harmonize race categories across 10 jurisdictions |
| `/cross-state-compare` | *(spec pending)* Build cross-state comparison tables / figures |
| `/speeding-filter-audit` | *(spec pending)* Audit violation filter for speeding stops |

**Slide-mode (dormant):** slide-authoring skills (`/compile-latex`, `/deploy`, `/qa-quarto`, `/translate-to-quarto`, `/visual-audit`, `/create-lecture`, `/new-diagram`, `/extract-tikz`, `/slide-excellence`, `/pedagogy-review`, `/devils-advocate`, `/proofread`) are preserved on disk but path-scoped to `Slides/**` / `Quarto/**` — they do not load for R work. See the template's README for details.

---

## Current Project State

**Datasets** (from [`project_overview.md`](project_overview.md); also mirrored in [`.claude/knowledge/datasets.md`](.claude/knowledge/datasets.md)):

| Tier | Jurisdiction | Period | Speed cov. | Officer ID | Race | Notes |
|:---:|---|---|---:|:---:|:---:|---|
| 1 | **Statewide, MI** | 2001-07 to 2016-05 | 30.5% | ✅ | ⚠️ use `raw_Race` (97.8%) | `charged_speed` 91.7% — centerpiece |
| 1 | Garland, TX | 2012-01 to 2019-06 | 49.8% | ✅ | ✅ 100% | Highest speed coverage |
| 1 | Oklahoma City, OK | 2011-01 to 2020-11 | 31.3% | ✅ | ✅ 99.7% | No Hispanic code |
| 1 | Plano, TX | 2012-01 to 2015-12 | 12.6% | ✅ (partial) | ✅ 100% | Messy officer IDs |
| 2 | Statewide, NY | 2010-01 to 2017-12 | 33.4% | ❌ | ✅ 100% | Citations only |
| 2 | Statewide, MS | 2013-01 to 2016-07 | 34.9% | ❌ | ✅ 99.9% | No Hispanic code |
| 2 | Tulsa, OK | 2009-01 to 2016-12 | 38.6% | ❌ | ✅ 99.0% | Citations only |
| 2 | Houston, TX | 2014-01 to 2020-11 | 29.9% | ❌ | ✅ 79.8% | Zeros recoded NA |
| 2 | San Antonio, TX | 2012-01 to 2020-06 | 52.0% | ❌ | ✅ 99.9% | Possible duplicates |
| 2 | Madison, WI | 2007-09 to 2020-06 | 23.0% | ❌ | ✅ 98.9% | Partial 2007 / late 2017 |
| — | ~~Wichita, KS~~ | — | — | — | — | Dropped: no `speed` field |

**Pipeline state** (`scripts/R/`):

| Stage | Script | Status |
|-------|--------|--------|
| Orchestrator | `00_run_all.R` | Drafted (skeleton) |
| Load | `01_load.R` | Drafted (skeleton) |
| Clean | `02_clean.R` | Drafted (skeleton) |
| Analyze | `03_analyze.R` | Drafted (skeleton) |
| Tables | `04_tables.R` | Drafted (skeleton) |
| Figures | `05_figures.R` | Drafted (skeleton) |

The skeletons do not yet match `project_overview.md`'s 7-stage layout (`01_download` → `07_plots`) — reconciliation is a separate planned task.
