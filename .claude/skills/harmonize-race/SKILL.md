---
name: harmonize-race
description: "Harmonize race/ethnicity categories across the 10 SOPP jurisdictions. Use when user says 'harmonize race', 'recode race', 'standardize demographics', or 'build the race crosswalk'. Handles state-specific raw fields (e.g., MI's raw_Race), missing Hispanic codes (MS, OKC), and documents every recoding decision."
argument-hint: "[dataset or 'all']"
allowed-tools: ["Read", "Write", "Edit", "Grep", "Glob", "Bash", "Task"]
---

# Harmonize Race

Standardize race/ethnicity categories across all 10 SOPP jurisdictions into a consistent coding: `white`, `black`, `hispanic`, `asian`, `other`, `na`.

## Instructions

**SPEC PENDING** — the user will provide the full specification in a follow-up message. Until then, this skill is not fully operational.

When the spec arrives, this section will contain:
- Per-dataset race-variable inspection (`unique()` / value-count audit)
- Michigan `raw_Race` → harmonized `race` mapping (critical path: 97.8% coverage)
- Handling of jurisdictions without Hispanic classification (MS, Oklahoma City OK)
- Output: crosswalk table per dataset + harmonized column appended to cleaned data
- Documentation of every recoding decision in an appendix-ready format
- Integration with `.claude/knowledge/datasets.md`

## Examples

### Example 1: Michigan race recovery
**User says:** "Harmonize race for Michigan"
**Actions:** _(to be specified)_
**Result:** `race` column mapped from `raw_Race` with documented crosswalk, coverage report

### Example 2: All datasets
**User says:** "Harmonize race across all 10 datasets"
**Actions:** _(to be specified)_
**Result:** Per-dataset crosswalk table, harmonized `race` in each cleaned parquet, summary comparison table

## Troubleshooting

**Error:** `raw_Race` not found in MI data
**Cause:** Using SOPP's cleaned CSV (which may not include raw columns)
**Solution:** Pull the raw MI data from the SOPP repo; inspect `opp/lib/states/mi/statewide.R` for the raw-to-clean mapping

**Error:** Hispanic absent in MS / OKC
**Cause:** These jurisdictions do not record Hispanic ethnicity
**Solution:** Code as `other` or `na` (document the decision); flag in the paper's limitations section
