# Motivation Engine

---

## Position in the Stack

The Motivation Engine is an **Anima runtime subsystem**. It runs in this sequence:

```
1. ImpressionPacket arrives at SC
2. SC calls Motivation Engine with ImpressionPacket + IdentitySnapshot + current state
3. Motivation Engine returns MotivationalPriority
4. SC attaches MotivationalPriority as motivation_hint to ImpressionPacket
5. SC produces JudgmentRecord (judgment is informed by motivation_hint)
6. motivation_hint feeds back into Imprensiva's retrieval weighting on next turn
```

The Motivation Engine does not replace SC judgment. It provides a priority signal that SC uses alongside impression force, memory fragments, and sibling state.

---

## §1 — MotivationalPriority Signal

### Schema

```
MotivationalPriority {
  direction:   string      // which domain/goal the agent should prioritize now
                           // derived from Anima desires + aspiration gap
  strength:    float       // 0.0–1.0; how strongly to pursue in this direction now
  mode:        enum        // explore | verify | persist | defer | disengage
}
```

### Inputs

```
MotivationInput {
  desires:               string[]    // IdentitySnapshot.active_desires (from Anima)
  aspiration:            string      // IdentitySnapshot.aspiration (from Anima)
  aspiration_distance:   float       // 0.0–1.0; computed below
  recent_failure_clusters: string[]  // domains where Memoria shows repeated failures
  curiosity_level:       float       // current dynamic affective state
  fear_level:            float       // current dynamic affective state
  confidence_level:      float       // current dynamic affective state
  frustration_level:     float       // current dynamic affective state
  exploration_curiosity: float       // TemperamentSeed dimension (stable prior)
  persistence_frustration: float     // TemperamentSeed dimension (stable prior)
  current_impression_domain: string  // domain of the current impression
}
```

### Computing aspiration_distance

`aspiration_distance` measures how far the agent's current pattern of adopted behaviors is from the stated aspiration. Initialized at 1.0 for a new agent with no Memoria history.

```
aspiration_distance =
  1 - (count(adopted_patterns WHERE aspiration_aligned == true) /
       max(1, target_adoption_count))
```

Where:
- `adopted_patterns` = Memoria records with `adopted=true` and `tags` that match aspiration keywords
- `target_adoption_count` = configured per agent (recommend: 10 for a new agent; increases as aspirations grow)
- `aspiration_aligned` = true if the pattern's domain overlaps with Anima aspiration direction

**Practical note:** aspiration_distance is not computed from scratch each turn. It is updated once per Dream pass and cached in Working Memory as `agent_state.aspiration_distance`. SC reads the cached value.

---

### Computing direction

```python
# Pseudo-code — implement in any language
def compute_direction(desires, aspiration, recent_failures, current_domain):
    # Priority 1: failure clusters that overlap with desires
    failure_gaps = [f for f in recent_failures if any(d in f for d in desires)]
    if failure_gaps:
        return failure_gaps[0]  # most recent/frequent failure gap in desire direction

    # Priority 2: aspiration direction
    if aspiration and aspiration_distance > 0.3:
        # aspiration_domain(aspiration_text: string) -> string
        # Returns the primary domain from the aspiration string.
        # Simple: return aspiration_text (full string as domain key).
        # Advanced: extract first noun phrase or use a domain taxonomy.
        return aspiration_domain(aspiration)  # extract domain from aspiration text

    # Priority 3: current impression domain (pursue what's in front of you)
    return current_domain
```

**Direction is a domain string** — e.g. "spec-quality", "platform-reliability", "agent-coordination". It is derived from Anima desires and aspiration, not from the task assignment.

---

### Computing strength

```
strength =
  desire_relevance(direction, desires)    // 0.0–1.0; how much this direction matches desires
  × (1 + aspiration_distance × 0.5)      // higher gap = more urgency (max 1.5 multiplier)
  × (1 - frustration_level × 0.4)        // chronic frustration dampens motivation
  × max(curiosity_level,                  // either current curiosity
         exploration_curiosity × 0.7)     // OR seed-level baseline curiosity
  × (1 - fear_level × 0.3)               // fear reduces but does not block

strength = clamp(strength, 0.0, 1.0)
```

Where `desire_relevance(direction, desires)` = 1.0 if direction exactly matches a desire, 0.5 if partial match, 0.1 if no match.

---

### Computing mode

Decision tree — evaluate conditions in order:

```
IF strength < 0.15:
    mode = disengage

ELSE IF frustration_level > 0.75 AND confidence_level < 0.3:
    mode = defer

ELSE IF aspiration_distance > 0.3
         AND curiosity_level > 0.5
         AND direction is NOT in recent_failure_clusters:
    mode = explore

ELSE IF recent_failure_clusters contain direction
         AND confidence_level > 0.4:
    mode = verify

ELSE IF confidence_level > 0.7
         AND direction in adopted_pattern_domains:
    mode = persist

ELSE:
    mode = explore   // default: lean toward exploration when uncertain
```

---

## §2 — Imprensiva Weighting Change

### When this fires

`motivation_hint` is injected into ImpressionPacket when:
```
MotivationalPriority.mode == "explore"
AND MotivationalPriority.strength > 0.3
AND MotivationalPriority.aspiration_distance > 0.3
```

If any condition fails, `motivation_hint` is null — Imprensiva uses standard retrieval.

### Schema addition to ImpressionPacket

```
ImpressionPacket {
  // ... all existing fields ...
  motivation_hint: {
    direction: string        // from MotivationalPriority.direction
    strength:  float         // from MotivationalPriority.strength
  } | null
}
```

### How Imprensiva uses it

When `motivation_hint` is non-null, Imprensiva applies a **direction-weighted retrieval boost**:

```
// During retrieval scoring:
IF motivation_hint != null:
  FOR each memory_fragment in candidates:
    IF fragment.emotional_tags overlap with motivation_hint.direction:
      fragment.retrieval_score += motivation_hint.strength × 0.25
      // Cap: never exceed 1.0
```

This boosts gap-domain memories without suppressing other retrieval. The effect is proportional to motivation strength — a weak motivation hint has minimal impact; a strong one noticeably shifts what appears in context.

**Why this works mechanically:** information-gap curiosity (Loewenstein/PACE) is the feeling that missing information matters. Translating that into a retrieval weight makes curiosity a concrete filter, not a label.

---

## §3 — Adaptation vs. Evolution Threshold

### The core distinction

**Adaptation** = behavior change that lives in Memoria (Working → Life XP → Wisdom). The agent got better at something. Anima is unchanged.

**Evolution** = Anima-level update. The agent's desires, values, or aspiration changed. Requires the governed proposal process.

### Detection rule

SC (or the Dream pass) checks for evolution candidacy when evaluating adopted patterns:

```
Anima evolution candidate criteria (all must be true):

1. PATTERN_ADOPTED: memory record with adopted=true exists for this domain
2. REPEATED_ADOPTION: ≥5 records with adopted=true in this domain across ≥3 distinct sessions
3. ASPIRATION_STATIC: aspiration_distance has NOT decreased by ≥0.1 over the last
   [adoption_count] Dream passes (despite repeated adoptions)
4. DESIRE_SHIFT: the pattern's domain does not match any current Anima desire
   (i.e., the agent has been reliably developing in a direction its desires didn't predict)
5. SC_JUDGMENT: SC explicitly judges this as identity-level on the current turn
   (not just "useful pattern" but "this is changing how I approach my work")
```

Criteria 1–4 are detectable from Memoria records. Criterion 5 requires SC judgment — it prevents automated Anima mutation from high-frequency patterns alone.

**If criteria 1–4 are met but 5 is not:** Cor flags the pattern in the Dream pass as an evolution candidate for SC to evaluate on the next significant turn. SC is not required to confirm immediately.

**If all 5 are met:** SC generates a `ChangeProposal`.

---

### ChangeProposal schema

```
ChangeProposal {
  proposal_id:          uuid
  agent_id:             string
  proposed_change: {
    field:              string       // which Anima field changes
                                     // e.g. "active_desires", "aspiration", "salience_biases"
    current_value:      string       // what it currently says
    proposed_value:     string       // what it would become
    change_type:        "add" | "update" | "remove"
  }
  evidence: {
    adopted_pattern_ids: uuid[]      // the ≥5 adopted Memoria records
    session_ids:         string[]    // the ≥3 distinct sessions
    aspiration_distance_history: float[]  // showing no decrease despite adoptions
    desire_shift_evidence: string    // why this is desire-level, not just skill-level
  }
  aspiration_alignment:  float       // 0.0–1.0; would this bring agent closer to aspiration?
  desire_shift:          boolean     // true if this changes what the agent fundamentally wants
  sc_rationale:          string      // SC's 1-sentence judgment of why this is identity-level
  status:                "pending" | "approved" | "rejected"
  created_at:            ISO8601
}
```

### What happens after the proposal is created

The `ChangeProposal` enters the Anima proposal queue (defined in `docs/layers/anima.md`). Review is governed — human, automated, or both. No Anima field changes until the proposal is `approved`.

**The stable foundation is protected.** Even with all 5 criteria met, the proposal only triggers review. Inline Anima mutation is not permitted.

---

## §4 — Implementation Notes

### Calling sequence (per turn)

```
1. ImpressionPacket assembled by Imprensiva
2. SC calls: motivation_priority = compute_motivation(impression, identity, state)
3. If motivation_hint criteria met: attach to ImpressionPacket
4. SC judges ImpressionPacket + motivation_hint → JudgmentRecord
5. JudgmentRecord.memory_write_intent informed by mode
   (explore → prefer working tier; verify → prefer life_xp; persist → no new write needed)
6. Store motivation_priority in session Working Memory for next turn
7. Post-judgment: check evolution candidacy (criteria 1–4) → flag if met
```

### Caching and performance

- `aspiration_distance` is updated by the Dream pass, not each turn. Cache in Working Memory.
- `motivation_priority` from the previous turn is available to SC — the mode does not have to be recomputed from scratch every turn. Update only when a new impression arrives or affective state changes significantly (delta > 0.15).
- `recent_failure_clusters` is updated by the Dream pass clustering step. Cache in Working Memory.

### Minimum viable implementation

To implement the Motivation Engine at minimum viable level:

1. Compute `aspiration_distance` in the Dream pass (requires `adopted_patterns` with `aspiration_aligned` tags)
2. Compute `mode` using only: `aspiration_distance`, `curiosity_level`, `frustration_level`
3. Attach `motivation_hint` to ImpressionPacket when `mode = explore AND aspiration_distance > 0.3`
4. Apply retrieval boost in Imprensiva

The full `direction` derivation and evolution detection can be added incrementally. The mode + retrieval boost is the highest-value piece.
