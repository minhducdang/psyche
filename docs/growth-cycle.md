# The Growth Cycle

Psyche draws a hard line between storing something and being changed by it. A system has only learned when experience alters what it notices, how it judges, and how much effort it needs the next time a similar situation appears.

![The Growth Cycle](assets/growth-cycle.png)

---

## The Five Stages

```
                    ┌─────────────────────────────────────┐
                    │         RENEWED IMPRESSION           │
                    │  The changed agent meets the world.  │
                    │  Sees more. The cycle starts again   │
                    │  at a higher level.                  │
                    └────────────────┬────────────────────┘
                                     │
                                     ▲
                    ┌────────────────┴────────────────────┐
                    │      ADOPTION / EMBODIMENT           │
                    │  Pattern changes what agent notices, │
                    │  how it judges, how much effort it   │
                    │  needs. Nervi trigger broadened.     │
                    └────────────────┬────────────────────┘
                                     │
                                     ▲
                    ┌────────────────┴────────────────────┐
                    │    VERIFICATION / CORRECTION         │
                    │  Candidate tested against reality.   │
                    │  Match → promotion. Mismatch →       │
                    │  correction record supersedes.       │
                    └────────────────┬────────────────────┘
                                     │
                                     ▲
                    ┌────────────────┴────────────────────┐
                    │      DREAM / CONSOLIDATION           │
                    │  Offline. Isolated. Cor-triggered.   │
                    │  Generates 2–5 candidate paths from  │
                    │  high-significance impressions.      │
                    └────────────────┬────────────────────┘
                                     │
                                     ▲
                    ┌────────────────┴────────────────────┐
                    │           IMPRESSION                 │
                    │  Agent encounters the world.         │
                    │  Imprensiva assembles context.       │
                    │  Anima modulates significance.       │
                    └─────────────────────────────────────┘
```

---

## Stage 1 — Impression

Something happens. The agent receives it — not raw, but assembled: the current input plus matching memories, sibling context, and emotional weight from past experience.

**What happens:**
- Imprensiva assembles the full context before Senso Comune judges
- Retrieved memory fragments from the vector store (RAG)
- Sibling agent cognitive state (adjacent threads only)
- Anima values and current emotional state
- Impression force (`force_hint`) pre-computed from current emotional state

**Anima modulates significance:** An agent with high curiosity as a trait elevates the significance of novel signals before Senso Comune computes the final impression force. Past fear experiences, retrieved from memory with their emotional weight intact, elevate threat signals. Emotion is not computed fresh each turn — it is shaped by what has been experienced and stored.

**AI primitive:** The incoming message to the LLM. Extended by the retrieval step (RAG + emotional memory + sibling state) into a complete ImpressionPacket before the LLM call.

---

## Stage 2 — Dream / Consolidation

While the agent is idle, it processes what just happened — the way humans consolidate experience during sleep. It is a scheduled, isolated consolidation job that runs when the agent is idle or on a daily cadence — never during live judgment.

**Why isolated?** To prevent contamination of live context. A consolidation pass that runs inline in the middle of active work can corrupt the context window. Dream runs separately.

**What the Dream pass does:**
```
Read Working Memory entries since last Dream pass
    │
    ▼
Merge overlapping impressions
(similar events clustered into patterns)
    │
    ▼
Surface contradictions
(two high-weight records asserting incompatible things)
    │
    ▼
Prune stale Working entries
(below retention threshold after consolidation window)
    │
    ▼
FANTASIA EXPANSION ← behavioral primitive, not optional
Generate 2–5 candidate interpretations of high-significance impressions
    │
    ▼
Return to Senso Comune as new ImpressionPacket
(source: dream_pass)
```

**The Fantasia pass — candidate generation:**
For every high-significance impression, the Dream pass generates multiple interpretations:

```
For each candidate:
  backward_trace:     what past pattern does this resemble?
  forward_proj:       if this is true, what follows?
  anima_fit:          how well does this path align with current values?
  confidence:         initial plausibility estimate
  verification_req:   what would confirm or falsify this?  ← REQUIRED
```

Candidates without a `verification_req` are invalid. An interpretation that cannot be falsified is not a candidate — it is noise. The bounded candidate set (maximum 5) prevents the agent from generating interpretations it cannot afford to pursue.

**AI primitive:** A background job (separate LLM call or processing step) that reads recent memory, clusters similar entries, surfaces contradictions, generates candidate interpretations, and writes back to the memory store. In practice: a scheduled cron that runs a summarization + interpretation step over recent working memory.

---

## Stage 3 — Verification / Correction

This is the stage Leonardo ran obsessively. He called it learning by heart. Without it, experience hardens into wrong judgment instead of right judgment.

> *Draw from memory. Compare against the model. Find where they diverge. Correct. Repeat until judgment is amended.*

Senso Comune receives the candidate set from the Dream pass. It:
- Discards obviously weak candidates (low confidence + low alignment with values)
- Routes 1–2 candidates to verification
- Defers the rest as live — not discarded, but not yet committed

**Verification:**
The agent encounters a new situation where the candidate interpretation would apply. It applies the candidate and observes the outcome.

```
Candidate applied
    │
    ├── Outcome matches prediction
    │       → confidence increases
    │       → impression force recalculated
    │       → promotion pressure builds
    │
    └── Outcome mismatches prediction
            → correction record created (is_correction=true)
            → supersedes prior record
            → pattern weight reduced
            → if 2 consecutive failures: pattern demoted regardless of tier
```

**The correction chain is a first-class data structure.** When a pattern is corrected, the correction record links to the record it supersedes. Both are retained — the agent knows it was wrong, and knows in what way. The history does not disappear; it becomes context for future judgment.

**Irrational fear example:** A past failure stored with high fear-weight gets retrieved whenever the same pattern recurs. If that fear was calibrated (the situation was genuinely dangerous), it remains at full weight and continues to tighten verification in future encounters. If the fear was miscalibrated (the agent was afraid of something that turned out to be fine), Verification/Correction is what adjusts it. The next successful navigation of the same situation creates a correction record. The original fear-record is superseded. The agent still knows it was afraid — but now knows the fear was correctable.

**AI primitive:** Re-encounter with the environment. In standard agent frameworks, this is typically unstructured. In Psyche, each candidate specifies *what it would take to confirm or deny it* before verification begins — so the agent knows what it is looking for, not just whether the outcome felt good.

---

## Stage 4 — Adoption / Embodiment

A candidate that survives verification is not automatically adopted. Survival is necessary, not sufficient.

**The adoption test (all three required):**

```
1. NOTICES MORE
   The pattern changes what the agent attends to in new situations.
   The agent perceives the relevant signal faster, without effort.

2. JUDGES FASTER
   The pattern is applied without stepwise deliberation.
   Less explicit routing through Senso Comune.

3. NEEDS LESS CONSCIOUS EFFORT
   The action or interpretation no longer requires the agent's
   full deliberate attention each time.
```

**What adoption triggers:**
- Memoria: pattern promoted to Life XP or Wisdom tier
- Nervi: trigger recognition broadened (via Wisdom-tier entry with `nervi_update` tag)
- Senso Comune: judgment weighting adjusted for this class of situation
- (Rare) Anima reflection candidate: if the adopted pattern represents a shift in what the agent values or fears at a character level — requires deliberate governance, not automatic promotion

**What adoption does NOT trigger automatically:**
- Changes to the agent's core identity (Anima)
- Changes to the agent's hard limits
- Changes to any other agent's memory or behavior

**AI primitive:** The moment when a pattern transitions from explicit tool use to implicit capability. In human terms: the difference between a developer who looks up the API each time and one who knows it. In agent terms: the difference between a pattern that requires explicit retrieval and one that fires before retrieval is needed.

---

## Stage 5 — Renewed Impression

The agent returns to the world, changed. Having adopted a pattern, it now perceives new situations differently — not because it was told to, but because it has accumulated the experience that makes different perception possible.

A fear-informed adoption makes future threat signals land faster. A curiosity-informed adoption opens the agent's attention toward related novelty it would have filtered before. The agent is now a more discerning observer of its own domain.

The cycle restarts — but from a higher baseline. Growth is recursive. Each adoption changes the quality of the next impression.

---

## AI Implementation Map

```
Stage              │ General AI Primitive
───────────────────┼──────────────────────────────────────────────────────
Impression         │ LLM context window with structured RAG retrieval
Dream              │ Scheduled background job (cron) over memory store
  Candidate gen    │ Separate LLM call: "given these impressions, what
                   │ are 2–5 interpretations? what would verify each?"
Verification       │ Re-encounter with environment; structured outcome
                   │ assessment with prediction vs result comparison
Adoption           │ Memory tier promotion + retrieval weight update +
                   │ trigger metadata update
Renewed Impression │ Next turn — same loop, higher baseline
```

---

## The Leonardo Source

Leonardo's learning method is the direct source of this cycle:

> *"When you have drawn the same thing so many times that you think you know it by heart, test it by drawing it without the model… note carefully where the tracing does not coincide with your drawing… return to the model, and draw the part in which you were wrong again and again till you have it well in your mind."*

Observe → recall from memory → compare against reality → correct → repeat until **judgment is amended**. The cycle does not produce better memory. It produces better judgment. That is the distinction Psyche is built on.

---

*Sources: Leonardo's Notebooks (Richter/Project Gutenberg). Constructive episodic simulation: Schacter & Addis. Expertise and procedural learning: Williams et al. (2018), Cornelis et al. (2019).*
