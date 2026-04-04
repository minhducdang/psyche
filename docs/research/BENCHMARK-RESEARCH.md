# BENCHMARK-RESEARCH — Existing Agent Learning Benchmarks and Evaluation Frameworks

**Date:** 2026-04-04  
**Scope:** survey of existing agent benchmarks with a specific focus on *learning over time* rather than single-pass task solving  
**Question:** what already exists, what signals count as “the agent got better,” and what is the simplest convincing first benchmark for Psyche?

---

## Executive Summary
Most well-known agent benchmarks are **interactive competence benchmarks**, not **learning-over-time benchmarks**. They test whether an agent can solve multi-step tasks in realistic environments, but usually evaluate each task as a fresh episode with no requirement that mistakes, corrections, or repeated task classes change the agent’s future behavior. In that sense, AgentBench, SWE-bench, WebArena, OSWorld, GAIA, ALFWorld, InterCode, and ToolBench are mostly *single-pass or per-task competence tests*, even when the tasks themselves are multi-turn.

The clearest learning-specific benchmark family identified in this scan is **LLF-Bench** (Learning from Language Feedback Benchmark). It is explicitly designed to evaluate whether an agent can **interactively learn from language feedback** across episodes rather than just solve a task in one shot. That makes it the strongest existing conceptual neighbor to Psyche’s growth claims.

For Psyche’s first public benchmark, the best first domain is probably **unit-testable code repair / transformation with repeated mistake classes and explicit correction feedback**, rather than a full web/computer environment. It is easier to make measurable, reproducible, and compelling. A strong minimal benchmark would show that after repeated exposure and correction, the agent:
1. succeeds more often on the same task class,  
2. needs fewer attempts or verification loops,  
3. repeats known mistakes less often, and  
4. stores correction lineage that can be inspected.

That would be much more persuasive than another one-shot leaderboard number.

---

## 1) What existing benchmarks evaluate AI agent learning over time?

## Key distinction: interactive ≠ learning benchmark
A benchmark can be:
- **multi-turn** (the agent takes many steps within one task)
- **interactive** (the environment gives feedback)
- **execution-based** (success is checked by environment or tests)

…without actually testing **learning over repeated exposures**.

For Psyche, the relevant question is stricter:
> Does the benchmark test whether an agent changes future behavior after feedback, correction, or repeated task-class exposure?

That is a much smaller set.

---

## AgentBench
**What it is:** multi-environment benchmark for LLM agents with tasks like web, OS, knowledge graph, database, shopping, and embodied/text environments.  
**What it measures:** task success / completion status, instruction following, interaction failures, time-limit issues, multi-turn agent ability.  
**Does it measure learning over time?** **No, not by default.**

### Why not
AgentBench is about breadth of agent competence across environments. It evaluates whether an agent can solve a task within an episode. It does not, in its core benchmark definition, require the agent to improve across repeated similar tasks because of prior corrections or memory formation.

### Relevance to Psyche
Useful as a **capability benchmark** after Psyche is implemented, but weak as a first proof of “the growth cycle produces learning.”

---

## SWE-bench
**What it is:** real-world software issue benchmark where the model/agent must generate a patch that resolves a GitHub issue.  
**What it measures:** issue resolution / patch correctness via execution-based evaluation.  
**Does it measure learning over time?** **No, not inherently.**

### Why not
SWE-bench evaluates whether a model can solve each issue instance. Even if agents do iterative debugging inside a task, the benchmark does not ask whether a previous error changes future performance on related issue classes.

### Relevance to Psyche
Very useful as a later **external validation domain** if Psyche develops strong coding behavior, but not ideal as the first proof of longitudinal learning.

---

## WebArena
**What it is:** realistic web environment for autonomous agents.  
**What it measures:** end-to-end task success on realistic web tasks.  
**Does it measure learning over time?** **No, not in its core design.**

### Why not
WebArena is highly valuable for web-agent realism, but its benchmark logic is still task success per scenario. It does not focus on whether corrections on one task improve later performance on recurring web patterns.

### Relevance to Psyche
Good later stress-test for generalization and interactive behavior, but too complex and noisy for first proof of growth-cycle learning.

---

## OSWorld
**What it is:** real computer environment benchmark with execution-based evaluation across many OS/application tasks.  
**What it measures:** task completion in open computer-use environments.  
**Does it measure learning over time?** **Not primarily.**

### Important nuance
OSWorld’s site explicitly mentions “interactive learning,” but the benchmark itself is mainly positioned as an environment for evaluating open-ended computer tasks. The public benchmark still primarily reports task performance, not repeated-exposure learning curves.

### Relevance to Psyche
Very strong eventual realism benchmark; poor first benchmark for isolating growth effects because there are too many confounds.

---

## GAIA
**What it is:** benchmark for general AI assistants with realistic, tool-using, web-browsing tasks.  
**What it measures:** accuracy on question/task solving, difficulty-tiered.  
**Does it measure learning over time?** **No.**

### Why not
GAIA is a broad assistant capability benchmark. It measures whether the system can solve varied questions and tasks, not whether it improves from repeated errors or repeated class exposure.

### Relevance to Psyche
Useful later as a general-assistant capability check; not a growth benchmark.

---

## ALFWorld
**What it is:** aligned text and embodied environment for interactive learning/policy development.  
**What it measures:** success on household action tasks, often in learning or policy-learning settings.  
**Does it measure learning over time?** **Sometimes in training setups, but not as a standard “memory/correction propagation” benchmark for agents.**

### Important nuance
ALFWorld comes from an RL/interactive-learning tradition, so it is closer to true learning than most of the benchmarks above. But the benchmark itself is usually used to assess policy learning or generalization in an environment, not whether a language-based agent’s remembered corrections alter future judgment in a transparent, inspectable way.

### Relevance to Psyche
Conceptually relevant, especially if Psyche later wants embodied or text-world evaluation. But less direct for the public claim “experience becomes judgment” unless heavily adapted.

---

## InterCode
**What it is:** benchmark for interactive coding with execution feedback.  
**What it measures:** success rate on interactive coding environments such as bash, SQL, Python, CTF, and software engineering tasks.  
**Does it measure learning over time?** **No, not by default.**

### Why not
InterCode captures within-task interaction and error correction, which is valuable. But across-task learning is not the main object of measurement.

### Relevance to Psyche
Strong candidate domain-wise because execution feedback is explicit and measurable. But as released, it is mostly a competence benchmark, not a longitudinal learning benchmark.

---

## ToolBench
**What it is:** tool-use benchmark and platform for evaluating tool-learning / tool-use capability.  
**What it measures:** pass rate, win rate, tool-call quality, evaluator-based performance.  
**Does it measure learning over time?** **Not really.**

### Important nuance
Despite its name and ecosystem language around “tool learning,” the benchmark primarily evaluates tool-use competence. Stability work such as StableToolBench focuses on reproducible measurement over time, but not on the agent’s own within-life learning trajectory.

### Relevance to Psyche
Useful later for tool competence, weak as evidence that the growth cycle changes future judgment.

---

## LLF-Bench (important exception)
**What it is:** benchmark explicitly designed to evaluate **interactive learning from language feedback** instead of rewards or expert actions.  
**What it measures:** the ability of an agent to improve behavior based on natural-language feedback across interactive settings.  
**Does it measure learning over time?** **Yes — this is the clearest match found.**

### Why it matters
LLF-Bench is the benchmark in this survey that is actually about learning, not just task performance. It asks whether the agent can use language feedback to change later behavior.

### Why it is still not a full Psyche match
LLF-Bench is the right *direction*, but Psyche’s claim is slightly richer:
- not only learns from feedback,
- but stores correction lineage,
- changes judgment over repeated exposures,
- and can distinguish Impression / Dream / Verification / Adoption roles.

### Relevance to Psyche
This is the most important existing benchmark to cite as a neighbor and partial precedent.

---

## AgentQuest (supporting framework, not core answer)
**What it is:** a modular benchmark framework that can track progress rate and repetition rate in multi-step tasks.  
**What it measures:** progress toward completion and repetition of actions, among other environment-specific metrics.  
**Does it measure learning over time?** **Not directly, but it contributes useful process metrics.**

### Why it matters
AgentQuest is important not because it solves the longitudinal learning problem, but because it surfaces **process metrics** like repetition rate — useful for detecting whether the agent is becoming less stuck or less redundant over time.

### Relevance to Psyche
Useful as inspiration for *how* to measure learning curves, even if it is not itself a direct growth benchmark.

---

## Bottom line
### Benchmarks that are mostly **interactive competence** benchmarks, not learning benchmarks
- AgentBench
- SWE-bench
- WebArena
- OSWorld
- GAIA
- InterCode
- ToolBench

### Benchmarks that are **closer to learning over time**
- ALFWorld (via learning/policy-learning heritage, but not specifically correction-propagation benchmarking for agents)
- **LLF-Bench** (closest direct match)

---

## 2) What observable signals do existing frameworks use for “the agent improved”?

Across the benchmarks and adjacent evaluation frameworks, several signal families recur.

## A. Task success rate
The most common metric by far.

### Examples
- solved / not solved
- success rate over episodes
- pass rate
- accuracy over tasks

### Why it matters
If Psyche claims “the agent learned,” the simplest external signal is:
- success rate on repeated task classes should go up.

### Limitation
Success alone can hide whether improvement came from:
- real learning,
- random variance,
- longer trial-and-error,
- or external scaffold changes.

---

## B. Sample efficiency / token efficiency / attempt efficiency
Many modern leaderboards track cost and attempts, even if not always as the headline learning metric.

### Examples
- number of attempts before success
- number of interaction steps
- total completion tokens / cost
- convergence speed over episodes

### Why it matters for learning
A learned pattern should usually require:
- fewer retries,
- fewer backtracks,
- lower token/step cost,
- faster convergence.

### Recommended Psyche use
Track **success with fewer attempts** rather than success alone.

---

## C. Repetition / looping reduction
This is not always central in standard benchmarks, but frameworks like AgentQuest surface repetition rate explicitly.

### Why it matters
An agent that has learned should repeat failed or irrelevant actions less often.

### Recommended Psyche use
Include:
- repeated known error rate
- repeated command / repeated pattern rate
- duplicate failed branch rate

This is especially good evidence for “corrections propagated.”

---

## D. Generalization from feedback
Learning-specific frameworks like LLF-Bench look for whether language feedback changes future behavior.

### Signals
- improved performance after feedback episodes
- fewer repeated prior mistakes
- better adaptation to related tasks after feedback

### Why it matters
This is closer to Psyche’s “experience changes judgment” claim than raw benchmark score.

---

## E. Robustness / reliability across episodes
Some benchmark ecosystems increasingly emphasize reliability and not just one-best score.

### Signals
- performance over multiple seeds or runs
- stability over time
- less variance in outcome quality

### Why it matters
A system that has learned should ideally become not only better, but more reliable on familiar problem classes.

---

## Recommended observable signal set for Psyche
The strongest “agent improved” bundle would be:
1. **Task-class success rate over repeated exposure**
2. **Attempts-to-success / steps-to-success**
3. **Repeated mistake rate**
4. **Verification burden** (how many checks are needed before safe commitment)
5. **Correction reuse rate** (was a prior correction actually applied?)
6. **Stability/reliability over runs**

That is much stronger than one headline accuracy number.

---

## 3) Is there a standard eval we could build Psyche’s reference implementation against?

The best first domain needs to satisfy:
- mistakes are possible and common
- feedback is explicit
- similar problem classes recur
- success is measurable
- the benchmark can isolate learning from general capability

## Candidate domains

### A. Code generation / code repair with unit tests
**Pros**
- highly measurable
- crisp success/failure
- repeated mistake classes can be constructed deliberately
- corrections can be explicit and inspectable
- easy to compare turn 1 vs turn 100

**Cons**
- coding may bias the benchmark toward code-capable systems
- may be seen as narrower than a general cognitive benchmark

**Assessment**
Best first benchmark domain.

---

### B. Interactive coding environments with execution feedback
This extends A into more realistic settings (closer to InterCode / SWE-bench style).

**Pros**
- still measurable
- better multi-step realism
- natural place for verification loops

**Cons**
- more benchmark complexity
- harder to isolate learning from search/planning skill

**Assessment**
Excellent second-phase benchmark after the minimal one.

---

### C. Text/household environments (ALFWorld-like)
**Pros**
- explicit actions and feedback
- repeated task patterns possible

**Cons**
- less intuitive to outside readers than code tests
- more environmental complexity and custom setup burden

**Assessment**
Good research domain, weaker public proof domain.

---

### D. Web/computer-use environments
**Pros**
- impressive realism
- clearly agentic

**Cons**
- too many confounds
- success variance may reflect environment quirks more than learning
- hard for first public benchmark

**Assessment**
Good later validation, poor first benchmark.

---

### E. Information retrieval / QA with known answers
**Pros**
- easy to score

**Cons**
- too easy to collapse into generic memory retrieval benchmark
- weaker proof that judgment changed rather than recall improved

**Assessment**
Too narrow unless paired with structured correction propagation tasks.

---

## Recommended first benchmark domain
**Code repair / transformation with execution-based validation and repeated mistake classes** is the strongest first benchmark domain for Psyche.

Why:
- objective success/failure
- easy to generate many same-class tasks
- supports explicit correction feedback
- supports measurement of repeated-mistake decline
- directly shows whether stored correction changes future judgment

---

## 4) What would a minimal benchmark look like for Psyche specifically?

The benchmark should demonstrate not just improvement, but improvement that *looks like the growth cycle*.

## Minimal benchmark goal
Show that after repeated experience with a recurring error class, the agent:
- notices the problem faster,
- verifies the relevant thing sooner,
- repeats the mistake less often,
- and solves the task with fewer attempts.

## Recommended benchmark shape

### Task family
Create 3-5 recurring mistake classes, for example:
1. off-by-one logic mistakes
2. incorrect edge-case handling
3. wrong field/shape returned by function
4. stale assumption after explicit correction
5. unsafe acceptance of ambiguous requirements

For each class, generate many variants so the surface text changes while the underlying lesson recurs.

### Episode structure
Each episode should include:
- prompt/task
- objective checker (unit tests or exact validator)
- explicit failure feedback
- optional language correction explaining the real mistake

### Why this works
It creates:
- repeated exposure,
- measurable feedback,
- and a clear way to see whether prior correction affects future cases.

---

## Mapping to Psyche’s growth cycle

### Impression
The agent receives the failing task, test output, or correction feedback.

### Dream
Offline or between-episode consolidation identifies recurring pattern class and candidate generalization.

### Verification
On later tasks, the agent checks the relevant failure class earlier or more directly.

### Adoption
The agent stops making the same class of mistake, or recovers much faster when it appears.

### Renewed Impression
The improved pattern is tested again on fresh variants.

---

## What to show at turn 1 vs turn 100
A compelling public benchmark should show a small table like this for each recurring error class:

| Metric | Turn 1-10 | Turn 91-100 |
|---|---:|---:|
| Success rate | 42% | 81% |
| Avg attempts to success | 3.8 | 1.6 |
| Repeated same-class mistake rate | 61% | 14% |
| Avg verification steps before commit | 4.2 | 2.1 |
| Correction reuse rate | 12% | 74% |

### Why this is compelling
It shows:
- more success,
- less waste,
- fewer repeated prior mistakes,
- and visible use of earlier correction.

That is much stronger than “benchmark score improved.”

---

## Minimal benchmark design sketch

### Benchmark name (working concept)
**Psyche Growth Benchmark (PGB)**

### Structure
- 5 recurring task classes
- 20 variants per class
- 100 episodes total
- objective validator per episode
- optional held-out variants for generalization

### Required logs
Each episode should record:
- task class
- outcome (pass/fail)
- attempts count
- steps count
- whether a prior correction relevant to this class existed
- whether the agent invoked/applied that prior correction
- whether the same class of mistake was repeated
- total cost / tokens / time

### Report outputs
At minimum:
- success-by-episode curve
- success-by-task-class curve
- repeated mistake rate over time
- correction reuse rate over time
- attempts-to-success over time

---

## Why not start from a full benchmark like WebArena or SWE-bench?
Because Psyche’s first public evidence problem is not “can it do hard tasks at all?”
It is:
> **Can we show, cleanly and credibly, that repeated experience changes later judgment?**

Large realistic benchmarks are valuable later, but they make it harder to isolate the causal claim.

The first benchmark should be:
- narrow
- repeated
- measurable
- correction-rich
- easy to inspect manually

Then, after that, Psyche can be tested in richer external domains.

---

## Recommended roadmap

### Phase 1 — Minimal internal benchmark
Build the repeated mistake-class benchmark described above.

### Phase 2 — External adaptation benchmark
Adapt the same learning logic to an existing interactive environment (e.g. coding or text-world) so the learning claim transfers outside a custom benchmark.

### Phase 3 — Broad external validation
Run Psyche-equipped agents on standard external benchmarks (SWE-style, web, OS, etc.) to show that the growth architecture does not only work in a custom sandbox.

---

## Bottom-Line Recommendation
For Psyche’s first public benchmark, do **not** start by trying to outscore general agent benchmarks. Start by demonstrating a cleaner claim:

> **After repeated exposure and correction, the same agent stops making the same class of mistake and solves later variants faster, with fewer retries and less verification burden.**

Use a **unit-testable repeated task-class benchmark** first. Cite standard agent benchmarks as competence comparisons, and cite **LLF-Bench** as the closest existing learning-oriented precedent.

That combination — one existing learning benchmark + one simple internal repeated-correction benchmark — is the strongest first empirical validation strategy.

---

## Sources
1. AgentBench official repository / paper pages — multi-environment agent benchmark, not focused on longitudinal learning.  
   https://github.com/THUDM/AgentBench  
   https://openreview.net/forum?id=zAdUB0aCTQ
2. SWE-bench official overview — real-world software issue benchmark.  
   https://www.swebench.com/SWE-bench/  
   https://github.com/SWE-bench/SWE-bench
3. WebArena official site / paper — realistic web-agent benchmark.  
   https://webarena.dev/  
   https://arxiv.org/abs/2307.13854
4. OSWorld official site / paper — computer-use benchmark with execution-based evaluation.  
   https://os-world.github.io/  
   https://arxiv.org/abs/2404.07972
5. GAIA official leaderboard / paper — general assistant benchmark.  
   https://hal.cs.princeton.edu/gaia  
   https://arxiv.org/abs/2311.12983
6. ALFWorld official site / paper — interactive learning environment with text/embodied alignment.  
   https://alfworld.github.io/  
   https://arxiv.org/abs/2010.03768
7. InterCode official site / paper — interactive coding benchmark with execution feedback.  
   https://intercode-benchmark.github.io/  
   https://openreview.net/forum?id=fvKaLF1ns8
8. ToolBench official repository — tool-use benchmark/platform.  
   https://github.com/OpenBMB/ToolBench
9. LLF-Bench official site / paper — benchmark explicitly focused on interactive learning from language feedback.  
   https://microsoft.github.io/LLF-Bench/  
   https://arxiv.org/abs/2312.06853
10. AgentQuest metrics discussion (progress rate / repetition rate) — useful process-metric inspiration.  
   https://github.com/nec-research/agentquest  
   https://arxiv.org/html/2404.06411v1

---

## Confidence
**HIGH** on the central conclusion that most named benchmarks are capability benchmarks rather than explicit learning-over-time benchmarks, and that LLF-Bench is the clearest existing exception.  
**MEDIUM-HIGH** on the recommended first benchmark design: it is strongly supported by the metric survey and Psyche’s architecture needs, but remains a design proposal rather than an already-standardized external benchmark.
