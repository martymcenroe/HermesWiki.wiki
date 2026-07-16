# ADR-0003: Workers AI to AWS Bedrock Migration

> The AI was saying yes to everything. The problem was, it was saying yes badly.

**Status:** Implemented
**Date:** 2026-02-14

---

## Context

Hermes originally used Cloudflare Workers AI with Meta's Llama 3.2 3B Instruct for all AI tasks: intent classification and response generation. This was chosen for simplicity (single-vendor, zero-cost on free tier) and speed (edge-local inference).

After processing ~120 recruiter conversations, the quality gap became undeniable:

1. **Persona compliance failure.** Llama 3.2 3B couldn't reliably maintain a consistent voice across multi-turn conversations. It drifted into a generic chatbot tone within 2-3 exchanges.

2. **Complex instruction following.** The persona system prompt assembles voice guidance, deflection patterns, star objection handling, and state-specific instructions into a single prompt. A 3B parameter model lacks the capacity to follow all of these simultaneously.

3. **Quality gate compensation.** The RAG pipeline, mechanical quality gates (sentence count, forbidden phrases, star keyword presence), and retry logic existed primarily to compensate for the model's inadequacy. The infrastructure was fighting the model instead of complementing it.

4. **Intent misclassification.** The conversation audit found 5 state corrections needed because Llama misclassified intents — calling "qualifying_question" when the recruiter was just continuing conversation, or "resume_request" when no resume was requested.

---

## Decision

Migrate to **AWS Bedrock** using the **Converse API** with a two-stage pipeline:

- **Stage 1 (Extract):** Claude Haiku classifies intent and extracts structured data (temperature 0.1)
- **Stage 2 (Construct):** Claude Sonnet generates the conversational email response (temperature 0.7)

The Converse API provides a model-agnostic interface — switching models requires changing only the model ID, not the code.

---

## Alternatives Considered

### A. Keep Workers AI, use larger model

Cloudflare's model selection is limited. No model on Workers AI approaches Claude Sonnet's instruction-following capability.

**Rejected:** Model quality ceiling too low.

### B. Direct Anthropic API from Worker

Call the Anthropic API directly from the Cloudflare Worker. Simpler architecture (no SQS/Lambda).

**Rejected:** Workers have a 30-second CPU time limit. Bedrock calls take 5-15 seconds for Sonnet. Combined with RAG retrieval, SES sending, and callback processing, we'd hit the limit regularly. Also, no SES integration.

### C. OpenAI API

Use GPT-4o or GPT-4o-mini instead.

**Rejected:** Bedrock's Converse API gives model portability. We can switch between Claude, Llama, Mistral, and others without code changes. OpenAI locks us into their API format.

---

## Implementation

### Phase 1: Direct Bedrock from Worker (completed)
Worker calls Bedrock via `aws4fetch` for SigV4-signed requests. This worked but blocked the Worker for 5-15 seconds per request.

### Phase 2: SQS + Lambda + SES (completed)
Full async decouple. Worker pushes jobs to SQS, Lambda runs the AI pipeline, sends via SES, and callbacks update D1. Worker returns immediately after SQS push.

### Phase 3: PDF extraction (planned)
Extract text from recruiter-attached PDFs in Lambda.

### Phase 4: Model comparison (planned)
Dashboard A/B testing between models.

---

## Consequences

### Positive
- **Dramatic quality improvement.** Claude Sonnet follows all 14 persona rules simultaneously. The star push is natural, persistent, and in-character.
- **Accurate classification.** Haiku's intent classification is reliable. No more state corrections from misclassified intents.
- **Model portability.** Converse API means we can test new models by changing one config variable.
- **Async architecture.** Worker returns in <100ms instead of blocking for 5-15s.

### Negative
- **Monthly cost: $3-7.** Up from $0 on Workers AI free tier. Acceptable for the quality gain.
- **Operational complexity.** Now managing two clouds (Cloudflare + AWS), SQS queues, Lambda functions, and SES domain verification.
- **Latency increase.** End-to-end response time is ~60-120s (includes a deliberate send-pacing delay) vs ~5-10s with Workers AI.

### Neutral
- **RAG stays on Cloudflare.** See [ADR-0001](ADR-0001-RAG-Stays-on-Cloudflare). Knowledge retrieval via Vectorize is unaffected.
- **Workers AI retained for embeddings.** BGE Small EN v1.5 still runs on Workers AI for embedding generation. Only chat/generation moved to Bedrock.

---

## Related Pages

- [Architecture](Architecture) — The complete hybrid-cloud architecture
- [ADR-0001: RAG Stays on Cloudflare](ADR-0001-RAG-Stays-on-Cloudflare) — Knowledge stays on the edge
- [ADR-0002: LLM-as-Judge](ADR-0002-LLM-Judge-Quality-Gate) — Bedrock makes LLM judging affordable
- [ADR-0006: SES over Resend](ADR-0006-SES-Replaces-Resend) — SES arrives with the Bedrock migration
- [Lessons Learned](Lessons-Learned) — Lesson #18: Small models can't follow complex persona instructions
- [Roadmap](Roadmap) — Phase 3-4 of the migration
