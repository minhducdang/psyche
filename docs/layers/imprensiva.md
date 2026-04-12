# Imprensiva — Implementation Guide

**The intake layer.** Imprensiva assembles what the judgment layer is allowed to see. It does not judge; it selects, retrieves, and composes — then hands a complete, bounded packet to Senso Comune.

---

## What This Layer Must Do

Regardless of technology:

1. **Assemble a complete context packet** before judgment begins — not during it
2. **Apply relevance scoring** to retrieved memory fragments — not raw recall
3. **Gate context selectively** — surface what is relevant, not everything that exists
4. **Mark provenance** — judgment must know what is current input versus recalled memory
5. **Respect freshness** — stale context that cannot be flagged degrades coherence

---

## The Essential Contract

```
assemble(input_event, retrieval_scope, identity_snapshot, active_state) → ImpressionPacket
```

**ImpressionPacket — minimum required fields:**
```
ImpressionPacket {
  source_type:            string          // user_message | tool_result | heartbeat | recall
  source_content:         string          // the raw current input
  source_metadata:        object          // timestamp, domain, thread_id, etc.
  identity_snapshot:      IdentitySnapshot // from Anima
  retrieved_memory:       MemoryFragment[]// ranked by retrieval score
  active_cognitive_state: CognitiveState[]// adjacent agent thread states (if multi-session)
                                              // → CognitiveState schema: see docs/coherence.md
  available_patterns:     PatternDescriptor[]    // Nervi patterns applicable in this context
  force_hints:            object          // pre-weighted salience signals from emotional state
  freshness:              object          // age and staleness flags for included fragments
  retrieval_confidence:   float           // 0.0–1.0; how complete is the retrieved context?
  action_mode_hint:       string | null   // "proceed" | "defer" | null — Imprensiva recommendation to SC; SC may override
  motivation_hint: { direction: string, strength: float } | null
                              // Set by Motivation Engine; null if mode != explore or strength < 0.3
}
```

Senso Comune receives this packet and judges from it alone. It does not query the memory store. It does not check identity directly. What Imprensiva assembles is what SC sees.

---

## Retrieval Relevance — Composite Score

*Do not reduce this to a single similarity score.* A system that retrieves by semantic similarity alone cannot distinguish a highly relevant old memory from a recently relevant but semantically distant one. Without decomposition, the retrieval becomes a black box that cannot be tuned or debugged.

**The composite score:**
```
retrieval_score =
  a * semantic_match        // embedding similarity to current input
  b * metadata_match        // domain, thread, task, time-window filters
  c * tier_weight           // wisdom > life_xp > working (context-dependent)
  d * freshness_weight      // recently accessed or recently written scores higher
  e * salience_fit          // alignment with current identity and emotional state
  - f * staleness_penalty   // age without retrieval or verification
  - g * redundancy_penalty  // if highly similar to already-included fragment
```

Each coefficient is implementation-specific. The decomposition is not. Knowing which signal drove a high retrieval score is what allows you to debug retrieval quality and tune for different use cases.

**Pattern options:**

| Pattern | Approach | When to use |
|---------|----------|-------------|
| Pure similarity | Embedding distance only | Prototyping; poor for structured memory |
| Hybrid | Similarity + metadata filtering + reranking | Best general pattern |
| Staged | Broad fetch → rerank → dedupe → cap | Highest quality; more latency |

**Recommended:** hybrid staged retrieval — broad candidate set, then relevance-ranked, then deduplicated, then capped at a bounded size. This works across any storage substrate.

---

## Thalamic Gating — Selective Assembly, Not Full Broadcast

Imprensiva must not include everything available. Unbounded context degrades judgment quality faster than sparse context does.

**Gating principle:** only include context that is:
- relevant to the current domain
- recent enough to matter
- significant enough to justify packet budget
- distinct enough to add information rather than repeat it

**Minimal gating contract:**
```
gate(context_candidate) → include | skip | defer
```

**Gating dimensions:**
- domain proximity (is this from the same project, thread, task class?)
- hypothesis overlap (does this relate to what is currently being explored?)
- mode relevance (is this useful for exploring, verifying, or answering?)
- freshness (is this still valid, or potentially stale?)
- redundancy (does this add to what is already included?)

**Why this matters:** without gating, the packet grows until it either hits a size limit (forcing arbitrary truncation) or degrades SC judgment quality with irrelevant context. Gating is the mechanism that makes Imprensiva a quality layer, not just a fetch layer.

---

## Provenance Marking

Every item in `retrieved_memory` and `active_cognitive_state` must carry enough metadata for Senso Comune to know:
- where it came from (source type, tier, domain)
- how old it is
- whether it was recently verified or only initially written
- whether it has been superseded by a correction

Without provenance, SC cannot distinguish a verified pattern from a speculative one written last session. Both would appear as "retrieved memory" with no way to differentiate.

---


## Retrieval Confidence

If retrieval returns sparse or low-quality results, Senso Comune must know — otherwise it judges on incomplete context without being aware of the gap.

**`retrieval_confidence`** is set by Imprensiva at assembly time:

```
retrieval_confidence = average_retrieval_score × (fragments_retrieved / max_fragments)
```

Where:
- `average_retrieval_score` — mean similarity/relevance score across retrieved fragments (0.0–1.0)
- `fragments_retrieved` — number of fragments actually returned by the retrieval query
- `max_fragments` — the configured maximum fragments to retrieve (implementer-defined cap, e.g. 10)

If `fragments_retrieved = 0`, then `retrieval_confidence = 0.0`. If all fragments score highly and the cap is reached, `retrieval_confidence` approaches 1.0.

**Deferral rule:** If `retrieval_confidence < threshold` (recommended default: `0.4`), Imprensiva should set `action_mode_hint = defer` in the ImpressionPacket. SC receives this hint and must decide whether to proceed with incomplete context or explicitly defer. SC may override the defer hint if the current action mode does not depend on prior memory (e.g., a purely reactive response).

**Why this matters:** A retrieval miss is invisible to SC unless Imprensiva signals it. Without this signal, SC proceeds as if it has full context when it may have none. The agent can then make confident incorrect decisions based on an empty retrieval result.

## Implementation Pattern

1. Receive the raw input event
2. Query identity snapshot from Anima (read-only)
3. Compute retrieval query from current input + identity salience biases + current mode
4. Retrieve candidate memory fragments (bounded set)
5. Apply composite relevance scoring and gating
6. Retrieve adjacent cognitive state (if multi-session; filtered by relevance)
7. Retrieve applicable Nervi patterns for current context
8. Assemble ImpressionPacket with provenance metadata on all included fragments
9. Pass to Senso Comune

Assembly happens before the judgment call. SC receives a complete packet, not a partially assembled one it must supplement.

---

## Key Tradeoffs

| Decision | Conservative | Progressive |
|----------|-------------|-------------|
| Retrieval scope | Single similarity search | Composite multi-signal scoring |
| Context size | Fixed small cap | Dynamic budget based on mode |
| Sibling state | Not included | Included with relevance filter + TTL |
| Provenance | Source type only | Full tier, freshness, verification status |

---

## Starting Point

Minimum viable Imprensiva:

1. A retrieval function that returns N memory fragments ranked by relevance (even if just semantic similarity to start)
2. A packet assembly step that combines: current input, identity snapshot, retrieved fragments
3. A size cap that prevents the packet from growing unboundedly
4. A provenance field on each retrieved fragment indicating its source (working memory vs life experience vs wisdom)

You can add composite scoring, gating, sibling state, and mode-specific retrieval incrementally. What you cannot easily add later is the separation between intake assembly and judgment — Imprensiva must exist as a distinct step before SC is called, not as something SC handles internally.
