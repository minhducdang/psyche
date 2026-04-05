# Psyche

**The first open framework where AI agents learn from experience by changing how they judge — not just what they remember.**

---

## The Problem

*Why does my AI make the same mistake twice?*

*Why do I have to re-explain myself every time I open a new conversation?*

*Why does my AI feel sharp in one session and confused in the next?*

*Why doesn't it get better at its job — the way my team does?*

These aren't configuration problems. They're not bugs you can fix with a better prompt.

They happen because current AI agents have no mechanism for experience to become judgment. They can store what happened. They cannot change how they decide next time.

**Psyche is built to change that.**

Most agent frameworks help AI remember. Psyche helps AI learn the way humans do: by testing what it knows against reality, correcting what's wrong, and changing how it decides next time.

---

## How

Psyche is a framework for AI agents that carry experience forward. Not just memory — genuine growth: agents that develop judgment over time, hold a real identity when instructions run out, regulate their behavior through emotional signal, and coordinate across simultaneous sessions without losing coherence.

Leonardo da Vinci already mapped the distinct faculties that make this possible — reception, judgment, memory, action, and animating purpose — as separate organs of mind. Psyche starts there because modern agent systems keep rediscovering those same functions without a unified architecture; his map gives each one a clear home.

---

## Design Philosophy

Psyche deliberately contains no implementation code.

Technologies evolve — storage engines, retrieval systems, model providers, and scheduling frameworks change rapidly. A framework that prescribes specific tools becomes outdated within months.

Psyche specifies responsibilities and contracts. What each layer must do, what boundaries it must respect, and what contracts it must honor with adjacent layers. How those responsibilities are fulfilled — which database, which embedding model, which scheduler — is your decision, made against your constraints, at the time you build.

This means an AI agent reading this framework should be able to map the contracts to its own system and make implementation choices against its own constraints. The contracts tell you what to build. The technology choices are yours.

---

## Architecture

![Psyche Architecture](docs/assets/bane-architecture.png)

---

## The Six Layers

| Layer | Role |
|-------|------|
| **Anima** | The agent's persistent identity — what it values, what it refuses, and what it is trying to become |
| **Senso Comune** | The judgment layer where the present situation, recalled experience, and identity are weighed into a decision |
| **Imprensiva** | The intake layer that assembles the current situation before judgment begins |
| **Memoria** | Experience stored in three tiers so the agent can retain the recent, the durable, and the distilled |
| **Nervi** | Learned action patterns that stop requiring full deliberation once experience has been absorbed |
| **Cor** | The scheduled cadence that consolidates memory, runs reflection, and keeps the system coherent over time |

→ [Full layer reference with AI primitive mappings](docs/layers.md)

---

## The Growth Cycle

Experience becomes capability through a five-stage cycle:

**Impression → Dream → Verification → Adoption → Renewed Impression**

A fact stored in memory is not a lesson learned. Adoption requires three things: the agent notices more, judges faster, and needs less conscious effort in this kind of situation.

→ [Full growth cycle with diagrams](docs/growth-cycle.md)

---

## Emotional Modulation

Emotion is not decoration. It is the mechanism by which past experience shapes present judgment. Seven emotional states — curiosity, fear, confidence, doubt, passion, frustration, boredom — each regulate specific parameters in the growth cycle. Fear stored from a past failure is retrieved when the pattern recurs; it tightens verification before the agent commits. Verification corrects miscalibrated fear. Adoption recalibrates it permanently.

→ [Full emotional modulation reference](docs/emotional-modulation.md)

---

## Inter-Agent Coherence

When an agent runs multiple simultaneous threads of work, each thread judges in isolation. Coherence is not achieved by messaging. It is achieved by shared predictive state: each thread publishes what it currently believes, what it is testing, and what it expects next — with a mandatory expiry. A stale model of a sibling thread creates false confidence. It is treated as absent.

→ [Full coherence model with diagrams](docs/coherence.md)

---

## Status

Core architecture specified. Public reference implementation in progress.

→ [How to measure whether Psyche is working](docs/evaluation.md)

**Known open problems:**
- **Observable adoption metrics** — the adoption test ("notices more, judges faster, needs less conscious effort") is behavioral, not quantitative. Measuring whether later behavior is actually better than earlier behavior requires instrumentation not yet specified. This is the next research area.
- **Impression force calibration** — weight coefficients in the composite score are implementation-specific. Equal weights are a reasonable starting point; tuning requires behavioral data from your specific domain.
- **Reference implementation** — a public implementation demonstrating the full cycle (Impression → Dream → Verification → Adoption) is in progress.

---

## Getting Started

**Read in this order:**

1. This README — what problem Psyche solves
2. [docs/layers.md](docs/layers.md) — the six responsibilities and what each layer must do
3. [docs/growth-cycle.md](docs/growth-cycle.md) — what "learning" means in this framework
4. [docs/emotional-modulation.md](docs/emotional-modulation.md) — emotion changes the loop mechanically, not decoratively
5. [docs/coherence.md](docs/coherence.md) — multi-session behavior is part of the architecture, not an add-on
6. [docs/layers/senso-comune.md](docs/layers/senso-comune.md) — the first concrete contract; start here before building anything
7. [docs/layers/memoria.md](docs/layers/memoria.md) — judgment without revisable memory will be implemented wrong
8. Remaining layer guides: [Anima](docs/layers/anima.md) · [Imprensiva](docs/layers/imprensiva.md) · [Nervi](docs/layers/nervi.md) · [Cor](docs/layers/cor.md)

**Build in this order:**

1. **Senso Comune** — implement the judgment contract (`ImpressionPacket → JudgmentRecord`). Stub `ImpressionPacket` as a raw string for now. Nothing else works without a judgment layer. Establish one rule from day one: SC proposes memory writes via `memory_write_intent`; SC does not write to memory directly. This boundary is hard to retrofit.
2. **Imprensiva** — define `ImpressionPacket` properly and wire it to SC. Retire the stub. Build the input contract before the consumer needs it.
3. **Memoria** — implement the three-tier store. Include `supersedes_id` and `superseded_by_id` from day one — correction chains cannot be added to an append-only store without rebuilding it. Memory without correction is a log, not experience.
4. **Cor** — implement the Dream pass (isolated, not inline) and the working-memory cleanup cadence. Without Cor, experience accumulates but never consolidates.
5. **Nervi** — implement trigger-to-pattern routing. This is how Cor's consolidation work shows up in the agent's behavior.
6. **Anima** — implement the identity layer last, once you understand what values actually govern in your specific context.

**The minimum viable Psyche:** a judgment layer that reads prior memory, writes revisable memory, and can mark a correction on the next turn. Without the correction piece, the agent remembers — but it does not yet learn.

**Cold start:** A new agent cannot learn from experience until it has some experience to draw from. Early behavior will reflect its starting identity more than past learning. The first set of interactions creates short-term memory; the first consolidation cycle turns that into usable experience.

**Before building all six layers:** Prove value first. A simple RAG + tool-calling + evaluation loop can demonstrate whether the judgment-growth loop produces measurable improvement in your domain. Build Senso Comune and Memoria first. If the agent behaves measurably better after repeated use than it did at the beginning, extend to the remaining layers. Psyche's ambition is high — scope your MVP to match what you can validate.

**The observable signal you are building toward:** the agent responds differently to the same situation on turn 100 than it did on turn 1, in a way that was not explicitly programmed. If that is not happening, you have built a logging system. Keep building.

---

*Grounded in Leonardo da Vinci's notebooks. Extended by predictive coding, constructive episodic simulation, expertise research, and cognitive science.*

---

## Benchmark Results

We benchmarked Psyche's structured correction chain against flat semantic memory retrieval (mem0-equivalent) on 98 belief-revision-sensitive tasks across four mistake classes: API contract (AC), policy correction (PC), boundary reasoning (BR), and fact supersession with downstream consequences (FS).

**Setup:** Both conditions used the same task set, same LLM, same instrumentation, and isolated memory stores. Condition C used Psyche's correction chain (structured records with `belief_id`, `supersedes_id`, active/inactive state, prompt-conditioned retrieval). Condition D used flat semantic memory retrieval with equivalent context window and system framing.

**Results (98 episodes, parity-restored harness):**

| Metric                         | Psyche (C) | Flat memory (D) |
| ------------------------------ | ---------- | --------------- |
| Success rate                   | 86.7%      | 75.5%           |
| Repeated mistake rate          | 13.4%      | 25.5%           |
| Verification burden            | 1.31       | 1.56            |
| Avg attempts to pass           | 1.05       | 1.09            |
| BR success (belief revision)   | 75%        | 62%             |
| FS success (fact supersession) | 72%        | 44%             |

The largest advantage appeared on belief-revision and fact-supersession tasks — exactly the classes where old beliefs must be actively superseded rather than merely retrieved alongside new information. Flat memory retrieval could surface relevant prior information but produced worse final decisions when competing memories lacked explicit supersession state.

**Scope:** Single task set, single domain, self-run benchmark, 98 episodes. This result supports the correction-chain mechanism; it is not a general claim that Psyche outperforms all memory systems in all domains.

→ [Full benchmark report and raw data](https://github.com/cuihuibot/buddy-team/tree/main/projects/psyche-eval-001/report)
