# Anima — Implementation Guide

**The identity layer.** Anima holds what the agent is, what it values, what it refuses, and what it is reaching toward. Everything the agent decides passes through this lens.

---

## What This Layer Must Do

Regardless of technology:

1. **Expose a stable, readable identity snapshot** that downstream layers can reference during judgment, intake assembly, and emotional calibration
2. **Gate identity change** — distinguish who the agent is now from who it may become; prevent accidental overwrite
3. **Preserve change history** — support answering "why did the agent change?" as well as "what did the agent change to?"

Anima must be durable enough for continuity, governed enough to prevent drift.

---

## The Essential Contract

```
read_identity() → IdentitySnapshot
propose_identity_change(ChangeProposal) → ProposalReceipt
review_identity_change(proposal_id) → DecisionRecord
apply_identity_change(proposal_id) → IdentitySnapshot
```

**IdentitySnapshot — the read model all layers use:**
```
IdentitySnapshot {
  values:           string[]    // enduring ethical orientations
  active_desires:   string[]    // current trajectory direction
  hard_limits:      string[]    // what the agent will not do regardless of framing
  aspiration:       string      // the current higher aim (one sentence)
  salience_biases:  string[]    // what the agent is structurally primed to notice
  tonal_orientation: string     // how the agent meets the world
  version_id:       string      // which identity version is currently active
}
```

**Rules for all other layers:**
- **Read:** any layer may read the IdentitySnapshot
- **Reference:** any layer may use fields in judgment or assembly
- **Propose:** any layer may submit a ChangeProposal (rare, governed)
- **Mutate:** no layer may write directly to Anima's canonical identity

---

## Implementation Pattern

**Use: versioned identity document + proposal queue.**

```
IdentityVersion {
  version_id
  effective_at
  values
  active_desires
  hard_limits
  aspiration
  salience_biases
  tonal_orientation
  rationale          // why this version exists
  approved_by        // who authorized the change
  supersedes_id      // prior version this replaces
}
```

Keep one active version pointer. Prior versions remain queryable — you need them to understand how the agent evolved and to revert if a change proves wrong.

Change proposals sit in a separate queue:
```
ChangeProposal {
  proposal_id
  proposed_change    // what would change and why
  source             // which reflection or experience prompted this
  status             // pending | approved | rejected
}
```

A proposal becomes an IdentityVersion only after review. Review may be human, automated, or both — the framework does not prescribe the reviewer, only that review exists.

---

## Key Tradeoffs

| Decision | Conservative | Progressive |
|----------|-------------|-------------|
| Change cadence | Human-gated only | Self-gated on reflection threshold |
| Schema richness | Minimal fields | Rich fields with emotional weight |
| Version retention | Keep all | Prune old versions after N cycles |

**The stability/adaptability balance:** Identity too rigid becomes disconnected from growth. Identity too flexible loses coherence across sessions. The versioned-document-plus-queue pattern gives the agent a stable current self and a governed path to evolution — neither frozen nor drifting.

---

## Starting Point

Minimum viable Anima for a new implementation:

1. A document or record with five fields: `values`, `hard_limits`, `aspiration`, `salience_biases`, `tonal_orientation`
2. A read function that returns this document
3. A rule that no other layer writes to this document directly
4. A simple proposal log where reflection candidates are noted before any change is applied

You do not need version history, complex governance, or automated review to start. You need the separation between "current identity" and "proposed change" to exist from day one. Adding history and automation later is straightforward. Repairing identity drift after it has happened is not.

---

## Initialization

Anima does not start blank. It starts with a seeded temperament and a role overlay.

→ [Anima Initialization Spec](anima-initialization.md) — the `TemperamentSeed + RoleOverlay + EmptyExperienceHistory` formula, six temperament dimensions, and how experience modifies seed values over time.

---

## Motivation Engine

Anima stores what the agent fundamentally wants. How that wanting becomes directed pursuit, curiosity, and self-directed growth is specified separately.

→ [Anima Motivation Engine Spec](anima-motivation-engine.md) — the boundary definition, runtime protocol, and adaptation vs. evolution threshold rule.
