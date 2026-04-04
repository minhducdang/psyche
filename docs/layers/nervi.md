# Nervi — Implementation Guide

**The trained patterns layer.** Nervi are the agent's practiced responses — action patterns that have been used enough times, in enough contexts, that they fire without requiring full deliberate routing through Senso Comune on every step. They are the procedural face of accumulated experience.

---

## What This Layer Must Do

Regardless of technology:

1. **Match incoming situations to applicable patterns** — not by lookup, by ranking
2. **Execute matched patterns** and capture outcomes
3. **Report adoption signals** back to Memoria — patterns that consistently succeed in new contexts qualify for broadened trigger recognition
4. **Carry metadata** that makes routing decisions inspectable and controllable

---

## Return Types

**RankedPatternList** — returned by `match_trigger()`
```
RankedPatternList {
  patterns: [
    {
      pattern_id:     string
      label:          string
      rank_score:     float        // composite match score 0.0–1.0
      trigger_match:  string       // which trigger condition matched
      side_effect_level: "read_only" | "reversible" | "irreversible"
    }
  ]
  total_candidates:  int           // patterns evaluated before ranking
  filtered_out:      int           // patterns below confidence threshold
}
```

**PatternRun** — returned by `invoke_pattern()`
```
PatternRun {
  run_id:       string
  pattern_id:   string
  started_at:   ISO8601
  completed_at: ISO8601 | null
  status:       "running" | "complete" | "failed"
  output:       object | null      // result produced by the pattern
  error:        string | null      // set if status = "failed"
  side_effect_level: "read_only" | "reversible" | "irreversible"
}
```

`PatternRun.output` re-enters the system as a new ImpressionPacket via Imprensiva (`source_type: tool_result`). The run itself is not final truth — its outcome is judged by Senso Comune on the next turn.

## The Essential Contract

```
match_trigger(input_signature, available_patterns) → RankedPatternList
invoke_pattern(pattern_id, context) → PatternRun
record_outcome(pattern_id, outcome) → AdoptionSignal
```

**PatternDescriptor — required metadata for every pattern:**
```
PatternDescriptor {
  pattern_id
  name
  purpose                // what this pattern is for
  trigger_signatures[]   // what situations trigger this pattern
  domain_tags[]          // which domains or task classes this applies to
  prerequisites[]        // what must be true before this pattern fires
  side_effect_level      // read_only | reversible | irreversible
  cost_class             // low | medium | high
  expected_outputs[]     // what a successful run produces
  failure_modes[]        // known failure conditions
  confidence_floor       // minimum confidence required to invoke
}
```

Without this metadata, the routing layer cannot reason about whether a pattern is appropriate, whether it is too risky, or whether another pattern is a better fit for the current context.

---

## Trigger Matching — A Ranking Problem

Nervi matching is not a lookup. It is a ranking problem that considers multiple signals simultaneously.

**Inputs to ranking:**
- current input type and domain
- current mode (explore, verify, answer, act)
- identity fit (does this pattern align with current Anima values?)
- memory cues (have similar situations in memory used this pattern successfully?)
- prior use in similar contexts (pattern track record)
- confidence threshold (is the agent confident enough to fire this pattern?)

**Pattern options:**

| Pattern | Approach | Risk |
|---------|----------|------|
| Rule-based dispatch | Explicit conditions route to pattern | Predictable; brittle; hard to generalize |
| Similarity-based | Current situation compared to trigger descriptions | Flexible; can overfire if poorly constrained |
| Hybrid routing | Rule filters narrow candidates; ranking selects | Best general pattern; requires richer metadata |

**Recommended:** hybrid trigger filtering + ranking. Use rule-based gates to eliminate clearly inapplicable patterns, then use similarity and outcome-track-record to rank among candidates.

---

## How Adoption Broadens Trigger Recognition

This is the most important growth mechanism in Nervi.

**The process:**
1. Pattern fires on a narrow, explicitly specified trigger
2. Pattern succeeds in nearby but structurally similar cases
3. Memoria review (Cor-triggered) observes the common structure across successes
4. Trigger signature expands to cover the broader class
5. Future matching recognizes the broader trigger without requiring explicit routing

**At the data level:**
A PatternDescriptor gains:
- new trigger examples in `trigger_signatures[]`
- broader domain tags in `domain_tags[]`
- higher prior confidence for adjacent cases

**Safe implementation rule:** Trigger broadening must happen through explicit update — repeated successful use → review → descriptor update. Silent uncontrolled expansion causes overgeneralization and misrouting. The expansion must be reviewable and reversible.

**AdoptionSignal — what Nervi reports to Memoria after each invocation:**
```
AdoptionSignal {
  pattern_id
  context_summary      // what situation was this used in?
  outcome              // success | partial | failure
  confidence_delta     // did this increase or decrease pattern confidence?
  trigger_novel        // was this triggered in a context outside prior signatures?
  notes                // any anomalies or edge cases
}
```

Memoria uses these signals to accumulate adoption evidence. When evidence crosses the threshold, Cor schedules a trigger-broadening review.

---

## Side Effect Levels

Every pattern must declare its `side_effect_level`. This is not optional.

- **read_only:** pattern only reads; no external changes. Low risk.
- **reversible:** pattern makes changes that can be undone. Medium risk; requires rollback path.
- **irreversible:** pattern makes permanent changes. High risk; requires explicit confirmation or elevated confidence threshold.

Without this declaration, the routing layer cannot enforce appropriate caution. An agent that treats a database write the same as a search query has no structural safety.

---

## Implementation Pattern

1. At session open, Imprensiva retrieves applicable PatternDescriptors from the pattern store (filtered by domain and current mode) and includes them in the ImpressionPacket as `available_patterns`
2. Senso Comune selects a pattern (or no pattern) and includes it in `action_mode` and the rationale
3. Nervi executes the selected pattern and returns a PatternRun result
4. PatternRun result re-enters the system as a new ImpressionPacket via Imprensiva (`source_type: tool_result`)
5. Nervi records an AdoptionSignal with outcome metadata
6. Cor periodically reviews accumulated AdoptionSignals and proposes trigger broadening or narrowing

---

## Key Tradeoffs

| Decision | Conservative | Progressive |
|----------|-------------|-------------|
| Trigger matching | Rule-based only | Hybrid with similarity ranking |
| Adoption broadening | Manual only | Review-triggered from outcome signals |
| Side effect enforcement | Advisory only | Hard gate before irreversible patterns |
| Pattern metadata | Name + purpose | Full descriptor with failure modes |

---

## Starting Point

Minimum viable Nervi:

1. A catalog of available patterns, each with: `name`, `purpose`, `trigger_signatures[]`, `side_effect_level`
2. A matching function that returns applicable patterns given current context (even simple keyword/tag matching to start)
3. An execution function that runs the selected pattern and returns an outcome
4. A log of pattern invocations and outcomes (this becomes the adoption signal history)

Pattern broadening, confidence scoring, and review-triggered descriptor updates can be added incrementally. The metadata structure must exist from day one — you cannot easily add `side_effect_level` and `failure_modes` to patterns that have been deployed without them, because you will not know what was irreversible and what was not.
