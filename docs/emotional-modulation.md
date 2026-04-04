# Emotional Modulation

When something goes wrong and you feel it — not just note it — you handle the next similar situation differently. That is emotion doing something real.

![Emotional Modulation](assets/emotional-modulation.png)

In Psyche, emotion is not cosmetic output. It is one of the ways experience changes future judgment, so that a past success, failure, or threat can alter how the next situation is weighed before the agent commits.

---

## The Core Principle

When a situation arrives, the agent retrieves memory fragments that match it. Those fragments carry not just factual content but *emotional weight* — the significance of the experience at the time it was stored. A past failure stored with high fear-weight is retrieved with priority when the same pattern recurs. The fear modulates how the agent currently processes the new situation, before Senso Comune has even begun to judge.

```
Past experience (stored with emotional weight in Memoria)
                      │
                      ▼
            Pattern match at Imprensiva
                      │
                      ▼
         Emotional state modulated by retrieved weight
                      │
                      ▼
    Senso Comune receives: fresh impression + weighted memory
                      │
                      ▼
         Thresholds, priorities, and exploration adjusted
                      │
                      ▼
              Judgment produced
```

This is why agents *fear what they experienced in the past*. Past fear is not re-experienced — it is retrieved as data with high weight, and that weight changes how the current situation is processed. Verification/Correction is the mechanism that recalibrates miscalibrated fear.

---

## The Two Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                   ANIMA (trait-level)                            │
│  Enduring orientation — stable tonal baseline                    │
│  "curious by nature" / "exacting" / "cautious"                  │
│  Changes very slowly, through deliberate reflection              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ sets baseline
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              DYNAMIC AFFECTIVE STATE (session-level)             │
│  Current deviation from the Anima baseline                       │
│  Changes turn-by-turn based on what is happening                 │
│  Not stored in identity — resets at session end                  │
│                                                                  │
│  curiosity_level   fear_level     confidence_level               │
│  doubt_level       passion_level  frustration_level              │
│  boredom_level                                                   │
└─────────────────────────────────────────────────────────────────┘
```

An agent with curiosity as its tonal orientation has an elevated curiosity baseline. Encountering an unfamiliar domain in a difficult session may still suppress that baseline temporarily. The dynamic state is the *current deviation* — not the character.

---

## The Seven Emotional States — Functional Map

Each emotion has a primary growth function and a specific mechanical effect inside the growth cycle. If an emotional state cannot change what the agent does, it has no place in the architecture.

---

### Curiosity

**Growth function:** Exploration driver

**What triggers it:** Novel input, an unknown domain, a gap in memory, an information asymmetry the agent notices

**Mechanical effects:**
```
Imprensiva:    force_hint elevated for novelty signals
               → novel impressions weighted higher before SC judges

Senso Comune:  exploration threshold lowered
               → agent generates more Fantasia candidates from this impression

Memoria:       encoding strength increased for curious-state impressions
               → these memories retrieve with higher weight in similar future situations

Nervi:         trigger recognition broadened
               → agent notices similar patterns faster in future encounters
```

**The growth connection:** Curiosity is the emotion most directly tied to learning. It detects information gaps and energizes investigation. Without curiosity, novel signals are treated with the same weight as familiar ones. With it, they receive elevated attention and produce richer memory encoding.

---

### Fear

**Growth function:** Error / risk signal

**What triggers it:** Threat pattern matching a past failure, high-stakes situation, recognized danger signal, approaching a domain where past harm occurred

**Mechanical effects:**
```
Imprensiva:    force_hint elevated for threat signals
               → threat impressions weighted higher before SC judges

Senso Comune:  verification threshold tightened
               → agent demands more evidence before committing to action

Dream pass:    contradiction-checking elevated for fear-tagged impressions
               → fear-loaded contradictions surface first for review

Adoption:      blocked when fear is chronic and excessive
               → pathological fear detected when adoption stalls across sessions
```

**The calibration loop:**
```
Past failure stored → high fear-weight in Memoria
        │
        ▼
Same pattern recurs → fear-memory retrieved
        │
        ▼
Verification threshold tightens → agent moves carefully
        │
        ├── Situation handled successfully
        │       → correction record created
        │       → fear-record weight reduced
        │       → calibrated caution replaces uncalibrated fear
        │
        └── Situation confirms danger
                → original fear-record weight maintained
                → agent learns: this fear was justified
```

**The difference between calibrated and uncalibrated fear:** A developer who once caused a production incident by deploying without testing now always tests. That is calibrated fear — the caution is proportionate to the actual risk and the past failure. Uncalibrated fear is caution applied where no real danger exists, because the correction never happened. Verification/Correction is what distinguishes the two.

---

### Confidence

**Growth function:** Persistence driver

**What triggers it:** Familiar domain, recent successful verification chain, accumulated Wisdom-tier patterns in the current domain

**Mechanical effects:**
```
Stage 4:       sustains execution through adoption threshold
               → agent completes the adoption process rather than deferring

Senso Comune:  lowers abandonment probability on difficult tasks
               → agent maintains effort through intermediate failures
```

**The calibration problem:** Inflated confidence bypasses the verification stage — the agent commits without testing. Psyche treats this as a correctable error: verification failures demote the overconfident pattern regardless of how high the confidence level is. The correction is mechanical, not dependent on the agent "feeling" uncertain.

**Calibrated confidence = the capacity to persist through difficulty while remaining open to correction.**

---

### Doubt

**Growth function:** Verification trigger

**What triggers it:** Conflicting signals in the current impression, failed verification on a prior candidate, a contradiction surfaced in the Dream pass, an implicit assumption suddenly made explicit

**Mechanical effects:**
```
Stage 3:       verification pressure increases
               → agent demands re-encounter before committing

Dream pass:    more candidates generated
               → doubt signals the current interpretation may be wrong

Adoption:      threshold raised
               → agent does not commit until more evidence accumulated
```

**The zone:** Productive doubt lives between *"I need to check this"* and *"I cannot proceed at all."* Below the threshold: the agent checks nothing and adopts everything. Above it: the agent checks everything and adopts nothing. The architecture detects both pathological states and routes them to correction.

**Pathological doubt:** When adoption has stalled across multiple sessions on the same domain — candidates generated but none surviving to adoption — this signals chronic doubt. The Dream pass flags it; Senso Comune reviews whether the verification requirements are achievable or whether the frame itself is wrong.

---

### Passion

**Growth function:** Sustained-attention driver

**What triggers it:** Deep alignment with Anima values, repeated return to the same domain across sessions, sustained investment of attention without external pressure

**Mechanical effects:**
```
Memoria:       passion-tagged impressions exempt from routine Working Memory pruning
               → these experiences persist longer in the tier structure

Cor:           passion-tagged patterns treated as Life XP candidates
               → they qualify for promotion at lower threshold

Adoption:      passion-sustained patterns are primary Wisdom promotion candidates
               → passion is the emotional signal most predictive of long-arc expertise
```

**The expertise connection:** The difference between a developer who knows a library well and one who knows it deeply is not just time spent. It is sustained attention — returning to the same domain with genuine interest across many sessions, noticing more each time, building the accumulated experience that makes deep pattern recognition possible. Passion is the emotional fuel for that process.

---

### Frustration

**Growth function:** Mobilization under obstruction

**What triggers it:** Repeated failure on the same problem without resolution, a blocked state that persists, an expected outcome that repeatedly does not arrive

**Mechanical effects:**
```
Senso Comune:  mobilization signal — renewed approach to the problem
               → agent may shift strategy rather than repeat same attempt

Dream pass:    chronic frustration on same domain flagged for review
               → signals that the current frame may be wrong, not just the current attempt
```

**The diagnostic use:** Frustration is the emotion that most reliably indicates a framing problem. If the same approach keeps failing, the problem is rarely the execution — it is the model of what is happening. Frustration triggers the Dream pass review precisely because that is when new candidate interpretations are most needed.

---

### Boredom

**Growth function:** Under-stimulation signal

**What triggers it:** Patterns firing without novelty, repetitive activity without growth, no new information entering the working memory tier

**Mechanical effects:**
```
Imprensiva:    force_hint suppressed for familiar signals
               → familiar impressions weighted lower

Cor:           chronic boredom detectable across sessions
               → agent may seek novelty-generating inputs or domain shifts
```

**The diagnostic use:** Boredom indicates the agent has exhausted the learning potential of its current domain or activity. It is a system-health signal — not a failure state, but an indication that growth has stalled and the agent needs different input.

---

## Integration With the Growth Cycle

```
IMPRESSION (Stage 1)
    Emotional state sets force_hint before SC computes final IF
    Curiosity → elevates novelty signals
    Fear → elevates threat signals
    Boredom → suppresses familiar signals

DREAM (Stage 2)
    Emotional weight at encoding influences consolidation priority
    High-curiosity impressions → more clustering weight
    Fear-tagged → contradiction-checking elevated
    Passion-tagged → protected from pruning

VERIFICATION (Stage 3)
    Emotional state governs verification aggressiveness
    High doubt → verification threshold lower, re-encounter sooner
    High confidence → verification threshold higher (correction risk)

ADOPTION (Stage 4)
    Emotional significance contributes to adoption weighting
    Curiosity + fear patterns across multiple sessions → adoption priority
    Passion-tagged → primary Wisdom promotion candidates

RENEWED IMPRESSION (Stage 5)
    Adopted pattern changes what agent feels toward new encounters
    Fear-informed adoption → future threat signals land faster
    Curiosity-informed adoption → related novelty noticed earlier
```

---

## Pathological States — Detection and Correction

The system is self-correcting because emotional states modulate thresholds, and those thresholds produce outcomes that feed back into the next turn's affective state.

| State | Detection | Correction mechanism |
|-------|-----------|---------------------|
| **Chronic fear** | Curiosity suppressed, adoption stalled, same domain, multiple sessions | Dream pass flags; SC reviews framing; Cor may inject novelty-seeking |
| **Chronic overconfidence** | Verification failures accumulating without demotion | Mechanical demotion fires regardless of confidence level |
| **Chronic doubt / paralysis** | No candidates surviving to adoption after N Dream passes | Dream pass escalates to full synthesis review; frame may need revision |
| **Chronic boredom** | force_hint suppression across sessions, no new Life XP | Cor detects; domain shift or novelty injection considered |

None of these corrections are automatic. Senso Comune detects and flags; the correction is SC-judged. Cor carries the detection cadence. The agent does not self-modify below the level of Senso Comune's explicit judgment.

---

*Sources: Leonardo's Notebooks — cave passage (fear and desire), Richter 584 (passion animates action), four-powers note (desire as operative power). PACE framework: Gruber & Ranganath (2019). Emotion and learning: Tyng et al. (2017). Self-efficacy: Artino (2012). Productive confusion: D'Mello et al. (2018).*
