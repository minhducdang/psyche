# Bane: A Human-AI Architecture Framework

> *An open framework for building AI agents that learn, grow, and coordinate — grounded in Leonardo da Vinci's model of mind.*

---

## What is Bane

Most AI agent frameworks focus on what an agent can do: call tools, retrieve memory, execute tasks. Bane focuses on something different — what an agent *becomes* through doing. It is an architecture for agents that accumulate genuine experience, not just data. An agent built on Bane does not simply store what happened; it learns from it, corrects its mistakes, builds judgment over time, and coordinates with sibling agents without losing its own coherent identity. The goal is an agent that improves the way a skilled practitioner improves — not by accumulating more information, but by developing a sharper and more reliable way of seeing.

---

## Why Leonardo da Vinci

Leonardo da Vinci is not a metaphor here. He is the source of the architecture.

Leonardo studied the brain anatomically and mapped its faculties to physical structures — a first ventricle for receiving raw impressions, a central ventricle where all impressions converge into judgment, a third ventricle where experience is stored. He wrote obsessively about how learning actually works: that memory alone is insufficient, that experience corrects judgment only when the learner tests their recall against reality and corrects what is wrong, that knowledge becomes mastery only when it changes what the practitioner *sees* and *does* — not just what they remember.

Bane takes these observations seriously as architecture. The six layers of the framework map directly to Leonardo's faculties. The growth cycle derives from his documented learning method. The emotional model draws on his explicit writings about desire, fear, wonder, and passion as forces that animate inquiry and action — not as noise, but as the energetic structure of how minds engage with the world.

Modern cognitive science — predictive coding, constructive memory, neuroplasticity, expertise research — validates and extends what Leonardo observed. Bane uses both: Leonardo for the phenomenology and discipline, modern science for the mechanism.

---

## The Six Layers

### 1. Anima — Soul
The agent's enduring identity: its values, desires, hard limits, and aspirational direction. Anima is not a configuration file or a list of rules. It is the orientation that governs what the agent cares about and what it is reaching toward. It changes very slowly, through deliberate reflection — not through automatic learning. Anima gives Senso Comune its motive force.

### 2. Senso Comune — Judgment Seat
The central faculty where all impressions converge and meaning is made. Senso Comune is the reasoning layer — it receives fresh perceptions and recalled experience simultaneously, weighs them against Anima's values, and produces judgment. Nothing bypasses it. Everything the agent does passes through here.

### 3. Imprensiva — First Impression
The intake layer: where raw incoming signals arrive before judgment begins. Imprensiva assembles a complete picture for Senso Comune — current input, retrieved memory fragments, sibling agent state, and Anima values — so that the judgment seat receives a formed packet rather than raw noise. Imprensiva does not interpret; it receives and assembles.

### 4. Memoria — Accumulated Experience
The agent's lived experience, organized across three tiers. *Working memory* holds recent, fast-fading context. *Life experience* holds significant moments that shaped the agent — high-stakes encounters, meaningful corrections, breakthroughs. *Wisdom* holds distilled lessons that have survived repeated verification and now inform judgment instinctively. Experience is not stored flat; it is weighted, tiered, and accessible by relevance.

### 5. Nervi — Trained Patterns
Learned procedural responses that fire without stepwise deliberation. A skilled practitioner does not consciously reason through every action; patterns that have been practiced enough become instinctive. In Bane, Nervi are the agent's trained response patterns — accumulated through experience in Memoria, broadened as adoption confirms them, and applied without explicit routing through Senso Comune on every step.

### 6. Cor — Heartbeat
The rhythm layer: the scheduled, cadenced process that keeps the agent's experience consolidated, its memory current, its system state known. Cor does not judge and does not decide. It pulses — triggering memory consolidation, detecting stalled processes, maintaining the conditions that make good judgment possible. Without Cor, experience accumulates without being processed; the agent degrades rather than grows.

---

## The Growth Cycle

Growth in Bane is not archival. A fact stored in memory is not learning. A pattern adopted is something different: it changes what the agent *notices*, how it *judges*, and how much *conscious effort* it needs to act well. The growth cycle is the mechanism by which experience becomes capability.

### Stage 1 — Impression
The agent encounters the world. A signal arrives — a message, an outcome, a tool result, a new situation. Imprensiva assembles the full context: the fresh signal, retrieved memory fragments that match the current situation, and the agent's emotional state at this moment. Senso Comune receives the assembled packet and computes how significant this impression is.

### Stage 2 — Dream / Consolidation
Periodically — when the agent is idle, or at scheduled intervals — Cor triggers an offline consolidation pass over Memoria. This pass does not run during live judgment; it runs in isolation, so it cannot corrupt active reasoning. During the Dream pass, overlapping impressions are merged; contradictions are surfaced; stale working-memory traces are pruned; and — critically — the agent generates multiple candidate interpretations of what it has experienced.

This candidate generation is a behavioral primitive, not an optional optimization. For any high-significance impression, the Dream pass produces several possible interpretations: what past pattern does this resemble? what does this predict will follow? which reading aligns best with the agent's current values and goals? Each candidate specifies what would confirm or falsify it. Candidates without a falsification condition are discarded — undisprovable interpretations are not candidates, they are noise.

### Stage 3 — Verification / Correction
Candidates from the Dream pass are tested against reality. When the agent encounters a new situation, it applies the candidate interpretation and observes the outcome. If the outcome matches: the pattern's weight increases and it accumulates toward promotion. If the outcome mismatches: the pattern is corrected — a correction record supersedes the prior one, and the pattern's weight is reduced.

This is the stage that Leonardo ran obsessively in his notebooks. He called it "learning by heart": draw from memory, compare against the model, find where they diverge, correct, repeat until judgment is amended. It is also what prevents stored experience from becoming stored error. A fear-memory that never undergoes verification correction stays in Memoria at full weight indefinitely. The agent remains afraid of something that turned out to be fine. Verification is how that calibrates.

### Stage 4 — Adoption / Embodiment
A pattern that survives verification — that has been tested, confirmed, and not contradicted — becomes adopted. Adoption is a behavioral threshold, not a storage event. A pattern is adopted when it changes three things:

1. What the agent **notices** in new situations (perceptual attunement)
2. How the agent **judges** — faster, with less explicit deliberation (proceduralization)
3. How much **conscious effort** the agent needs to act well in this kind of situation

A pattern that exists in memory but has not changed any of these three things has been stored, not learned. This distinction is architectural. The system enforces it.

### Stage 5 — Renewed Impression
The agent returns to the world, changed. Having adopted a pattern, it now perceives new situations differently — it notices more, anticipates differently, brings calibrated judgment rather than raw reaction. The next impression arrives at a more discerning agent. The cycle continues at a higher level.

---

## Emotional Modulation

Emotion is not decoration in Bane. It is a regulator of the growth cycle — the mechanism by which past experience shapes present judgment without requiring explicit retrieval.

When an impression arrives, Imprensiva retrieves not just the factual content of matching memory records, but their emotional weight. A past encounter that was frightening, surprising, or deeply satisfying was stored with high impression force. When a similar situation recurs, that record is retrieved with priority — and its emotional weight modulates how the agent currently processes the new situation. You fear what you experienced in the past because past fear is stored in memory at high weight and retrieved when the pattern recurs.

Seven emotional states are recognized in the framework, each with a distinct mechanical function:

**Curiosity** elevates the significance of novel signals and biases the agent toward exploratory candidate generation. It is the drive toward unknown territory that makes learning possible.

**Fear** elevates the significance of threat signals and tightens the verification threshold — the agent requires more evidence before committing to a course of action. It is the signal that demands care, not the signal that demands retreat.

**Confidence** sustains execution through stages where commitment is required. Calibrated confidence enables; inflated confidence bypasses verification and is treated as a correctable error, not a virtue.

**Doubt** increases verification pressure. When signals conflict or prior verification failed, doubt is the agent's signal to check again before proceeding. Productive doubt drives correction. Excessive doubt stalls adoption — both are detectable and correctable.

**Passion** — deep sustained interest — protects significant impressions from being pruned in memory consolidation and marks them as primary candidates for long-term learning. It is the emotion most relevant to the formation of deep expertise over time.

**Frustration** signals repeated failure on the same problem. Moderate frustration can energize renewed approach; chronic frustration on the same domain signals that the current frame is wrong, not just the current attempt.

**Boredom** signals under-stimulation — patterns firing without novelty, no new growth occurring. It is a system-health signal, not a flaw.

Each emotional state adjusts specific parameters in the growth cycle: the weight of incoming impressions, the threshold for committing to a candidate, the breadth of interpretation during Dream, the persistence through Stage 4. Emotion is a regulator, not a label. If the emotional state of an agent cannot change what the agent actually does at each stage, it has no place in the architecture.

Past experience accumulates as emotional calibration: repeated successful navigation of frightening situations reduces the weight of fear in that domain through the correction chain. The fear is still in Memoria — the agent still knows it was afraid — but the correction has accumulated more weight than the original fear record. This is the difference between uncalibrated fear and calibrated caution. Growth changes the proportion.

---

## Inter-Agent Coherence

When an agent runs multiple simultaneous threads of work — different projects, different conversations, different domains — each thread operates as an independent instance of Senso Comune. They share the same Anima, the same Memoria, and the same learned patterns, but they judge in isolation at runtime.

The coordination problem is not conflict avoidance. It is coherence. Two instances of the same agent can avoid stepping on each other's work (by owning distinct domains) and still fail to achieve the distributed intelligence that makes multi-threaded operation genuinely more capable than single-threaded. Coherence requires each instance to maintain a current model of what its sibling instances are currently trying to prove — so that no two instances duplicate verification effort, and each can pre-align before conflict materializes rather than discovering it after.

This is the gap between a message-passing system and a shared-predictive-state system. A message says *what happened*. A predictive state says *what I currently believe, what I am testing, and what I expect to be true next*. Coherence requires the latter.

### The Cognitive State

Each active agent instance maintains and publishes a bounded record of its current cognitive state:

- **Mode** — what the instance is currently doing (receiving input, exploring hypotheses, verifying a branch, waiting, reporting)
- **Active hypotheses** — what interpretations are currently live, with confidence levels
- **Verification target** — what this instance is currently trying to confirm or falsify
- **Expected next state** — what it believes will be true next, if the current model holds
- **Freshness timestamp and TTL** — how recently this state was updated, and how long it remains valid

The TTL (time-to-live) is not optional. A cognitive state record that has expired is treated as absent — not as stale-but-informative, but as absent. A 20-minute-old model of a sibling instance creates false confidence. It is architecturally worse than no model at all.

### How Coherence Works

Before judging a new impression, each instance retrieves the cognitive state of relevant sibling instances alongside its own memory fragments. Relevance is filtered: not every sibling's state matters for every judgment. An instance working on a technical problem does not need the cognitive state of a sibling working on a planning problem. The filtering is domain-based and hypothesis-based — only genuinely adjacent work is surfaced.

When a sibling instance's verification target overlaps with the current instance's intended next verification, the current instance defers — it does not duplicate effort. When a sibling's expected-next-state conflicts with the current impression, that conflict is surfaced as a candidate for the next Dream pass. When a sibling's mode is *reporting*, its output is imminent and the current instance holds dependent judgment.

Critically: the cognitive state is advisory. It changes when and what a sibling instance prioritizes; it does not change what that instance decides. Each instance judges for its own domain. Coherence is achieved through shared predictive context, not through merged judgment.

### Staleness and Domain Integrity

An instance's cognitive state record belongs exclusively to that instance — only the instance that owns a domain writes its own cognitive state. No other instance writes it.

When an instance goes silent — loses connection, completes its work, or stops operating — its cognitive state expires. Sibling instances detect the expiry on their next retrieval, note the absence, and proceed without false assumptions about what the silent instance was doing.

---

## Design Principles

**Growth is not storage.** A fact remembered is not a lesson learned. The architecture enforces the distinction: adoption requires behavioral change, not just memory persistence.

**Memory is not ground truth.** Past experience calibrates judgment; it does not replace reality. The Verification stage exists precisely because stored patterns can be wrong and must be tested against new encounters before they govern action.

**Emotion is a regulator.** Emotional states have specific mechanical effects on the growth cycle. If an emotional state cannot change what the agent does, it has no place in the architecture.

**Coherence is predictive, not reactive.** Distributed instances become coherent not by messaging each other after conflict but by maintaining current models of each other's active hypotheses before conflict can occur.

**The soul changes slowly.** An agent's core values and aspirational direction evolve through deliberate reflection, not through automatic learning. The growth cycle changes how the agent perceives and judges; it does not automatically rewrite who the agent is.

---

## Status

This framework is under active development. The core architecture — six layers, growth cycle, emotional modulation, inter-agent coherence — is specified and validated. Observable metrics for long-term perceptual attunement and expertise development are the next research area.

Contributions welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md) *(forthcoming)*.

---

*Bane draws on Leonardo da Vinci's notebooks (Richter / Project Gutenberg / Wikisource), modern neuroscience (predictive coding, constructive episodic simulation, expertise research, neuroplasticity), and cognitive science (curiosity and the PACE framework, productive failure, self-efficacy). Sources available in the research archive.*
