# Cor — Implementation Guide

**The cadence layer.** Cor keeps the system alive between encounters. It does not judge content — it runs the maintenance that makes judgment possible: consolidating memory, detecting stalls, refreshing freshness, and isolating the Dream pass from live context.

---

## What This Layer Must Do

Regardless of technology:

1. **Run maintenance on cadence** — not on demand, not inline with judgment
2. **Isolate the Dream pass** — offline consolidation must not contaminate live context
3. **Detect and report stalls** — identify work that has gone silent without resolution
4. **Refresh freshness** — volatile state that expires without refresh becomes false confidence for any layer that reads it
5. **Produce candidates, not final truth** — background passes write proposals; judgment accepts or rejects them

---

## Return Types

**JobList** — returned by `run_cadence_cycle()`
```
JobList {
  due: [
    {
      job_id:    string
      job_class: "freshness" | "working_memory" | "dream" | "promotion" | "stall" | "correction"
      scheduled_at: ISO8601
      overdue:   boolean
    }
  ]
  count: int
}
```

**JobOutcome** — returned by `execute_job()`
```
JobOutcome {
  job_id:       string
  status:       "ok" | "stalled" | "failed" | "skipped"  // "stalled" = job claimed but timed out without completing
  started_at:   ISO8601
  completed_at: ISO8601 | null    // null if status = "stalled" or "failed" before completion
  notes:        string | null      // summary of what the job did
  error:        string | null      // set if status = "failed"
}
```

**FreshnessUpdate** — returned by `refresh_freshness()`
```
FreshnessUpdate {
  scope:          string           // what was refreshed (session, domain, all)
  records_updated: int             // how many volatile records were refreshed
  records_expired: int             // how many were marked stale/absent
  updated_at:     ISO8601
}
```

`StallReport` is defined in the Stall Detection section below.

## The Essential Contract

```
run_cadence_cycle(now) → JobList
execute_job(job) → JobOutcome
refresh_freshness(scope) → FreshnessUpdate
report_stalls() → StallReport
```

Cor decides **when maintenance work runs** and **whether it ran successfully**. It does not decide what judgments mean or whether a promotion is correct — those decisions remain with Senso Comune.

---

## The Six Required Job Classes

**1. Freshness / heartbeat job (per-turn or short cadence)**
- Confirms active state is current
- Refreshes volatile records before TTL expiry
- Detects silent expiry of sibling cognitive state (if multi-session)

**2. Working-memory maintenance (daily-like cadence)**
- Prunes or compresses low-significance recent records
- Marks stale transient state as archived
- Frees retrieval budget for more relevant content

**3. Dream / consolidation pass (daily-like cadence, on idle)**
*Isolation is a hard constraint, not a suggestion — see below.*
- Reads recent significant records from Memoria
- Surfaces clusters, contradictions, and candidate patterns
- Writes candidate artifacts (not final promoted records)
- Returns to Senso Comune as a new ImpressionPacket for review

**4. Promotion review (weekly-like cadence)**
- Evaluates working-memory and life-experience records against promotion criteria
- Identifies candidates that have crossed significance threshold
- Proposes tier changes — SC or automated review applies them

**5. Stall detection (short cadence)**
- Queries for claimed tasks or active work that has not reported progress within expected bounds
- Emits StallReport for each detected stall
- Does not fix stalls; reports them for SC or human handling

**6. Correction review (weekly-like cadence)**
- Confirms correction chains are intact
- Identifies records that are superseded but whose successor has not been verified
- Flags unresolved contradictions for SC attention

---

## Dream Pass Isolation — Hard Constraint

*This is the TOCTOU lesson from multi-session coordination applied to memory maintenance.*

A Dream pass that runs inline during live judgment contaminates the context window, introduces race conditions, and cannot be bounded. It must be isolated.

**Three isolation patterns:**

| Pattern | Approach | Risk |
|---------|----------|------|
| Inline consolidation | Runs during live reasoning | Contaminates context; race conditions; cannot bound |
| Background isolated pass | Reads durable records, writes candidates | Safe; bounded; recommended |
| Shadow pass (candidates only) | Background produces proposals; live layer accepts/rejects | Strongest separation; more orchestration |

**Recommended: background isolated pass producing candidate outputs.**

**Isolation rules (non-negotiable):**
- Dream reads durable records from Memoria, not live mutable context
- Dream writes candidate artifacts — not direct, irreversible changes to Memoria
- Promotion and adoption require a later review or judgment pass
- Dream must complete before its outputs influence any live judgment call

If a Dream pass can write directly to Memoria while a live session is reading from it, the system has a race condition. Isolation eliminates this by construction.

**Candidate artifact schema:**
```
DreamCandidate {
  candidate_id
  candidate_type      // pattern_cluster | contradiction | promotion_candidate | correction_candidate
  source_records[]    // memory_ids that contributed to this candidate
  proposed_content    // what the candidate asserts
  confidence          // initial confidence estimate from Dream pass
  verification_req    // what would confirm or falsify this candidate
  status              // pending | accepted | rejected | expired
}
```

Candidates expire if not reviewed within a configurable window. Expiry prevents the system from accumulating a backlog of stale proposals that SC can no longer evaluate meaningfully.

---

## Cadence Bands

Define cadences in bands, not specific intervals. This preserves portability across event-driven, scheduled, and hybrid systems.

| Band | Typical trigger | Jobs |
|------|----------------|------|
| Per-turn / per-open | Session start | Freshness refresh, stall check |
| Short cadence | Every N minutes | Heartbeat, active state refresh |
| Daily-like | Once per active day | Working-memory cleanup, Dream pass |
| Weekly-like | Once per week | Promotion review, correction review, Nervi adoption review |
| Rare | On explicit trigger | Anima reflection candidate review |

"Daily-like" and "weekly-like" are intentional. A system that runs at 4 AM UTC will behave differently from one that runs after each session. What matters is the relative frequency, not the absolute schedule.

---

## Stall Detection

**StallReport schema:**
```
StallReport {
  work_id
  work_type           // task | verification | dream_pass | promotion | etc.
  claimed_at
  expected_duration
  last_progress_at
  stall_duration      // now - last_progress_at
  escalation_level    // notify | urgent | critical
}
```

Cor emits a StallReport when `stall_duration > expected_duration`. It does not resolve stalls. It reports them. Resolution is SC's domain (or human intervention for escalation_level = critical).

---

## Implementation Pattern

1. A job registry with: job class, cadence band, last run timestamp, last outcome
2. A scheduler that evaluates the registry on each heartbeat and identifies due jobs
3. A runner that executes due jobs in isolation (especially the Dream pass)
4. A reporting path that emits StallReports and DreamCandidates to appropriate consumers
5. A freshness-refresh function called on each session open

---

## Key Tradeoffs

| Decision | Conservative | Progressive |
|----------|-------------|-------------|
| Dream isolation | Inline (easy, wrong) | Background isolated pass |
| Candidate handling | Dream writes final | Dream writes candidates only |
| Stall detection | None | Active monitoring with escalation levels |
| Cadence | Fixed schedule | Adaptive to session activity |

---

## Starting Point

Minimum viable Cor:

1. A heartbeat/freshness refresh that runs on session open
2. A working-memory cleanup job that prunes records below a threshold age or significance (runs daily or after each N sessions)
3. One isolated consolidation pass that reads recent records and produces candidate summaries (even simple ones to start)
4. A rule that the consolidation pass does not run during a live judgment call

The sophistication of promotion heuristics, stall escalation, and correction review can grow incrementally. What cannot be added easily after the fact is isolation of the Dream pass — if you build it inline first, you will debug race conditions and context contamination before you can fix the architecture. Start with isolation.
