# Senso Comune — Implementation Guide

**The judgment layer.** Every impression the agent receives passes through Senso Comune. It decides what just happened, how significant it is, what should follow, and what — if anything — should be remembered.

---

## What This Layer Must Do

Regardless of technology:

1. **Receive a complete assembled packet** — not raw input, not direct store access
2. **Assess significance** — produce an explicit impression force score, not a binary important/not-important judgment
3. **Decide action mode** — explicitly declare whether the system should respond, verify, act, defer, or explore
4. **Separate output from memory** — a useful answer is not the same thing as a memory-worthy lesson; these are independent decisions
5. **Mark corrections** — if the current situation contradicts or supersedes a prior judgment, flag it explicitly

---

## The Essential Contract

```
judge(ImpressionPacket) → JudgmentRecord
```

**JudgmentRecord:**
```
JudgmentRecord {
  output                  // the agent's response or action
  action_mode             // respond | verify | act | defer | explore
  impression_force        // float 0.0–1.0; significance of this impression
  memory_write_intent     // none | working | life_xp | wisdom_candidate
  verification_plan       // what to test, if action_mode = verify
  candidate_paths[]       // parallel interpretations held for comparison
  correction_targets[]    // prior records this judgment supersedes or corrects
  rationale_summary       // why this judgment was reached
}
```

**Why each field exists:**
- `action_mode`: prevents downstream layers from inferring intent from prose
- `impression_force`: tells MEMORIA what promotion pressure to apply
- `memory_write_intent`: MEMORIA applies storage mechanics; SC decides significance only. The value `wisdom_candidate` maps to the `wisdom` tier in Memoria — it signals a candidate for promotion review, not an immediate Wisdom write. Memoria's promotion cadence determines when the record actually reaches `wisdom` tier.
- `correction_targets[]`: correction is a first-class signal, not a side effect
- `candidate_paths[]`: parallel interpretation is a feature, not an edge case

---


### Partial Output Handling

If the reasoning layer returns a JudgmentRecord with missing required fields, the system must not treat it as a complete judgment. Required fields are: `output`, `action_mode`, `impression_force`, `memory_write_intent`. If any required field is absent:

- Do not write to Memoria
- Do not execute an action via Nervi
- Set `action_mode = defer` and surface a retrieval/parsing error to the calling session
- Log the partial record with a `parse_failed=true` flag for debugging — log as a partial JudgmentRecord stub with this additional boolean field; do not store in Memoria

Optional fields (`correction_targets`, `candidate_paths`, `verification_plan`) may be absent without triggering this rule — their absence means "none applicable."

## Impression Force — Composite Score

*Do not reduce this to a single signal.* "Retrieval relevance" without decomposition becomes a black box that nobody can tune or debug.

**Inputs:**
```
impression_force =
  w1 * novelty           // how different is this from recent memory?
  w2 * salience          // emotional or motivational weight
  w3 * stakes            // consequences if wrong or missed
  w4 * contradiction     // pressure from conflict with stored patterns
  w5 * repetition        // is this a recurring pattern?
  w6 * identity_fit      // alignment or conflict with current Anima values
```

Weights are implementation-specific. The decomposition is not. Without knowing which component drove a high impression-force score, you cannot tune the system, debug anomalous behavior, or explain why the agent treated one encounter as significant and another as routine.


**Suggested starting weights (equal-weight baseline):**
```
w1 = w2 = w3 = w4 = w5 = w6 = 0.167   // all dimensions equal; sum = 1.0
```
Equal weights are a reasonable cold start. In practice, `stakes` and `contradiction` tend to deserve higher weight for most applications; `repetition` and `identity_fit` tend to matter more for long-running agents. Calibrate from observed behavior, not upfront assumption.

**Why weights are implementation-specific:** the right calibration depends on your domain. A research agent needs high `novelty` weight; a safety-critical agent needs high `contradiction` and `stakes` weight. Prescribing universal values would make the framework brittle. Start equal, observe, adjust.

**Pattern options:**

| Pattern | Approach | When to use |
|---------|----------|-------------|
| Rules-based | Explicit weights, threshold boundaries | Starting out; inspectable; brittle at edges |
| Rules + model-assisted | Model proposes significance; rules normalize | Best general pattern; balance of nuance and control |
| Learned calibration | System adjusts weights from outcomes | After significant operational data; risk of silent drift |

**Recommended:** rules + bounded model-assisted scoring. Use explicit rules to prevent extreme values; let the model contribute to nuance within those bounds.

---

## Separating Output from Memory

**Pattern: intent, not direct write.**

Senso Comune emits `memory_write_intent` and content candidates. MEMORIA applies persistence mechanics. SC never writes directly to the memory store.

This separation matters because:
- a helpful answer may not be a significant lesson
- a significant lesson may not need to appear in output at all
- correction of a prior belief may happen silently, without a visible response

If SC writes directly to memory, this separation collapses and you lose the ability to tune significance independently of response quality.

---

## Implementation Pattern

Senso Comune is most naturally implemented as the LLM call itself — but structured. The key constraint is that it receives a complete `ImpressionPacket` (assembled by Imprensiva) and produces a structured `JudgmentRecord` (consumed by MEMORIA and NERVI), not freeform prose.

**Minimal implementation structure:**
1. System context carries identity snapshot (from Anima)
2. Conversation/context window carries the ImpressionPacket
3. Output is structured — either natively (function calling, structured output mode) or parsed
4. JudgmentRecord fields are extracted and routed to appropriate layers

---

## Key Tradeoffs

| Decision | Conservative | Progressive |
|----------|-------------|-------------|
| Impression force | Binary threshold only | Full composite score |
| Action mode | Inferred from output | Explicitly declared |
| Memory write | SC writes directly | SC declares intent; MEMORIA writes |
| Candidate paths | Single interpretation | Parallel held interpretations |

---

## Starting Point

Minimum viable Senso Comune:

1. Structured output that includes: a response, an `action_mode` (even if only `respond` or `defer`), and a rough `impression_force` (even if 0/1 at first)
2. A rule that SC does not access the memory store directly — it proposes writes, Memoria executes them
3. A `correction_flag` field so contradictions can be marked explicitly even if no full correction chain exists yet

You can add composite impression force scoring, parallel candidate paths, and full correction-chain awareness incrementally. What you cannot easily add later is the architectural separation between judgment and persistence — start with that boundary in place.
