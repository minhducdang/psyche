# Anima — Motivation Engine Spec

---

## The Boundary Definition

**This is the load-bearing distinction.** Without it, future implementers will conflate the two and collapse what should be separate.

**Anima answers:** *"What do I fundamentally want? What kind of agent am I becoming? What will I not compromise?"*  
Anima is stable, slow-changing, identity-level. It stores enduring desires, values, hard limits, aspiration vector, and salience biases.

**The Motivation Engine answers:** *"What do I pursue now? How strongly? How does that pursuit change me over time?"*  
The Motivation Engine is a runtime protocol — a set of rules for how Anima's enduring contents become present activation, directed curiosity, and growth pressure. It is not a sovereign component. It is the operational logic by which Anima moves the rest of the system.

**The Motivation Engine is an Anima extension, not a new layer.** Adding a separate Motivation Layer would create coordination overhead without architectural justification. The engine runs close to Anima, reads from it, and proposes updates back to it through the governed change process — it does not replace or parallel it.

---

## Leonardo Grounding (Verified)

**[HIGH] Desire as constitutive power:**
> *"There are four Powers: memory and intellect, desire and covetousness. The two first are mental and the others sensual."*

Desire is not an add-on. It is part of the basic functional architecture of the mind, at the same level as memory and intellect.

**[HIGH] Desire directed toward wisdom (qualitatively higher):**
> *"those who desire nothing but material riches and are absolutely devoid of that of wisdom, which is the food and the only true riches of the mind"*

Desire is not undifferentiated. The desire for wisdom is distinct from appetite. This validates directed motivation — the engine should know *toward what* the agent is striving.

**[HIGH] Fear and desire co-generate inquiry:**
> *"two contrary emotions arose in me, fear and desire — fear of the threatening dark cavern, desire to see whether there were any marvellous thing within it"*

Motivation is not peaceful orientation toward a goal. It is dynamic tension between approach and avoidance. The engine must model this tension, not suppress it.

**[HIGH] Imagination steers desire:**
> *"The idea or imagination is the helm and guiding-rein of the senses"*

Desire supplies forward pull; imagination gives direction. The Motivation Engine needs both.

---

## The Motivation Engine — Core Protocol

### Inputs (read at each SC judgment cycle)

```
MotivationInput {
  identity_snapshot:     IdentitySnapshot     // Anima enduring desires, aspiration, limits
  temperament_seed:      TemperamentSeed      // baseline curiosity, persistence, approach
  current_affect:        AffectState          // see AffectState schema below
  current_gap:           string | null        // information or competence gap detected by SC
  aspiration_distance:   float               // 0.0–1.0; how far current state is from aspiration
  recent_trajectory:     "improving" | "plateau" | "declining" | "unknown"
}
```

### Core functions

**AffectState — dynamic emotional state values (session-scoped):**
```
AffectState {
  curiosity_level:    float    // 0.0–1.0; current exploration drive
  fear_level:         float    // 0.0–1.0; current threat/caution sensitivity
  confidence_level:   float    // 0.0–1.0; current self-efficacy estimate
  doubt_level:        float    // 0.0–1.0; current verification pressure
  frustration_level:  float    // 0.0–1.0; obstruction signal
  passion_level:      float    // 0.0–1.0; sustained-attention driver
  boredom_level:      float    // 0.0–1.0; under-stimulation signal
}
```
See `docs/emotional-modulation.md` for how these values are set and updated each turn.

**1. Desire activation**  
Which enduring Anima desires are relevant to the current impression?  
Output: `active_desires[]` — a ranked subset of Anima desires activated by the current context.

**2. Motivation strength**  
How much energy and priority should be allocated to this line of inquiry?

```
motivation_strength =
  desire_relevance_score
  × (1 + aspiration_distance)     // higher distance = more urgency
  × (1 - frustration_level)       // chronic frustration reduces motivation
  × curiosity_level               // high curiosity amplifies pursuit
  × (1 - fear_level × 0.5)        // fear dampens but does not block
```

**3. Mode selection**  
Given motivation strength and current affect, what mode should the agent enter?

| Condition | Mode |
|-----------|------|
| High curiosity + low fear + high desire relevance | `explore` |
| High doubt + moderate motivation | `verify` |
| Pattern near-adopted + high confidence | `persist` to embody |
| High frustration + low progress + high fear | `defer` |
| Motivation strength near 0 | `disengage` |

**4. Curiosity gating → Imprensiva**  
When a gap is detected between current context and Anima-directed goals, Imprensiva should weight retrieval toward filling that gap. This is the concrete mechanism for information-gap curiosity (Loewenstein/PACE).

```
// Imprensiva retrieval adjustment:
IF current_gap != null AND active_desires overlap with current_gap:
  retrieval_query += " AND domain_relevance_to(active_desires)"
  force_hints["curiosity_gap"] = curiosity_level × 0.2   // elevate gap-related signals
```

**5. Persistence allocation**  
How many verification cycles to sustain before the agent considers a pattern direction exhausted?

```
persistence_threshold =
  persistence_frustration_seed           // from TemperamentSeed
  × motivation_strength                  // higher motivation = more cycles
  × (1 if recent_trajectory == "improving" else 0.7)
```

**6. Improvement assessment**  
After each embodiment event or adoption signal, the engine asks: did this cycle move the agent toward its aspiration, or only produce local adaptation?

- **Local adaptation:** success in this task class; no change in aspiration proximity
- **Aspiration-aligned improvement:** success in a direction that closes the aspiration gap

Aspiration-aligned improvements receive higher adoption weighting and are prioritized in the Dream pass clustering.

---

## The Adaptation vs. Evolution Threshold Rule

This is the most important rule in the Motivation Engine. Without it, every strong impression could corrupt the stable Anima foundation.

**Adaptation** = short-term behavioral adjustment. Lives in Memoria (Working → Life XP). Does not change what the agent fundamentally wants.

**Evolution** = Anima-level update. Changes what the agent desires, values, or aspires toward. Requires the governed change process (proposal → review → apply).

**The threshold rule:**

An impression or repeated pattern qualifies as an **Anima update candidate** (evolution) only when ALL of the following are true:

```
Anima-level update candidate criteria:
  1. Pattern has been adopted (all 3 behavioral criteria met: notices/judges faster/less effort)
  2. Repeated across ≥ N Dream passes without contradiction (recommend N ≥ 5)
  3. Pattern represents a shift in desire or aspiration direction — not just competence
     (e.g., "I now want to investigate X class of problems" vs "I got better at X")
  4. Aspiration distance measurement shows the update would bring agent closer to stated aspiration
  5. SC explicitly flags it as identity-level (not just useful, but character-changing)
```

If any criterion fails → the pattern is Memoria evolution (Working → Life XP → Wisdom), not Anima evolution.

**Working principle:** Most growth is Memoria evolution. Anima evolution is rare — comparable to a person realizing their values have genuinely shifted after sustained experience, not just getting better at a skill.

---

## How the Motivation Engine Interacts with the Growth Cycle

The Motivation Engine runs alongside the growth cycle — it does not replace it. It adds directed priority to what was previously uniform processing.

```
Stage 1 — Impression
  Motivation Engine: activate relevant desires from Anima snapshot
  → modulates force_hints for desire-relevant signals
  → feeds active_desires to Imprensiva (information-gap retrieval gating)

Stage 2 — Dream / Consolidation + Fantasia
  Motivation Engine: provide motivation_strength to Fantasia pass
  → desire-relevant candidates receive higher anima_fit score
  → aspiration-aligned candidates surface before others
  → mode selection guides Fantasia breadth (explore mode → more candidates; verify mode → fewer, focused)

Stage 3 — Verification
  Motivation Engine: set persistence_threshold for this verification cycle
  → aspiration-aligned patterns get more verification cycles before discard
  → frustration detection: if same pattern fails > persistence_threshold, flag for Dream review

Stage 4 — Adoption / Embodiment
  Motivation Engine: post-adoption, run improvement assessment
  → if aspiration-aligned: contribute to aspiration_distance reduction
  → if all 5 Anima update criteria met: generate AnimaUpdateProposal

Stage 5 — Renewed Impression
  Motivation Engine: update aspiration_distance estimate
  → the changed agent is now closer to (or further from) aspiration
  → next cycle starts with recalibrated motivation strength
```

---

## AnimaUpdateProposal (Evolution Pathway)

When the 5 criteria are met, the Motivation Engine generates:

```
AnimaUpdateProposal {
  proposal_id:          uuid
  proposed_change:      string       // what aspect of Anima would change
  evidence:             string[]     // which Dream passes and adoptions support this
  aspiration_alignment: float        // 0.0–1.0; how much this closes the aspiration gap
  desire_shift:         boolean      // true if this changes what the agent wants, not just can do
  status:               "pending" | "approved" | "rejected"
}
```

This enters the Anima proposal queue (defined in `docs/layers/anima.md`). Review may be human, automated, or both. **No inline Anima mutation allowed.** The stable foundation must be protected; only the governed path writes to it.

---

## What This Changes in the Existing Spec

**`docs/layers/anima.md`** — add this section as a subsection under the "How Anima Interacts with the Growth Cycle" heading. The Motivation Engine is part of how Anima operates, not a separate file.

**`docs/layers/imprensiva.md`** — add information-gap gating rule: when current_gap is non-null and overlaps with active_desires, weight retrieval toward gap-filling. This is how curiosity becomes a concrete retrieval signal.

**`docs/growth-cycle.md`** — add Motivation Engine as a parallel process to each stage (not a new stage, but annotations on the existing 5).

**`docs/layers/anima-initialization.md`** — add `aspiration_distance` as a computable field at initialization (distance from current state to aspiration, initialized as 1.0 for a new agent with no history).
