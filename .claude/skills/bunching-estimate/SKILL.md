---
name: bunching-estimate
description: "Run bunching estimator on speed-over-limit data. Use when user says 'estimate bunching', 'run the bunching analysis', 'excess mass at 9', or 'counterfactual density'. Supports both indirect polynomial-fit bunching (non-MI datasets) and direct bumping regression (Michigan)."
argument-hint: "[dataset or 'all']"
allowed-tools: ["Read", "Write", "Edit", "Grep", "Glob", "Bash", "Task"]
---

# Bunching Estimate

Run the bunching estimator on traffic-stop speed data. Supports Chetty-style polynomial counterfactual (non-MI) and direct bumping regression (Michigan).

## Instructions

**SPEC PENDING** — the user will provide the full specification in a follow-up message. Until then, this skill is not fully operational.

When the spec arrives, this section will contain:
- Step-by-step workflow (load data → construct running variable → fit counterfactual → compute excess/missing mass → bootstrap SEs → report)
- Michigan direct-bumping variant (construct `bumped_i` → `feols` with officer FE → cluster at officer level)
- Polynomial degree selection protocol
- Output format (tables, figures, diagnostic plots)
- Integration with `.claude/knowledge/` (notation registry, anti-patterns check)

## Examples

### Example 1: Single-state indirect bunching
**User says:** "Run bunching on Garland TX"
**Actions:** _(to be specified)_
**Result:** Excess mass estimate, counterfactual density plot, bootstrap CIs

### Example 2: Michigan direct bumping
**User says:** "Estimate the bumping rate in Michigan by race"
**Actions:** _(to be specified)_
**Result:** `feols` regression table with officer FE, race coefficients, clustered SEs

## Troubleshooting

**Error:** `speed_over` contains negative values
**Cause:** Data not yet filtered to speeding-only stops with `speed_over ∈ [1, 30]`
**Solution:** Run Stage 0 cleaning first, or invoke `/speeding-filter-audit` to verify the sample

**Error:** `bunching` package not installed
**Cause:** `renv.lock` does not yet include it
**Solution:** `renv::install("bunching"); renv::snapshot()`
