# Psyche Framework — Spec Backlog

Items that are not blocking current PRs but must be addressed before the framework is called "fully specified."

---

## BACKLOG-001 — Undefined return type schemas (QAE flagged, 2026-04-04)

**Source:** QAE review during PR #2 process  
**Severity:** Advisory — not blocking PR #2 but blocks "fully specified" claim  
**Files:** `docs/layers/nervi.md`, `docs/layers/cor.md`

**Types that need schemas defined:**

| Type | File | Contract that returns it |
|------|------|--------------------------|
| `RankedPatternList` | nervi.md | `match_trigger() → RankedPatternList` |
| `PatternRun` | nervi.md | `invoke_pattern() → PatternRun` |
| `JobList` | cor.md | `run_cadence_cycle() → JobList` |
| `JobOutcome` | cor.md | `execute_job() → JobOutcome` |
| `FreshnessUpdate` | cor.md | `refresh_freshness() → FreshnessUpdate` |

**What's needed:**
- Define minimal schema for each type (same pattern as `MemoryFragment`, `JudgmentRecord`, etc.)
- Add inline to the relevant layer file before the contract definition
- Cross-reference where types are consumed

**Owner:** Joe  
**Target PR:** #3 or standalone schema-completion PR  
**Gate:** Must be resolved before README "fully specified" language can be used

---
