---
name: cross-state-compare
description: "Build cross-state comparison tables and figures for bunching estimates. Use when user says 'compare states', 'cross-state table', 'transparency comparison', or 'MI vs other states'. Aggregates per-jurisdiction bunching estimates into a unified comparison with Michigan as the benchmark."
argument-hint: "[metric or 'all']"
allowed-tools: ["Read", "Write", "Edit", "Grep", "Glob", "Bash", "Task"]
---

# Cross-State Compare

Build cross-state comparison tables and figures aggregating bunching estimates across the 10 jurisdictions.

## Instructions

**SPEC PENDING** — the user will provide the full specification in a follow-up message. Until then, this skill is not fully operational.

When the spec arrives, this section will contain:
- Aggregation of per-jurisdiction bunching estimates into a unified table
- Michigan benchmark: direct bumping rate vs. indirect bunching in other states
- Demographic heterogeneity comparison: differential bunching by race across jurisdictions
- Forest plot / coefficient plot generation
- Policy-framing output: transparency regime (MI) vs. opaque regime (others)
- Integration with `.claude/knowledge/datasets.md` tier definitions

## Examples

### Example 1: MI vs. all others
**User says:** "Compare Michigan's bunching to the other 9 states"
**Actions:** _(to be specified)_
**Result:** Comparison table, forest plot, narrative summary

### Example 2: Race heterogeneity comparison
**User says:** "Show race-differential bunching across all states"
**Actions:** _(to be specified)_
**Result:** Table of race-gap estimates by jurisdiction, ranked by magnitude

## Troubleshooting

**Error:** Not all datasets have bunching estimates
**Cause:** `/bunching-estimate` has not been run for all jurisdictions yet
**Solution:** Run `/bunching-estimate all` first, then re-invoke this skill

**Error:** Estimates use different polynomial degrees
**Cause:** Per-jurisdiction sensitivity led to different `k` choices
**Solution:** Re-run with a fixed `k` for comparability, or present both fixed-`k` and optimized-`k` tables
