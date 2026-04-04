# Memoria — Implementation Guide

**The experience layer.** Memoria stores what judgment has processed, organizes it by significance and recency, and makes it retrievable for future encounters. It is not a log. It is not a cache. It is the accumulated experience that makes the agent different on day 100 than it was on day one.

---

## What This Layer Must Do

Regardless of technology:

1. **Accept judged records** from Senso Comune — not raw input, not transcript
2. **Organize by tier** — working memory, life experience, and wisdom are structurally different, not just differently labeled
3. **Support correction chains** — the system must be able to say "I believed X, then discovered X was wrong, and now believe Y" — with the history intact
4. **Retrieve by composite relevance** — not just recency, not just similarity, but a combination of signals that reflects what is actually useful right now
5. **Manage promotion** — experience moves from working to life experience to wisdom through a governed process, not automatically on age alone

---

## The Essential Record Schema


```
MemoryRecord {
  memory_id
  content
  summary              // short retrieval-oriented description
  tier                 // working | life_xp | wisdom
  impression_force     // significance score at time of write
  emotional_tags[]     // fear | curiosity | confidence | doubt | passion | etc.
  source_refs[]        // what this record was written from
  created_at
  updated_at
  domain               // project, thread, task class
  confidence           // how well-verified is this record?
  is_correction        // true if this record corrects a prior one
  supersedes_id        // record_id of the record this corrects (if is_correction)
  superseded_by_id     // record_id of the correction that supersedes this (if any)
  status               // active | superseded | archived
}
```

**High-value optional fields:**
- `retrieval_count` — how many times has this been recalled?
- `last_retrieved_at` — when was this last used?
- `verification_count` — how many times has this been tested?
- `verification_outcome` — what was the last verification result?
- `adoption_effect` — has this been adopted into Nervi patterns?

---

## The Three Tiers

```
WISDOM (accumulated over months)
  High verification. Survived correction. Distilled.
  Retrieved with highest weight. Changes slowest.
  → drives Nervi pattern recognition and Anima reflection candidates

LIFE EXPERIENCE (earned, significant)
  High impression force. Emotionally weighted.
  Significant enough to outlast working memory.
  → forms the correction baseline and long-term salience signal

WORKING MEMORY (recent, fast-fading)
  Low commitment. High accessibility. Recency-weighted.
  Pruned regularly if not promoted or repeatedly retrieved.
  → drives near-term context assembly in Imprensiva
```

**Tier assignment:** Senso Comune assigns tier at write time based on `memory_write_intent`. Memoria stores what it receives. Tier changes (promotion) happen through the promotion process, not through direct rewrite.

---

## Correction Chains — The Mechanism That Makes Memory Revisable



Correction must not delete the old record. A growth architecture needs to know how the agent was wrong, not just what it currently believes.

**Minimal correction chain:**
```
Record R1 (status: superseded, superseded_by_id: R2.memory_id)
    ↓
Record R2 (is_correction: true, supersedes_id: R1.memory_id, status: active)
```

**Extended chain (multiple corrections over time):**
```
R1 → R2 → R3
```
Where each later record either corrects, refines, or narrows the validity conditions of the earlier one.

**Retrieval rules for correction chains:**
- Default retrieval surfaces the latest active record in a chain
- Debugging and reflection views may surface the full chain
- Both R1 and R2 remain queryable — R1 carries the history of being wrong

**Why this matters:** without correction lineage, the system can correct an error but cannot explain the correction, cannot verify the correction held, and cannot recover if the correction itself turns out to be wrong.

---


## Temporal Weighting

Memory records do not decay automatically by age. Recency affects retrieval weight but not stored impression force. An old fear record at Life XP tier retains its impression force unless explicitly superseded by a correction chain entry. This is intentional: the framework treats emotional weight as durable until corrected by experience, not weakened by time. If temporal decay is desired in your implementation, apply it at retrieval time via a recency multiplier on `impression_force` — not by modifying stored records.

**Recency multiplier pattern (if needed):**
```
effective_weight = stored_impression_force × recency_weight(age, tier)
```
Where `recency_weight` decays with age at a rate appropriate for the tier — faster for Working, slower for Life XP, very slow for Wisdom. The stored record is never modified by this multiplier; it is applied only during retrieval scoring.

**Suggested starting function:**
```
recency_weight(age_days, tier) = e^(-λ × age_days)

Suggested λ by tier:
  working:  λ = 0.1   (half-weight after ~7 days)
  life_xp:  λ = 0.01  (half-weight after ~70 days)
  wisdom:   λ = 0.001 (half-weight after ~700 days)
```
These are starting points, not prescriptions. Adjust λ based on the timescales that matter for your domain. If your agent operates in fast-moving contexts, increase λ for all tiers. If continuity across months is important, decrease it.

## Tier Promotion

Promotion is a governed transition, not an automatic age-based movement.

**General promotion criteria (no specific thresholds — these are implementation-specific):**
- Repeated retrieval across different contexts
- Successful verification (tested, matched, not contradicted)
- Sustained high impression force over time
- Correction survival (survived as the winner of a correction chain)
- Impact on downstream judgment or action

**Recommended pattern: score-threshold + periodic review**

```
Promotion candidate when:
  retrieval_count > threshold_A
  AND verification_count > threshold_B
  AND last_contradicted_at is null or old
  AND impression_force > threshold_C
```

Periodic review then evaluates candidates in context — checking whether the cumulative evidence actually supports promotion, not just whether thresholds were met.

**Pattern options:**

| Pattern | Approach | Risk |
|---------|----------|------|
| Time-based | Promote after N days if unchallenged | Promotes untested memories |
| Score-threshold | Promote when cumulative significance crosses line | Better signal; needs score design |
| Review-triggered | Periodic evaluation with multiple signals | Strongest fit; more overhead |

---


## MemoryFragment — The Retrieval Form

When Imprensiva retrieves from Memoria, it receives `MemoryFragment` objects — a projection of `MemoryRecord` containing the fields needed for SC judgment. Implementers must not confuse the stored form (`MemoryRecord`) with the retrieved form (`MemoryFragment`).

```
MemoryFragment {
  memory_id
  content
  summary
  tier               // working | life_xp | wisdom
  impression_force   // significance score at time of write
  emotional_tags[]   // affect associated with this memory
  is_correction      // true if this record corrects a prior one
  supersedes_id      // linked correction target (if is_correction)
  confidence         // how well-verified is this record?
  created_at
  last_retrieved_at
  retrieval_score    // composite score from retrieval ranking
  degraded           // true if retrieved via fallback (lower-confidence method)
}
```

`MemoryFragment` is read-only. SC receives it and uses it for judgment; it cannot write to it directly. Mutations go through SC → `memory_write_intent` → Memoria write path.

`degraded = true` means this fragment was retrieved via a fallback method (e.g., keyword match rather than semantic similarity) — SC should treat it as advisory, not authoritative.

## Implementation Pattern

1. **Write path:** SC emits `memory_write_intent` and content → Memoria writes a MemoryRecord with assigned tier and metadata → if `is_correction`, update prior record's `superseded_by_id`
2. **Read path (Imprensiva):** Composite retrieval query → ranked results → provenance metadata attached → returned as `MemoryFragment[]` in ImpressionPacket
3. **Promotion path (Cor-triggered):** Periodic review identifies candidates → evaluation → tier updated on passing records
4. **Correction path (SC-triggered):** SC emits `correction_targets[]` → Memoria writes new record with `is_correction=true`, `supersedes_id` set → prior record updated to `status=superseded`

---

## Key Tradeoffs

| Decision | Conservative | Progressive |
|----------|-------------|-------------|
| Tier structure | Single flat store | Three-tier with explicit boundaries |
| Correction | Delete old | Preserve with lineage |
| Promotion | Age-based | Score-threshold + review |
| Retrieval | Recency only | Composite multi-signal |

---

## Starting Point

Minimum viable Memoria:

1. A record store with at minimum: `content`, `tier` (start with just working/wisdom), `impression_force`, `is_correction`, `supersedes_id`, `superseded_by_id`, `status`
2. A write function that accepts records from SC — does not accept direct writes from other layers
3. A retrieval function that returns ranked records with tier and freshness metadata
4. A rule that corrected records are marked `superseded`, not deleted

Start with two tiers if three is too complex initially. Start with simple retrieval if composite scoring is too early. The correction chain must exist from day one — retrofitting lineage preservation into an append-only or delete-on-correct store is painful and lossy.
