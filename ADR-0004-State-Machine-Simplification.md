# ADR-0004: State Machine Simplification

> Thirteen states. Three in use. Zero behavioral difference between the other ten.

**Status:** Proposed
**Date:** 2026-02-14

---

## Context

The Hermes state machine defines 13 states to track recruiter conversation progression. A full audit of 121 conversations and 286 messages (2026-02-14) revealed that the granularity is counterproductive:

**Post-audit state distribution:**

| State | Count | Percentage |
|-------|------:|----------:|
| ENGAGING | 94 | 78% |
| IGNORED | 22 | 18% |
| STARRED | 5 | 4% |
| All others | 0 | 0% |

Every conversation was in one of 3 states. The other 10 states had zero active conversations.

**Why the granular states failed:**

1. **No behavioral differentiation.** The AI generates the same type of response in QUALIFYING as in ENGAGING. The persona instructions and star push logic don't change based on state name. The state name is informational, not behavioral.

2. **Classification accuracy.** Lambda's Haiku model misclassified intents in 5 out of 121 conversations, causing incorrect state transitions.

3. **State corrections required manual intervention.** The audit manually fixed 5 conversations (30, 83, 84, 104, 107) — all corrected to ENGAGING.

4. **Operational confusion.** Dashboard operators see 13 possible states but only 3 matter.

---

## Decision

Simplify the state machine to **6 states**:

| State | Purpose | Terminal? |
|-------|---------|:---------:|
| `INITIAL` | New sender, no outbound yet | No |
| `ENGAGING` | Active conversation (absorbs QUALIFYING, RESUME_*, PII_*, PHONE_*, STAR_*, AWAITING_STAR) | No |
| `STARRED` | Star verified on GitHub — mission accomplished | Yes |
| `GHOSTED` | 5 follow-ups with no reply — auto re-init on day 7 | Yes |
| `ESCALATED` | Legal threat, 10+ messages, or VIP company | Yes |
| `IGNORED` | Bounce, system email, or irrelevant sender | Yes |

The intent classification still runs (Haiku still identifies whether the recruiter is asking for a resume, PII, phone, etc.), but the **state transition** always stays in ENGAGING. The intent informs the AI response content, not the state.

---

## Alternatives Considered

### A. Keep all 13 states, improve classification

Train a better classifier to accurately assign granular states.

**Rejected:** The problem isn't classification accuracy — it's that the granular states don't change behavior. Even with perfect classification, QUALIFYING and ENGAGING produce identical AI responses.

### B. Reduce to 3 states (ENGAGING, STARRED, terminal)

Merge INITIAL into ENGAGING, merge GHOSTED/ESCALATED/IGNORED into a single terminal state.

**Rejected:** INITIAL is meaningful (triggers first-contact template). GHOSTED, ESCALATED, and IGNORED have different follow-up behaviors (GHOSTED re-inits on day 7, ESCALATED alerts owner, IGNORED is permanent).

---

## Implementation

1. Update `src/state-machine.js`: Remove granular states from TRANSITIONS table. All intents from ENGAGING map to `{ nextState: ENGAGING, action: RESPOND }` except `github_username` (CHECK_STAR) and `rejection` (GHOST).

2. Migration: `UPDATE conversations SET state = 'ENGAGING' WHERE state IN (...)` — but the audit already moved all active conversations to ENGAGING, so this is a no-op.

3. Dashboard: Remove unused states from filter chips.

4. Lambda: Simplify state transition logic in `infra/lambda/pipelines/inbound.js`.

---

## Consequences

### Positive
- **Eliminates misclassification bugs.** No wrong state = no manual corrections needed.
- **Simpler dashboard.** Operators see 6 meaningful states instead of 13.
- **Reduced code complexity.** TRANSITIONS table shrinks from 70+ entries to ~15.
- **Intent still captured.** The `ai_intent` field on messages preserves what the classifier detected, for analytics and auditing.

### Negative
- **Loss of state history granularity.** You can no longer query "how many conversations reached RESUME_REQUESTED?" from the state field. But the intent field on messages preserves this data.

---

## Related Pages

- [State Machine](Conversation-State-Machine) — Current and recommended state models
- [Architecture](Architecture) — Where state transitions happen in the pipeline
- [Lessons Learned](Lessons-Learned) — Lesson #7: Granular states that don't change behavior are waste
- [ADR-0003: Workers AI to Bedrock](ADR-0003-Workers-AI-to-Bedrock) — Better classification makes granular states less necessary
