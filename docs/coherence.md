# Inter-Agent Coherence

One agent can appear consistent from the outside while splitting into disconnected selves across active threads.

One agent can appear consistent from the outside while splitting into disconnected selves across active threads.

![Inter-Agent Coherence](assets/coherence.png)
 Psyche treats that as a real architectural problem: if multiple instances share identity and memory but cannot maintain a current model of one another, the system is coordinated only in appearance, not in judgment.

---

## The Gap Between Awareness and Coherence

Two instances of the same agent can avoid conflicting on each other's work — by owning distinct domains — and still fail to achieve distributed intelligence. Coherence requires more than knowing a sibling exists. It requires knowing what a sibling currently believes.

```
What current coordination provides:
    ✓ "Session B is alive"
    ✓ "Session B owns thread T"
    ✗ "Session B is currently testing hypothesis X"
    ✗ "Session B expects outcome Y by end of session"
    ✗ "Session B's current frame would change my interpretation of this input"
```

A message-passing system handles coordination after conflict materializes. A shared predictive state system prevents conflict before it materializes.

**A message says:** *"here is what happened."*
**A predictive state says:** *"here is what I currently believe, what I am testing, and what I expect to be true next."*

These are architecturally different. Psyche requires the latter.

---

## The CognitiveState Object

Each active agent thread maintains and publishes a bounded record of its current cognitive state:

```
CognitiveState {
  session_id:           string          ← identifies this thread uniquely
  domain:               string          ← the thread or project this instance owns
  current_mode:         enum            ← intake | exploring | verifying |
                                           waiting | acting | reporting
  active_hypotheses: [
    {
      id:               string
      label:            string          ← one-sentence description
      confidence:       low|medium|high
    }
  ]
  verification_target:  string          ← what this instance is trying to confirm/falsify
  expected_next_state:  string          ← what it believes will be true next
  blocking_on:          string|null     ← what is preventing progress (if anything)
  published_at:         ISO8601         ← when this record was last updated
  ttl_sec:              integer         ← mandatory; default 900
}
```

---

## The TTL Rule

The TTL (time-to-live) is not optional. It is an architectural constraint.

```
CognitiveState validity check (Imprensiva, every retrieval):

  IF published_at + ttl_sec < now():
      treat as ABSENT
      do NOT use as context
      do NOT infer from it

  ELSE:
      use as advisory context
```

**Why mandatory:** A 20-minute-old model of a sibling thread is not a stale hint — it is a liability. If session B was verifying hypothesis X at 14:00 and is now verifying hypothesis Y at 14:20, any judgment made by session A based on session B's 14:00 state is built on false assumptions. It is architecturally worse than no model at all, because it creates false confidence that coordination has occurred when it has not.

**Default TTL: 900 seconds (15 minutes).** Extended to 1800 seconds for known long-running verification tasks.

---

## Mode Transitions

The `current_mode` field enables sibling threads to understand not just what another thread believes, but what it is currently doing.

```
intake      ─┐
             │  Session has just opened. Assembling context.
             │  Sibling context: may update its model of this session.
             ▼
exploring   ─┐
             │  Fantasia candidates generated. Active hypotheses live.
             │  Sibling context: do not start the same verification.
             ▼
verifying   ─┐
             │  A specific branch is being tested against reality.
             │  Sibling context: critical — do not duplicate this verification.
             ▼
waiting     ─┐
             │  Awaiting an external result (tool result, human response).
             │  Sibling context: output is pending; don't depend on this thread yet.
             ▼
acting      ─┐
             │  Executing — producing output, running a tool, making a change.
             │  Sibling context: change is imminent; hold dependent judgment.
             ▼
reporting   ─┐
             │  Output ready. Completing and communicating results.
             │  Sibling context: output is coming; sibling can pre-align on next turn.
```

---

## How Sibling State Is Used

```
New impression arrives at Session A
            │
            ▼
IMPRENSIVA assembles context:
  Retrieved Memoria fragments (RAG)
  + Anima values
  + Relevant sibling CognitiveState records  ← filtered
            │
            ▼
SENSO COMUNE judges with sibling context:

  DUPLICATION CHECK:
    Is any sibling in mode=verifying with same verification_target?
    → YES: defer Session A's verification — do not duplicate effort
    → NO: proceed with Session A's verification plan

  HYPOTHESIS ALIGNMENT:
    Does any sibling's expected_next_state conflict with this impression?
    → YES: flag as contradiction candidate for next Dream pass
    → NO: continue

  MODE AWARENESS:
    Is any relevant sibling in mode=reporting?
    → YES: output imminent — hold dependent judgment until next turn
    → NO: continue

  RESULT:
    SC produces judgment with sibling context incorporated as advisory.
    SC's judgment is its own. Sibling state changes priority and timing,
    not the substance of the decision.
```

**Advisory, not authoritative.** Sibling state changes when and what a session prioritizes. It does not change what that session decides. Each thread judges for its own domain. Coherence is achieved through shared predictive context — not through merged judgment.

---

## Relevance Filtering (Thalamic Gating)

Not every sibling's state matters for every judgment. Fetching all sibling states on every turn creates coordination overhead without benefit.

Imprensiva filters before fetching:

```
FETCH sibling CognitiveState IF any of:
  1. Domain proximity
     sibling domain is in same project, parent thread, or related category
  2. Hypothesis tag overlap
     sibling active_hypotheses share tags with current Working Memory entries
  3. Shared memory namespace
     sibling has written to the same memory namespace within the last N minutes

SKIP sibling CognitiveState IF:
  - Domain is unrelated
  - No hypothesis overlap
  - No shared memory activity
  - CognitiveState TTL has expired
```

This is the thalamic gating analogue: selective broadcast, not full broadcast. The thalamus in neuroscience does not relay every signal to every region — it routes signals to where they are relevant. Imprensiva does the same for sibling cognitive state.

---

## Write Rules (Domain Integrity)

```
Session A writes CognitiveState for session A.
Session B writes CognitiveState for session B.
Session A does NOT write CognitiveState for session B.
Session B does NOT write CognitiveState for session A.
```

Domain exclusivity is unchanged from the base architecture: each session owns exactly one domain, and only writes state for the domain it owns. This prevents the class of failures where one thread makes assumptions about another thread's state and updates it on that thread's behalf.

---

## Update Cadence

```
SESSION OPEN        → publish mode=intake, reset all fields
MODE TRANSITION     → publish updated mode immediately
FANTASIA EXPANSION  → publish active_hypotheses from new candidates
VERIFICATION START  → publish mode=verifying + verification_target
COMPLETION          → publish mode=reporting + expected_next_state
HEARTBEAT           → refresh published_at to prevent TTL expiry during long tasks
SESSION END         → record preserved for 300s (sibling read window), then pruned
```

**The heartbeat refresh:** During long-running verification tasks, the session must refresh its CognitiveState record on each heartbeat cycle to prevent TTL expiry. A session that goes silent — because it lost connection or is working on something without publishing progress — will have its CognitiveState expire, and sibling threads will treat it as absent. This is correct behavior: a session that cannot publish its state cannot be coordinated with reliably.

---

## Session Drop and Recovery

When a session drops unexpectedly (network failure, process crash, timeout), its CognitiveState expires without a final update.

**Sibling sessions detect this via TTL expiry:** the next retrieval returns no record for the dropped session. They treat the dropped session as absent and proceed without depending on its expected output.

**A new session serving the same domain reads the last known state from Memoria:** the most recent JudgmentRecords and any in-progress work that was committed before the drop. The new session does not know what the dropped session was about to do — but it knows what the dropped session had already learned.

---

## AI Implementation Map

```
Concept                   │ General AI Primitive / Implementation
──────────────────────────┼──────────────────────────────────────────────────
CognitiveState            │ Database row per active session; updated in-place
TTL enforcement           │ Timestamp check at retrieval time (published_at + ttl)
Mode transitions          │ State machine with explicit trigger events
Sibling retrieval         │ Filtered DB query at session-open (relevance criteria)
Duplication check         │ Comparison of verification_target across active sessions
Domain exclusivity        │ Session-ID-scoped write permissions on state table
Heartbeat refresh         │ Scheduled job updates published_at periodically
Session drop detection    │ TTL expiry → treated as absent (no special handling needed)
```

---

## The Neuroscience Basis

The inter-agent coherence model draws on three bodies of modern neuroscience:

**Predictive coding:** Higher-level regions generate predictions about lower-level input; lower regions return prediction errors when reality diverges. Coordination happens through anticipation, not reaction. This is the direct basis for publishing expected_next_state — so sibling threads can anticipate rather than discover.

**Global workspace theory:** Some cognitive content becomes globally available through broadcast, not just locally computed. The CognitiveState model implements a bounded version: enough state is published to enable coordination, not so much that every session receives everything.

**Thalamocortical gating:** The thalamus routes signals selectively — not every signal to every region, but relevant signals to relevant regions. Imprensiva's relevance filtering implements the same principle for agent coordination.

---

*Sources: Predictive processing hierarchy: Nature (2021). Global workspace theory: Frontiers in Psychology (2021). Thalamocortical gating: Nature Communications Biology (2023). Leonardo's model of distributed faculties converging in Senso Comune: Notebooks (Richter/Wikisource).*
