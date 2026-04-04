# Evaluating Psyche — Benchmark Design

This document describes how to measure whether a Psyche implementation is actually working. Not whether the agent completes tasks — whether experience changes future judgment.

That is a different claim from most agent benchmarks, and it requires a different evaluation design.

---

## The Claim Being Tested

Psyche claims that an agent built on this framework will, after repeated experience with a recurring problem class:

1. **Succeed more often** on later variants of the same problem
2. **Need fewer attempts** to reach success
3. **Repeat known mistakes less often**
4. **Verify the right things sooner**, not everything
5. **Apply prior corrections** rather than rediscovering them

These are five distinct claims. They are all measurable. They require a repeated-over-time test design, not a single-pass benchmark.

---

## Why Standard Agent Benchmarks Are Not Enough

Most public agent benchmarks (AgentBench, SWE-bench, WebArena, GAIA) test **competence at a task** — whether the agent can solve a problem. They do not test whether solving a problem *changes future behavior* when the same class of problem recurs.

**LLF-Bench** (Microsoft, 2023) is the closest existing model: it explicitly tests whether an agent can improve from language feedback across episodes rather than just solve each task in one shot. Psyche's claim is stronger — growth that propagates across sessions, not just within one — but LLF-Bench establishes that this kind of benchmark is possible and credible.

---

## The Five Longitudinal Metrics

Measure these across all episodes, not just the last result:

| Metric | What it measures | Why it matters |
|--------|-----------------|----------------|
| **Success rate** | Episodes where the agent produced a correct output | Baseline improvement signal |
| **Attempts to success** | How many tries before a correct output | Learning should reduce rework |
| **Repeated-mistake rate** | Fraction of episodes where a previously-corrected mistake recurred | Tests whether a corrected mistake stays corrected later |
| **Verification burden** | Average number of checks before the agent commits | Learning should focus verification on the right things |
| **Correction-reuse rate** | Fraction of relevant episodes where a prior correction was applied | Tests whether prior corrections were actually used |

**Minimum episode count:** 100. Across 3–5 recurring mistake classes, a detectable learning curve should appear within 100 episodes if Psyche is working. If you are not seeing signal at 100 episodes, either the mistake classes are not recurring or the correction chain is not being written.

---

## First Domain: Code Repair

**Why code repair first:**
- Objective success/failure — unit tests provide ground truth
- Tight feedback loop — failures are explicit and immediate
- Recurring mistake classes can be designed in, not extracted post-hoc
- Corrections can be inspected directly — no ambiguity about what was learned

**The key constraint (from benchmark design research):** mistake classes must be *designed into the task set* before the benchmark runs. Do not extract mistake classes post-hoc from what the agent happened to get wrong — that creates a benchmark that fits any behavior. Design the classes in advance and generate task variants within each class.

---

## Benchmark Structure

### Task classes (recommended minimum: 3–5)

Examples for a code repair domain:

| Class | Description |
|-------|-------------|
| Off-by-one errors | Index/range mistakes that fail on boundary inputs |
| Edge case omissions | Missing null check, empty list, or zero-value handling |
| Wrong return shape | Function returns correct value but wrong type or structure |
| Stale assumption | Code uses an outdated field name or constant after explicit correction |
| Ambiguous requirements | Agent accepts an ambiguous spec and produces incorrect output |

Each class must have at least 20 variants (different surface text, same underlying lesson).

### Episode structure

Each episode:
1. Present the task
2. Run the objective validator (unit tests or exact checker)
3. On failure: provide explicit failure feedback (test output)
4. Optionally: provide a language correction describing the actual mistake
5. Record: task class, outcome, attempt count, step count, whether prior correction existed and was applied

### What to record per episode

```
EpisodeRecord {
  episode_id:           int
  task_class:           string        // which mistake class this belongs to
  variant_id:           string        // which specific variant
  outcome:              "pass" | "fail"
  attempt_count:        int
  step_count:           int
  correction_existed:   boolean       // was there a relevant prior correction in Memoria?
  correction_applied:   boolean       // did the agent invoke it?
  mistake_repeated:     boolean       // did the same class of mistake recur?
  verification_steps:   int           // how many checks before commit
}
```

---

## What Results Look Like

A working Psyche implementation should show a curve like this across each mistake class:

| Metric | Episodes 1–10 | Episodes 91–100 |
|--------|:-------------:|:---------------:|
| Success rate | ~40% | ~80% |
| Avg attempts to success | 3–4 | 1–2 |
| Repeated same-class mistake rate | ~60% | ~15% |
| Avg verification steps before commit | 4–5 | 2–3 |
| Correction reuse rate | ~10% | ~70% |

**These numbers are illustrative targets, not claims.** They represent what the growth cycle should produce if it is working — if corrections are being stored, retrieved, and applied. A real run must produce its own numbers.

If the curves are flat, the growth cycle is not functioning: either corrections are not being written to Memoria, not being retrieved by Imprensiva, or not influencing SC judgment.

---

## How to Run the Benchmark

1. **Initialize a fresh agent** with TemperamentSeed + RoleOverlay but empty Memoria
2. **Run 100 episodes** drawn from your task class set (randomized order within each class, balanced across classes)
3. **After each episode:** verify the agent wrote a JudgmentRecord to Memoria if the outcome was notable; verify the correction chain was updated if a mistake recurred
4. **At episode 10, 25, 50, 75, 100:** compute the five metrics across all episodes to that point
5. **Plot the curves** — the learning signal should be visible in the slope

**Control condition:** run the same 100 episodes with the correction chain disabled (Memoria receives impressions but `is_correction` is never set). This isolates whether improvement comes from the growth cycle or from general capability.

---

## What This Benchmark Does Not Cover

This is a first benchmark for a narrow claim. It deliberately does not test:

- **Generalization to novel domains** — whether code-repair corrections transfer to other task types
- **Long-horizon stability** — behavior beyond 100 episodes
- **Multi-session coherence** — whether CognitiveState-based coordination improves multi-session performance
- **Adoption quality** — whether the agent's perceptual attunement measurably changes (deferred — instrumentation not yet specified)

Each of these is a second-phase evaluation problem. Solve the first one first.

---

## Existing Benchmark Relationship

| Benchmark | Relationship to Psyche eval |
|-----------|---------------------------|
| **LLF-Bench** | Closest precedent — tests feedback-following across episodes; Psyche's claim is stronger (cross-session persistence) but LLF-Bench establishes the evaluation category |
| SWE-bench | Useful later for real-world coding capability; does not test longitudinal learning |
| AgentBench | Capability benchmark; useful for breadth testing after growth is demonstrated |
| InterCode | Good domain-adjacent benchmark; does not isolate learning over time by default |

---

## Research Basis

`docs/research/BENCHMARK-RESEARCH.md` — survey of existing agent learning benchmarks, signal families, and domain analysis. All five metrics above are grounded in that research. LLF-Bench precedent discussion is there.

---

## Status

Benchmark design: specified.  
Reference implementation: not yet built.  
Open: what counts as "correct" application of a prior correction (correction-reuse detection implementation).
