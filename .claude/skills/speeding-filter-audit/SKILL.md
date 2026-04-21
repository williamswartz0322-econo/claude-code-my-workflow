---
name: speeding-filter-audit
description: "Audit the violation filter used to define speeding stops per jurisdiction. Use when user says 'audit the filter', 'check violation codes', 'speeding filter', or 'which stops are included'. Inspects unique violation values per dataset and validates the inclusion rule against the project spec."
argument-hint: "[dataset or 'all']"
allowed-tools: ["Read", "Write", "Edit", "Grep", "Glob", "Bash", "Task"]
---

# Speeding Filter Audit

Audit the violation-field inclusion rule used to restrict each dataset to speeding-only stops.

## Instructions

**SPEC PENDING** — the user will provide the full specification in a follow-up message. Until then, this skill is not fully operational.

When the spec arrives, this section will contain:
- Per-dataset `unique(violation)` / value-count inspection
- Keyword matching: `speed`, `speeding`, `mph`, state-specific statute codes
- False-positive check: violations that match keywords but are not speeding (e.g., "speed contest")
- False-negative check: speeding violations encoded as statute numbers without keyword matches
- Coverage report: N stops total → N after speeding filter → N after speed/posted non-missing → N in final sample
- Output: per-dataset audit report + recommended inclusion regex + appendix-ready documentation
- Integration with `.claude/knowledge/anti-patterns.md` AP4 (fuzzy violation filter)

## Examples

### Example 1: Single dataset
**User says:** "Audit the speeding filter for Houston TX"
**Actions:** _(to be specified)_
**Result:** List of unique violations, flagged false positives/negatives, recommended filter, coverage funnel

### Example 2: All datasets
**User says:** "Audit speeding filters across all 10 datasets"
**Actions:** _(to be specified)_
**Result:** Per-dataset audit table, cross-dataset summary, appendix-ready documentation

## Troubleshooting

**Error:** `violation` column has >500 unique values
**Cause:** Free-text violation descriptions with typos and abbreviations
**Solution:** Group by `str_to_lower(violation)`, then fuzzy-match against known speeding patterns. Flag ambiguous cases for manual review.

**Error:** No `violation` column in dataset
**Cause:** Some SOPP datasets name this field differently
**Solution:** Check SOPP's `data_readme.md` for the dataset's schema; look for `reason_for_stop` or equivalent
