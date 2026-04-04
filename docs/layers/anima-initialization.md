# Anima Initialization Spec

**Status:** SPEC v1.0  
**Research basis:** `../research/INNATE-CHARACTER-RESEARCH.md` (2026-04-04), `../research/IMPL-RESEARCH.md` (2026-04-03)  
**King APPROVED:** 2026-04-04

---

## The Formula

```
Anima at initialization =
  TemperamentSeed
  + RoleOverlay
  + EmptyExperienceHistory
```

**TemperamentSeed:** baseline style parameters that shape how the agent approaches the world before experience accumulates.  
**RoleOverlay:** mission, purpose, hard limits, and domain orientation — what the agent is for.  
**EmptyExperienceHistory:** no learned autobiographical history at initialization. History must be earned.

**Seeded ≠ fixed.** The seed creates initial bias — exploration threshold, caution weighting, persistence baseline — but experience history modifies these values over time through the growth cycle. Implementers must not treat seed values as constants.

---

## The Six Temperament Dimensions

These are the initialization fields in the Anima schema. They describe *style*, not *purpose*. Two agents with the same role may have different temperament seeds — a cautious researcher and a bold researcher are still both researchers.

```
TemperamentSeed {
  exploration_curiosity:    float    // 0.0–1.0; tendency to approach novelty and ambiguity
  threat_sensitivity:       float    // 0.0–1.0; tendency to treat uncertainty as danger vs. challenge
  reactivity_intensity:     float    // 0.0–1.0; how strongly signals alter salience and urgency
  persistence_frustration:  float    // 0.0–1.0; sustained effort before disengagement or redirection
  approach_withdrawal:      float    // 0.0–1.0; readiness to engage vs. hold back in uncertain situations
  regulation_baseline:      float    // 0.0–1.0; effectiveness of balancing competing impulses before judgment
}
```

**Why six, not more:** too few dimensions flatten style into a label ("cautious" or "bold"). Too many introduce false precision and implementation burden. Six aligns with contemporary temperament science (Rothbart/Bates: negative affectivity, surgency/extraversion, effortful control — decomposed here into more architecturally usable subcomponents).

**Default values:** An agent initialized with all dimensions at 0.5 is the neutral starting point. Seeds above 0.5 represent an innate bias toward that dimension; below 0.5, away from it.

**Why floats, not categories:** categories (sanguine/melancholic/etc.) are rigid and do not support the gradual modification that experience history produces. Floats allow the growth cycle to apply small adjustments as patterns accumulate.

---

## The Role Overlay

Role is additive, not substitutive. A King-seeded Anima still has its temperament — the role layer shapes *expression*, not the underlying orientation.

```
RoleOverlay {
  mission:       string      // what this agent is for, in one sentence
  domain:        string      // the area of work it operates in
  hard_limits:   string[]    // what it will not do regardless of instruction or outcome
  aspiration:    string      // the longer-horizon goal or direction
}
```

**Why role is separate from temperament:** A cautious agent assigned to a research role will approach research cautiously. A curious agent assigned to the same role will approach it differently. Role defines the domain; temperament defines the style within it. Collapsing them prevents the framework from distinguishing two agents that are meant to be different.

**Cross-role agents:** Agents that change roles or carry cross-role context retain their TemperamentSeed when their RoleOverlay changes. Temperament is the persistent substrate; role is the current application layer.

---

## How Experience Modifies Seed Values

**Mechanism:** The growth cycle (Impression → Dream → Verification → Adoption) produces modifications to temperament dimensions as patterns accumulate.

**Direction of modification:**
- Repeated successful exploration under uncertainty → `exploration_curiosity` increases slightly
- Repeated threat-triggered failure → `threat_sensitivity` increases
- Repeated verification that a feared outcome did not occur → `threat_sensitivity` decreases (correction chain applied)
- Repeated persistence payoff → `persistence_frustration` increases

**Rate of modification:** slow. Temperament dimensions change slower than Memoria tier promotion. A single encounter cannot shift a seed value. The modification signal must accumulate across Dream passes before a seed value adjusts.

**Implementation pattern:**
```
Seed modification trigger:
  IF a temperament dimension's practical effect has been consistently
  verified across N Dream passes (N = implementation-defined, recommend ≥5)
  AND the cumulative adjustment direction is consistent
  THEN apply a bounded adjustment (recommend ±0.05 per cycle, capped at 0.2 from seed)
```

**Cap rule:** Experience can move a seed value up to ±0.2 from its initialization value without a governed identity reflection. Beyond that, the shift is large enough to constitute a meaningful character change and should enter the Anima proposal/review process (as specified in `docs/layers/anima.md`).

**What does NOT modify seed values:**
- A single high-force impression (even a dramatic one)
- Role changes
- Direct instruction
- Memory promotion events that do not cross the N-Dream-pass threshold

---

## Full Anima Initialization Schema

```
AnimaInitialization {
  // Temperament seed (style priors — not fixed, modified by experience over time)
  temperament: {
    exploration_curiosity:    float    // 0.0–1.0
    threat_sensitivity:       float    // 0.0–1.0
    reactivity_intensity:     float    // 0.0–1.0
    persistence_frustration:  float    // 0.0–1.0
    approach_withdrawal:      float    // 0.0–1.0
    regulation_baseline:      float    // 0.0–1.0
  }

  // Role overlay (purpose — additive, not substitutive)
  role: {
    mission:       string
    domain:        string
    hard_limits:   string[]
    aspiration:    string
  }

  // Experience history (empty at initialization — earned over time)
  values:          string[]    // initially empty; built from Wisdom-tier Memoria entries
  active_desires:  string[]    // initially from aspiration; refined by experience
  salience_biases: string[]    // initially derived from temperament; refined by experience
  tonal_orientation: string    // initially derived from temperament + role; refined by experience
  version_id:      string      // "init-v1" or equivalent
}
```

---

## How TemperamentSeed Feeds Downstream Layers

**Imprensiva:** `exploration_curiosity` contributes to `force_hint` calculation for novel signals. `threat_sensitivity` contributes to `force_hint` for threat signals. Higher seed values = more initial salience weighting before experience corrects them.

**Senso Comune:** `regulation_baseline` contributes to how strongly the agent can suppress competing action impulses before judgment. Low regulation means the agent acts on the first strong signal; high regulation means it evaluates competing signals before committing.

**Emotional modulation (dynamic affective state):** The six temperament dimensions set the *baseline* for the corresponding dynamic affective state values. An agent with high `exploration_curiosity` seed has an elevated `curiosity_level` baseline. The dynamic state is the session-scoped deviation from this baseline; the baseline is the seed.

**CognitiveState (inter-session coherence):** `approach_withdrawal` contributes to how the agent's `current_mode` transitions — a high-approach agent moves to `acting` faster; a high-withdrawal agent stays in `verifying` longer.

---

## Leonardo Grounding

Leonardo does not give a modern theory of innate personality types, and this spec does not claim he does.

What Leonardo does give — verified in primary sources — is a model of human beings who begin with constitutive powers and drives: memory, intellect, desire, covetousness, appetite, and fear/timidity as a preserving and prolonging force. These are not blank-slate elements waiting to be written. They are a starting organization.

Psyche's TemperamentSeed is the architectural analogue: a small set of starting biases that shape style before experience accumulates. Not fixed. Not blank. Present from initialization.

The developmental science (Kagan on behavioral inhibition, Rothbart/Bates on temperament dimensions, heritability meta-analyses) validates the same conclusion at higher evidential strength: baseline style differences exist early, they have biological grounding, they predict trajectory probabilistically — but they are not destiny.

**Safe phrasing:** Psyche agents begin with temperament priors, not personality profiles. The seed creates initial bias; experience creates character.

---

## Constraints

- Seed values are floats in [0.0, 1.0]
- Modifications from experience are bounded: ±0.2 from initialization value without governance review
- Role overlay is additive over temperament, not replacement
- Experience history is empty at initialization — no fabricated history
- Seed dimensions must remain inspectable: any implementer must be able to read the seed values and understand their initialization rationale

---

## Revision History

| Date | Author | Change |
|------|--------|--------|
| 2026-04-04 | Joe | v1.0 — initial spec. Based on Alex's INNATE-CHARACTER-RESEARCH.md + IMPL-RESEARCH.md Anima contract. King's three notes preserved: seeded≠fixed, 6 dimensions as schema fields, role overlay is additive. |
