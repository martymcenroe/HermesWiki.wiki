# Decision Frames

> Every architectural decision in Hermes moves on one of four axes: cost, quality, switching cost, reversibility. If a decision doesn't move on at least one of those, it isn't a decision — it's a preference. The ADRs in this wiki are the record. This page is the frame: the reusable logic underneath the record, so the same frame applies to the next decision instead of being re-derived from scratch.

---

## The four axes

| Axis | Question |
|---|---|
| **Cost** | What does this cost today, and at 10× / 100× the current volume? |
| **Quality** | Does this change the outcome the user (recruiter, operator) actually experiences? |
| **Switching cost** | If this turns out to be wrong, what does the rollback look like? |
| **Reversibility** | Is the decision shape "plug in another vendor" or "rewrite the system"? |

A decision that improves cost but worsens reversibility (single-vendor lock-in for a price cut) is rarely worth it. A decision that improves quality and lowers switching cost (portable API surface over a better model) almost always is. The frames below are patterns that fall out of weighing these consistently.

---

## Frame 1: Move only the bottleneck

The trap: when a system is being migrated, the impulse is to move everything to the new platform. This is almost always wrong.

The frame: identify the *actual* constraint. Move that. Leave everything else.

Worked examples in this wiki:

- **[ADR-0001](ADR-0001-RAG-Stays-on-Cloudflare)** — Migrating Hermes from Workers AI to Bedrock did not mean moving the RAG pipeline (Vectorize + D1 + embeddings) to AWS. The LLM was the bottleneck; the RAG worked. Moving RAG would have cost $100+/month to replace something that ran free and well. Kept RAG on Cloudflare; passed retrieved knowledge to Lambda via the SQS payload.
- **[ADR-0003](ADR-0003-Workers-AI-to-Bedrock)** — Even within the LLM migration, embedding generation stayed on Workers AI (BGE Small EN v1.5). Only chat generation moved to Bedrock. BGE was not the constraint.

Counter-frame (when to move everything): if the platform you are leaving has a single bill-payer relationship that makes leaving one service equivalent to leaving all of them, partial migration is a worse deal than full. Hermes's two-cloud split works because the cloud bills are independent.

---

## Frame 2: Determinism for critical one-shot operations

The trap: AI gets faster, cheaper, and more capable, so it gets used for everything. This includes operations where its variability is a liability.

The frame: the more critical a single operation is — the more failure ends the whole sequence — the *less* AI belongs in it.

Worked example:

- **[ADR-0005](ADR-0005-Deterministic-First-Contact)** — The first email to a recruiter is the most important message in the conversation. If the star ask is softened, omitted, or hallucinated, the recruiter never enters the funnel. AI generation would add latency (5-15s), cost ($0.01-0.05), unpredictability (Sonnet might "improve" wording that has been iterated), and a failure point (Bedrock down = no first contact goes out). First contact is a deterministic template. Zero AI.

The rule generalizes: anything in the system where one failure terminates the entire user journey gets non-AI treatment. AI is for the recoverable middle.

---

## Frame 3: Portable APIs over portable vendors

The trap: vendor diversification (multi-vendor strategies, abstraction layers) is treated as the answer to lock-in risk. Most of the time it just multiplies the surface area being managed.

The frame: a single vendor accessed through a portable API surface is almost always preferable to multiple vendors accessed through their proprietary APIs. The portability is in the *API*, not the vendor count.

Worked examples:

- **[ADR-0003](ADR-0003-Workers-AI-to-Bedrock)** — Bedrock's Converse API chosen over the Anthropic API directly, and over OpenAI. Converse is model-agnostic; switching from Claude Sonnet to Llama or Mistral requires changing one config string. The vendor is AWS Bedrock; the lock-in is to the API surface, not to a specific model.
- **[ADR-0002](ADR-0002-LLM-Judge-Quality-Gate)** (proposed) — Bedrock Guardrails for safety and a Haiku LLM-as-judge for quality. Both reached through the same Converse API. Both replaceable.

Counter-frame: when the API itself is the value (a specialized service whose API is the moat), trying to abstract it loses the thing you came for.

---

## Frame 4: Simplification requires evidence

The trap: complexity proposals win because they sound thoughtful. Simplification proposals lose because they sound like giving up. So systems accrete states, options, flags, and configurations that nobody uses.

The frame: complexity needs evidence of *use* before it earns its place. A distribution of 13 states with three actually populated is a signal, not a curiosity. Absence of evidence is permission to collapse.

Worked example:

- **[ADR-0004](ADR-0004-State-Machine-Simplification)** (proposed) — A 121-conversation audit revealed that 100% of conversations occupied one of three states (ENGAGING, IGNORED, STARRED). The other 10 states had zero population. The proposal collapses the state machine from 13 states to 6. The intent classifier still runs and still identifies sub-intents — that data is captured in the message-level `ai_intent` field — but state transitions do not fork on it because nothing downstream branches on the distinction.

The rule generalizes: every code path the system can take should have observable evidence of being taken. Paths without evidence are either dead or untested. Either way they earn their delete.

---

## Frame 5: Workaround at the wrong layer is a topology signal

The trap: a recurring class of problems (CORS preflights, IAM cross-account permissions, cross-region replication overhead) is treated as a code problem to be smoothed over. Each smoothing adds headers, policies, or middleware. The problem keeps recurring.

The frame: when the workaround applies to *every* request or *every* deployment of a class, the workaround is evidence the topology is wrong. Fix the topology.

Worked examples:

- **[ADR-0007](ADR-0007-Same-Origin-Dashboard)** — Cross-origin dashboard required CORS headers on every API response and broke under Brave Shields. The fix was not better CORS configuration — it was making the dashboard same-origin (served from the Worker, assets in R2). CORS headers deleted from every response.
- **[ADR-0008](ADR-0008-SES-Account-Consolidation)** — Two AWS accounts (SES in one, Lambda in another) required cross-account IAM roles, SES sending authorization policies, and account-aware debugging on every send failure. The fix was not better cross-account IAM — it was collapsing to one account. Cross-account policies deleted.

The rule generalizes: any workaround that has to be present on every instance of a class of operation is paying rent for a wrong topology choice. The rent compounds.

---

## The decision lifecycle

Every ADR in this wiki has a `Status:` field. The values matter:

- **Implemented** — code in production reflects this decision today
- **Accepted** — agreed; may or may not be in production yet (closer to implemented than proposed)
- **Proposed** — this is a thought, not a commitment; the code does not necessarily reflect it
- **Superseded by ADR-XXXX** — historical record; behavior is now per the newer ADR
- **Obsolete** — the context that motivated this is gone; do not act on it

The frame for reading an ADR: read the `Status:` line *before* the decision. A Proposed ADR is a position paper, not a description of current behavior. Two of the ADRs in this wiki ([ADR-0002](ADR-0002-LLM-Judge-Quality-Gate), [ADR-0004](ADR-0004-State-Machine-Simplification)) are marked Proposed. The wiki is documenting the design intent, not the current production behavior. A reader who skips the status field will form wrong beliefs about what the system does today.

The companion artifact to ADRs is the divergence audit: a periodic exercise of checking what the doc says against what the code does, and triaging the gaps. Without the audit, ADRs become aspirational — the proposal lingers, the implementation never lands, and the doc becomes a record of intentions instead of decisions. The audit closes the loop.

---

## Related pages

- [Executive Summary](Executive-Summary) — five-minute version of the wiki
- [Architecture](Architecture) — the structures these decisions produced
- [Lessons Learned](Lessons-Learned) — what failed and what changed because of it
- ADR index: [0001](ADR-0001-RAG-Stays-on-Cloudflare) · [0002](ADR-0002-LLM-Judge-Quality-Gate) · [0003](ADR-0003-Workers-AI-to-Bedrock) · [0004](ADR-0004-State-Machine-Simplification) · [0005](ADR-0005-Deterministic-First-Contact) · [0006](ADR-0006-SES-Replaces-Resend) · [0007](ADR-0007-Same-Origin-Dashboard) · [0008](ADR-0008-SES-Account-Consolidation)
