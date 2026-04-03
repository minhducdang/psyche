# Bane

**Most agents can complete a task. Bane is about what happens after the task changes the agent.**

It is a model for agents that carry consequences forward: they remember what mattered, change how they judge, form stronger instincts, and stop repeating the same mistake as if it were new.

Leonardo da Vinci already separated reception, judgment, memory, action, and animating purpose into distinct faculties. Bane starts there because modern agent systems keep rediscovering those same functions in fragments; his map gives each one a clear home.

---

## Architecture

![Bane Architecture](docs/assets/bane-architecture.svg)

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

When an agent runs multiple simultaneous threads of work, each thread judges in isolation. Coherence is not achieved by messaging. It is achieved by shared predictive state: each thread publishes what it currently believes, what it is testing, and what it expects next — with a mandatory TTL. A stale model of a sibling thread creates false confidence. It is treated as absent.

→ [Full coherence model with diagrams](docs/coherence.md)

---

## Status

Core architecture specified and implemented. Observable metrics for long-term perceptual attunement are the next research area.

---

*Grounded in Leonardo da Vinci's notebooks. Extended by predictive coding, constructive episodic simulation, expertise research, and cognitive science.*
