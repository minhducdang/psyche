# Psyche Framework — Deep Analysis & Comparison with Claude

**Date:** 2026-04-04
**Analyst:** Claude (claude-sonnet-4-6, 1M context)
**Subject:** https://github.com/minhducdang/psyche

---

## Part 1: What Is Psyche?

**Repository:** https://github.com/minhducdang/psyche
**Created:** April 3, 2026 (1 day old at time of analysis)
**Status:** Specification-only. Zero code. 13 commits. 0 stars/forks.

Psyche is a **philosophical + architectural specification** for building AI agents that develop genuine *judgment* from experience — not just store memories, but actually change *how they decide* over time. The author frames this as addressing a fundamental gap in current AI agent design:

> *"Current AI agents have no mechanism for experience to become judgment. They repeat mistakes, perform inconsistently, and cannot improve through lived experience."*

---

## Part 2: Psyche Architecture

Psyche proposes a **six-layer cognitive stack**, named after Leonardo da Vinci's anatomical mappings:

```
┌──────────────────────────────────────────────┐
│ ANIMA (Soul)          — Identity & Values    │
├──────────────────────────────────────────────┤
│ SENSO COMUNE          — Reasoning/Judgment   │
├──────────────────────────────────────────────┤
│ IMPRENSIVA (Intake)   — Context/RAG Assembly │
├──────────────────────────────────────────────┤
│ MEMORIA (Experience)  — Memory Storage       │
├──────────────────────────────────────────────┤
│ NERVI (Patterns)      — Procedural Memory    │
├──────────────────────────────────────────────┤
│ COR (Heartbeat)       — Scheduler            │
└──────────────────────────────────────────────┘
```

### Layer Breakdown

**ANIMA — Identity/Soul**
- Stores persistent identity, values, hard limits, and temperament
- Innovation: **versioned identity with governance** — experience can only shift traits ±0.2 from baseline; larger shifts require governance review
- Prevents both rigid stagnation and incoherent value drift
- Initialization: TemperamentSeed (6 dimensions) + RoleOverlay (mission) + EmptyExperienceHistory

**SENSO COMUNE — Judgment**
- Processes assembled context and produces structured judgment records
- Composite significance scoring: `novelty + salience + stakes + contradiction + repetition + value alignment`
- Key innovation: **correction is a first-class output** — contradictions are flagged explicitly, never silently overwritten
- Declares action mode: respond / verify / act / defer / explore

**IMPRENSIVA — Intake/Perception**
- Assembles bounded context before judgment occurs (RAG layer)
- Innovation: **thalamic gating** — deliberate exclusion of irrelevant context improves judgment quality more than unbounded context
- Composite retrieval scoring: `a*semantic + b*metadata + c*tier + d*freshness + e*salience`
- Marks provenance and flags staleness on every fragment

**MEMORIA — Memory**
- Three-tier structure:
  - **Working Memory** — recent, frequently-accessed, prunable
  - **Life Experience** — emotionally-weighted, durable, survives long-term
  - **Wisdom** — highly verified, pattern-driving, most stable
- Innovation: **correction chains** — superseded beliefs preserved with full lineage; enables explanation of why beliefs changed and recovery if corrections later prove wrong

**NERVI — Procedural Memory**
- Learned action patterns developed through repeated successful use
- Ranking-based matching (not rigid lookup) — accounts for context, mode, identity alignment, success rates
- Each pattern declares side-effect level (read-only / reversible / irreversible) for safety enforcement
- Trigger evolution: successful application in novel contexts triggers expansion review

**COR — Heartbeat/Scheduler**
- Background maintenance: freshness checks, memory cleanup, consolidation proposals, stall detection, correction verification
- Key constraint: **Dream Pass must run async, never inline during live judgment** — prevents race conditions and context window contamination
- Produces DreamCandidate objects and StallReport — does NOT make decisions

### Cross-Layer Mechanisms

**The Growth Cycle (5 stages):**
```
Impression → Dream/Consolidation → Verification → Adoption → Renewed Impression
```
The agent generates 2-5 candidate interpretations of experiences (Dream Pass), tests them against reality, adopts verified patterns, and returns to the world as a changed agent.

**Emotional Regulation (7 emotions as mechanical regulators):**

| Emotion | Mechanical Role |
|---|---|
| Curiosity | Elevates novelty signals; strengthens encoding |
| Fear | Tightens verification thresholds; flags threats |
| Confidence | Sustains pattern adoption; maintains effort |
| Doubt | Raises adoption thresholds; generates more candidates |
| Passion | Protects memories from pruning; builds expertise |
| Frustration | Triggers strategy shifts; flags reframing needed |
| Boredom | Suppresses familiar signals; signals growth plateau |

Emotions are not cosmetic — they mechanically alter retrieval scoring, adoption gates, and pruning decisions. Pathological states (e.g., chronic overconfidence) are self-corrected by verification failures.

**Multi-Instance Coherence:**
Agents publish `CognitiveState` (current mode, active hypotheses, what it's verifying, blocking issues) with a **mandatory 15-minute TTL**. Sibling agents read this to avoid duplicate verification — sibling state influences *when/what* is prioritized, never *what* is decided.

---

## Part 3: Psyche Evaluation

### Strengths
1. Addresses a genuine architectural gap (memory ≠ judgment)
2. Interdisciplinary grounding — Leonardo, neuroscience, developmental psychology
3. Technology-agnostic — any language/stack can implement
4. Correction-as-lineage: full belief history, no silent overwrites
5. Multi-instance coherence designed in from the start
6. Emotional mechanics that actually alter system behavior, not just storytelling
7. Safety-first: side-effect declarations, TTLs, async isolation, growth bounds
8. Each layer owns exactly one responsibility — minimal cross-layer coupling

### Weaknesses
1. **No code exists** — specification only; adopters build everything from scratch
2. Vague consolidation algorithm — how exactly are Dream candidates generated?
3. No composite scoring coefficients — weights `a/b/c/d/e` are implementation-defined with no guidance
4. No empirical validation, benchmarks, or convergence data
5. Scalability not addressed — large memory tiers? N=1000 agents?
6. Latin naming (Anima, Senso Comune, Imprensiva, Nervi, Cor) creates adoption friction
7. Anthropomorphism risk — psychological framing may bias implementations
8. 1 day old at time of analysis — zero community validation

### Maturity Rating
**Pre-Alpha Specification.** High conceptual quality, zero production readiness. Estimated 6-12 months engineering effort for a capable team to produce a reference implementation.

---

## Part 4: Claude Self-Evaluation

### Architecture Overview

```
┌──────────────────────────────────────────────────────┐
│ CONSTITUTIONAL AI + RLHF TRAINING LAYER              │
│  Values, safety, helpfulness baked into weights      │
├──────────────────────────────────────────────────────┤
│ TRANSFORMER CORE (1M token context window)           │
│  Attention-based reasoning and generation            │
├──────────────────────────────────────────────────────┤
│ CONTEXT WINDOW (Session-scoped state)                │
│  Conversation history, system prompt, tool results   │
├──────────────────────────────────────────────────────┤
│ TOOL USE LAYER (Claude Code runtime)                 │
│  Bash, Read/Write/Edit, Glob, Grep, WebFetch, etc.   │
├──────────────────────────────────────────────────────┤
│ SUBAGENT SYSTEM                                      │
│  Explore, Plan, Review, general-purpose agents       │
├──────────────────────────────────────────────────────┤
│ FILE-BASED MEMORY SYSTEM                             │
│  MEMORY.md index + typed markdown files              │
│  Types: user / feedback / project / reference        │
├──────────────────────────────────────────────────────┤
│ SKILLS SYSTEM (.claude/skills/)                      │
│  Human-authored procedural knowledge patterns        │
├──────────────────────────────────────────────────────┤
│ HOOKS SYSTEM (PostToolUse / PreToolUse)              │
│  Reactive shell automation triggered by tool events  │
└──────────────────────────────────────────────────────┘
```

### Claude Subsystems Mapped to Psyche

| Psyche Layer | Claude Equivalent | Gap |
|---|---|---|
| ANIMA | Constitutional AI in weights | Identity immutable per deployment; cannot evolve from lived experience |
| SENSO COMUNE | Transformer inference | Reasons well; no structured correction-as-first-class-output |
| IMPRENSIVA | Context window + tool retrieval | Additive context assembly; no principled thalamic gating |
| MEMORIA | File-based MEMORY.md | Flat files; no tiers, no correction chains, no emotional weighting |
| NERVI | Skills system | Human-authored; not learned from outcomes |
| COR | Hooks + CronCreate | Basic scheduling; no Dream Pass consolidation mechanism |
| (none) | Subagent parallelism | No Psyche equivalent |
| (none) | 1M context window | No Psyche equivalent |
| (none) | Rich tool use layer | No Psyche equivalent |

### Claude's Strengths
1. **Production-deployed** — massive scale, battle-tested reliability
2. **1M context window** — can reason over entire codebases in a single turn
3. **Rich tool use** — real file system, web, bash, APIs — genuine real-world action capability
4. **Subagent parallelism** — dispatch independent agents concurrently; no sequential bottleneck
5. **Constitutional AI** — deeply embedded values, hard to circumvent, consistent under adversarial prompting
6. **Skills + Hooks** — extensible procedural knowledge and reactive automation
7. **Empirically validated** — behavior is measurable and benchmarked
8. **Plan mode + task tracking** — structured execution with human review checkpoints

### Claude's Weaknesses (in Psyche's terms)
1. **No genuine growth cycle** — each conversation starts from training weights; no Dream consolidation mechanism exists
2. **Memory is storage, not judgment** — MEMORY.md records facts; they don't alter decision thresholds or pattern weights
3. **No correction chains** — old beliefs can be silently replaced when memory is updated; lineage is lost
4. **No emotional regulation mechanics** — no system that mechanically adjusts attention or thresholds based on affective state
5. **Static identity** — values baked at training time; no versioned evolution with governance bounds
6. **No thalamic gating** — context assembly is additive (more = bigger window), not principled exclusion
7. **No multi-instance coherence** — parallel subagents don't publish CognitiveState with TTL; can duplicate work
8. **Skills are authored, not learned** — requires human authoring; does not evolve from successful outcomes

---

## Part 5: Head-to-Head Comparison

| Dimension | Psyche | Claude |
|---|---|---|
| **Core learning model** | Experience → judgment via verification cycles | Training-time learning; inference-time reasoning |
| **Identity** | Governed evolution, ±0.2 bounds | Fixed at deployment |
| **Memory** | Three tiers + correction chains | Flat file storage |
| **Procedural knowledge** | Learned from outcomes; evolving triggers | Human-authored; static |
| **Emotional regulation** | Mechanical; alters thresholds | None architecturally |
| **Multi-instance** | CognitiveState with 15-min TTL | No native coherence |
| **Context assembly** | Thalamic gating (exclusion principle) | Additive (bigger window) |
| **Code exists?** | No | Yes (production) |
| **Scale proven?** | No | Yes (millions of users) |
| **Tool use** | Not specified | First-class capability |
| **Parallelism** | Not specified | Subagent dispatch |
| **Benchmarks** | None | Yes |
| **Correction transparency** | Full lineage preserved | Silent overwrite possible |
| **Safety mechanisms** | Side-effect declarations, TTLs, growth bounds | Constitutional AI, plan mode, hook linting |

### Where Psyche Wins (in principle)
- Genuine improvement over time — agent changes *how it decides*, not just what it retrieves
- Correction transparency — belief evolution is fully traceable and reversible
- Identity governance — explicit versioning prevents value drift or sudden collapse
- Emotional mechanics — attention and thresholds shift systematically with affective state
- Learned procedural patterns — NERVI evolves from outcomes; Claude's skills require authoring

### Where Claude Wins (in reality)
- **It actually exists and works today**
- Scale: handles millions of users at production reliability
- Tool integration: rich real-world action capability (files, web, bash, APIs)
- Parallelism: subagent dispatch for concurrent independent reasoning
- Context: 1M tokens enables full codebase reasoning in a single turn
- Empirically measurable, improvable, and auditable behavior

---

## Part 6: Summary Verdict

**Psyche is the better architectural vision for agents that genuinely improve over their lifetime.**
**Claude is the better real-world system for immediate capable production use.**

They solve fundamentally different problems:
- Psyche asks: *"How should an agent learn to decide better across its lifetime?"*
- Claude asks: *"How can a model be helpful, harmless, and honest right now?"*

### Core Insight from Psyche Worth Adopting

Psyche's most valuable contribution is the distinction between **memory** (storage of past events) and **judgment** (how past events change future decision-making). Current AI systems — including Claude — conflate these. Adding more memory does not produce better judgment unless there is a mechanism for experience to change decision thresholds, pattern weights, and retrieval priorities.

### Recommended Synthesis

The highest-value path forward is to implement Psyche's three most critical innovations **on top of** Claude's existing infrastructure:

1. **MEMORIA correction chains** — when memory is updated, preserve the old belief with lineage, not silent replacement
2. **COR Dream Pass** — async background consolidation of experience into candidate interpretations, with verification gates before adoption
3. **ANIMA versioned governance** — explicit version history for identity/value changes, with bounded drift constraints

These three mechanisms, layered onto Claude's tool-use, subagent, and skills infrastructure, would produce a system with both Psyche's learning architecture and Claude's real-world capability.

---

*Analysis performed by Claude (claude-sonnet-4-6, 1M context) on 2026-04-04 using WebFetch on the public repository.*
