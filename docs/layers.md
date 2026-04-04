# The Six Layers

![Six Layers Architecture](assets/layers.png)


Psyche starts from a simple claim: if an agent is going to develop judgment, memory, instinct, and identity cannot all live in one undifferentiated blob. These six layers name the distinct functions an agent needs if it is going to change coherently instead of just accumulate more context.

Think of it like a human mind. When you see something, your eyes aren't the same thing as your memory. Your memory isn't the same thing as your judgment. Your judgment isn't the same thing as your instincts. Each faculty does a distinct job — and when they work together, you can learn, grow, and act coherently over time. Psyche gives AI agents the same separation. None of these layers prescribe specific tools or technologies — each names a responsibility that can be fulfilled by any system appropriate for your constraints.

---

## Layer Map

```
┌──────────────────────────────────────────────────────────────────────────┐
│  LAYER          │  LEONARDO FACULTY    │  GENERAL AI PRIMITIVE            │
├──────────────────────────────────────────────────────────────────────────┤
│  Anima          │  Anima (soul)         │  System prompt + value alignment │
│  Senso Comune   │  Central ventricle    │  LLM reasoning layer             │
│  Imprensiva     │  First ventricle      │  Context assembly / RAG intake   │
│  Memoria        │  Third ventricle      │  Vector store + tiered memory    │
│  Nervi          │  Nerve pathways       │  Tool routing + skill invocation  │
│  Cor            │  Heart                │  Cron scheduler + job queue      │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 1. Anima — Soul

**Leonardo:** The animating principle. The force that moves the whole system. Not a rule list — the orientation that governs what the agent cares about and in what direction it is reaching.

**In AI terms:** The persistent identity layer. Closest general AI primitive is the system prompt, but richer: it carries not just instructions but values, active desires, hard limits, aspirational direction, and the emotional baseline the agent brings to every encounter.

**What it contains:**
- Values — enduring ethical orientations
- Desires — what the agent is currently reaching toward
- Hard limits — what it will not do regardless of how the situation is framed
- Aspiration vector — the higher aim; what success looks like at the longest timescale
- Salience biases — what the agent is structurally primed to notice first
- Tonal orientation — how it meets the world (curious, exacting, generous, cautious)

**Key property:** Anima changes very slowly — through deliberate reflection, not automatic learning. The growth cycle changes how the agent perceives and judges; it does not automatically rewrite who the agent is.

**AI implementation note:** Inject Anima at session start as a structured context block. Not a free-form system prompt — structured fields that downstream layers (especially Senso Comune and Imprensiva) can reference specifically during assembly and judgment.

---

## 2. Senso Comune — Judgment Seat

**Leonardo:** The central ventricle — where all sensory impressions converge and meaning is made. The seat of the soul in Leonardo's anatomy. Nothing bypasses it.

**In AI terms:** The LLM reasoning layer. Every impression — incoming messages, retrieved memories, tool results, sibling agent state — passes through here. Senso Comune weighs all of it against Anima's values and produces a judgment.

**What it does:**
- Receives the assembled ImpressionPacket from Imprensiva
- Computes impression force (how significant is this?)
- Weighs active hypotheses (what candidates are live from the last Dream pass?)
- Checks sibling cognitive state (is a sibling already verifying the same thing?)
- Decides: explore, verify, act, or defer
- Writes judgment records to Memoria after significant encounters

**Key property:** Senso Comune does not store. It judges. What survives judgment is passed to Memoria. What requires action is carried by Nervi.

**AI implementation note:** The LLM call itself. The system prompt carries Anima; the context window carries the assembled ImpressionPacket. Judgment is the LLM's output. What matters architecturally is what gets written to Memoria afterward — not just what the agent said, but what it learned.

---

## 3. Imprensiva — Intake Layer

**Leonardo:** The first ventricle — where raw sensory impressions arrive *before* Senso Comune judges them. Not interpretation: reception.

**In AI terms:** Context assembly and RAG intake. Before the LLM ever sees the current input, Imprensiva assembles everything it needs: the incoming message, retrieved memory fragments (RAG), sibling agent cognitive state, active skills/tools, and Anima values. Senso Comune receives a complete, structured packet — it never assembles its own context.

**What it assembles:**
```
ImpressionPacket {
  source:           "user_message" | "tool_result" | "memory_recall" | "heartbeat"
  content:          string
  retrieved_memory: MemoryFragment[]     ← RAG results, ranked by relevance
  sibling_state:    CognitiveState[]     ← adjacent agent threads (filtered)
  anima_values:     AnimaInjection       ← values, desires, limits, aspiration
  force_hint:       float                ← emotional pre-weighting (0.0–1.0)
  active_skills:    SkillRef[]           ← available tools/patterns
}
```

**Key property:** Imprensiva is ephemeral. It assembles on every turn and discards afterward. What persists is Memoria — not the assembled context.

**AI implementation note:** The retrieval and context-assembly step before the LLM call. In standard RAG pipelines this is the retrieval query + document assembly stage. Psyche formalizes it as a first-class layer because *what gets assembled* determines what judgment is possible. Garbage in, garbage out — but more specifically: what is missing from the assembly becomes invisible to judgment.

**Relevance filtering for sibling state:** Imprensiva does not fetch every sibling thread's cognitive state on every turn. It filters by domain proximity, hypothesis-tag overlap, and shared memory namespace. Only adjacent work surfaces. This is the thalamic gating function — selective broadcast, not full broadcast.

---

## 4. Memoria — Accumulated Experience

**Leonardo:** The third ventricle — where impressions are stored after Senso Comune has judged them. Not a passive archive. Leonardo called it the "ammunition" for judgment.

**In AI terms:** The vector store plus tiered memory. Not a flat embedding store — a tiered structure where experience is organized by significance and recency, with different retrieval weights per tier.

**Three tiers:**

```
WISDOM (slow accumulation)
┌──────────────────────────────────────────────────────┐
│ Distilled lessons. Verified patterns. Hard-won        │
│ principles. Rarely changes. Highest retrieval weight. │
│ Equivalent to: fine-tuned knowledge, long-term memory │
└──────────────────────────────────────────────────────┘

LIFE EXPERIENCE (earned, permanent)
┌──────────────────────────────────────────────────────┐
│ Significant events. High emotional weight. The        │
│ mistakes that mattered. The breakthroughs. Not        │
│ everything — only what passed significance threshold. │
│ Equivalent to: episodic memory with emotional tags    │
└──────────────────────────────────────────────────────┘

WORKING MEMORY (fast, recent)
┌──────────────────────────────────────────────────────┐
│ Recent context. Last few hours of activity. Fades     │
│ over time unless promoted. High accessibility.        │
│ Equivalent to: in-context or short-term store         │
└──────────────────────────────────────────────────────┘
```

**Judgment records (what gets written):**
Every significant encounter produces a JudgmentRecord — not a transcript, but a processed lesson:
- Content (the lesson, observation, or decision)
- Impression force (how significant was this?)
- Tier assignment (Senso Comune decides at write time — not Memoria)
- Emotional tags (fear, curiosity, passion — preserved for future retrieval)
- Correction chain (if this supersedes a prior record, links to it)

**Key property:** No session resets. Recency-weighted retrieval replaces flush-and-reload. The past does not disappear — it recedes in retrieval priority.

**Nervi trigger patterns:** Adopted patterns are stored in Memoria's Wisdom tier with a `nervi_update` tag. When retrieved at session start, they broaden the agent's trigger recognition without requiring a separate lookup table. The pattern fires because it was internalized — not because it was checked against a table.

**AI implementation note:** A vector database with metadata-filtered retrieval. The tier structure is implemented as metadata fields (`tier`, `impression_force`, `emotional_tags`, `is_correction`). Retrieval uses hybrid scoring: vector similarity × recency weight × tier weight × impression force. Contradicting fragments are surfaced together — not resolved by Memoria, but by Senso Comune.

---

## 5. Nervi — Trained Patterns

**Leonardo:** The nerve pathways. Not passive wiring — trained pathways that carry intent to action without requiring conscious routing every time. A practiced musician does not think about fingering; the nerve pathway fires.

**In AI terms:** Tool routing, skill invocation, and learned response patterns. In most agent frameworks this is a flat tool list or a router. In Psyche, Nervi are procedural memory — patterns that have been practiced enough to fire instinctively when a trigger is recognized.

**Trigger → pattern:**
```
Trigger recognized          →  Pattern fires
─────────────────────────────────────────────
Novel research question     →  research-decomposition
Ambiguous specification     →  clarification-before-action
Code review request         →  systematic-verification
Risky irreversible change   →  poc-before-execute
Memory inconsistency        →  memory-reconciliation
```

**How Nervi mature:**
1. Pattern applied from Memoria (explicit, requires deliberate routing through SC)
2. Repeated application — SC judgment becomes less effortful each time
3. Pattern adopted — trigger recognition is automatic; SC is not required on every step
4. Wisdom-tier entry with `nervi_update=true` — broadened trigger class

**Key property:** Nervi do not self-improve. Learning happens in Memoria. Nervi reflect what Memoria has consolidated. The maturation path is: experience → Memoria → Dream consolidation → Wisdom promotion → Nervi trigger broadening.

**AI implementation note:** The tool-use and skill-routing layer. In current AI agent frameworks, this is typically a function-calling router or a ReAct-style loop. In Psyche, it is extended: skills carry trigger metadata, and adopted patterns are retrieved from Memoria's Wisdom tier at session start to inform trigger recognition before any explicit routing decision.

---

## 6. Cor — Heartbeat

**Leonardo:** The heart. Not the seat of emotion — the seat of rhythm. Leonardo placed the soul in the brain; he placed the heart at the center of the body's circulation. The heart keeps everything alive so the soul can think. It does not judge. It pulses.

**In AI terms:** The cron scheduler and job queue. Cor carries the scheduled maintenance that keeps the agent's experience consolidated, its memory current, and its system state known. It triggers the Dream pass, manages memory promotion cadence, detects stalled processes, and sustains the conditions that make good judgment possible.

**Standard Cor jobs:**
| Job | Cadence | Purpose |
|-----|---------|---------|
| Heartbeat check | Every session open | System alive, pending work detected |
| Dream pass trigger | Daily + on idle | Memory consolidation and candidate generation |
| Working memory eviction | Daily | Prune stale working-tier entries below retention threshold |
| Wisdom promotion review | Weekly | Promote Life XP patterns that have accumulated sufficient weight |
| Cognitive state refresh | Continuous | Prevent TTL expiry during long-running sessions |
| Stall detection | Every heartbeat | Detect claimed tasks that have gone silent; nudge |

**Key property:** Cor does not judge. It does not decide what should happen to stalled work — it reports. Senso Comune decides. If Cor starts making decisions, it has stopped being a heart.

**AI implementation note:** A cron scheduler plus a task queue. The Dream pass is triggered as an isolated background job (separate from the main agent session so it cannot corrupt live context). Cognitive state refresh is triggered by the heartbeat to prevent TTL expiry. Stall detection queries the task database for claimed tasks that have exceeded their expected duration without a progress update.

---

## How the Layers Work Together

```
Input arrives
    │
    ▼
IMPRENSIVA assembles:
  Retrieved Memoria (RAG) + sibling CognitiveState + Anima values + force_hint
    │
    ▼
SENSO COMUNE judges:
  Computes impression force · Weighs candidates · Checks sibling state
  Decides: explore / verify / act / defer
    │
    ├── Acts → NERVI routes to tool / skill
    │              │
    │              └── Outcome returns as new impression
    │
    └── Judgment complete → writes JudgmentRecord to MEMORIA
                                    │
                                    ▼
                           COR (on cadence):
                           Dream pass → consolidate → promote
                           Wisdom tier feeds NERVI trigger broadening
```

---

*Sources: Leonardo's Notebooks (Richter/Project Gutenberg/Wikisource). Modern AI primitive mappings derived from current agent framework conventions.*

---

## Implementation Guides

Each layer has a dedicated implementation guide: technology-agnostic contracts, data schemas, implementation patterns, tradeoffs, and a starting point for new systems.

| Layer | Guide |
|-------|-------|
| Anima | [layers/anima.md](layers/anima.md) |
| Senso Comune | [layers/senso-comune.md](layers/senso-comune.md) |
| Imprensiva | [layers/imprensiva.md](layers/imprensiva.md) |
| Memoria | [layers/memoria.md](layers/memoria.md) |
| Nervi | [layers/nervi.md](layers/nervi.md) |
| Cor | [layers/cor.md](layers/cor.md) |

**Design principle that runs through all six:**

> Psyche is not a stack of products. It is a stack of responsibilities.

Each layer owns exactly one kind of state transition. Each layer exposes a minimal contract to its neighbors. No layer silently overwrites another layer's responsibilities. Technologies change; these boundaries do not.
