# ADR-0001: RAG Stays on Cloudflare, Knowledge Travels via SQS Payload

> When you move the brain, you don't have to move the library — you just photocopy the relevant pages.

**Status:** Implemented
**Date:** 2026-02-14
**Categories:** Infrastructure, Cost Optimization

---

## Context

Hermes is migrating its LLM inference from Cloudflare Workers AI (Llama 3.2 3B) to AWS Bedrock for model quality and selection (Issue #52). The async architecture uses SQS + Lambda for AI processing.

The RAG system (Vectorize index + knowledge base in D1 + BGE Small embeddings via Workers AI) currently runs entirely on Cloudflare. The question: does the RAG system move to AWS with the LLM, or stay on Cloudflare?

The knowledge base contains ~500 items across 4 categories (career facts, Q&A pairs, filled tables, example conversations). These items are embedded and indexed in Cloudflare Vectorize, searched at query time, and injected into the LLM system prompt.

---

## Decision

**Keep the RAG system on Cloudflare and pass retrieved knowledge items to Lambda via the SQS message payload.**

The Worker performs embedding + Vectorize search before pushing the job to SQS. The SQS message includes the pre-retrieved knowledge items. Lambda builds the system prompt using the knowledge it receives, never needing direct access to Vectorize.

---

## Alternatives Considered

### Option A: Pre-retrieve in Worker, pass via SQS (SELECTED)

Worker embeds the recruiter's email (Workers AI BGE Small), searches Vectorize for top-K knowledge items, serializes the results into the SQS message payload. Lambda receives pre-packaged knowledge.

**Pros:**
- Zero additional AWS cost
- No new infrastructure to deploy or maintain
- Embedding + search takes milliseconds (well within Worker CPU limits)
- Knowledge base management stays in the dashboard (D1 + Vectorize)
- BGE Small embeddings are free on Workers AI

**Cons:**
- SQS message size increases (~2-5KB for 5 knowledge items, well under 256KB limit)
- If knowledge base updates between SQS push and Lambda execution, Lambda has stale data (minutes at most, acceptable)

### Option B: Migrate RAG to AWS Bedrock Knowledge Bases (Rejected)

Move knowledge base to S3, use Bedrock Knowledge Bases with a vector store backend for retrieval during Lambda execution.

**Rejected:** Vector store backend required: OpenSearch Serverless (~$100/month minimum) or S3 Vectors (new, less proven). Duplicates infrastructure that already works and costs $0.

### Option C: Lambda calls back to Worker API for knowledge (Rejected)

Lambda makes an HTTP request to the Worker's API to retrieve relevant knowledge at execution time.

**Rejected:** Adds latency (Lambda -> Cloudflare -> embed -> search -> respond -> Lambda), creates circular dependency, and adds a failure mode to every AI generation.

---

## Rationale

Option A was selected because the RAG system isn't the bottleneck — the LLM is. Vectorize works, BGE Small produces good embeddings, and the knowledge base is small enough that top-K results serialize trivially into a SQS message. Moving RAG to AWS would add $100+/month in infrastructure cost to replace something that runs free and well.

The staleness window (time between Worker's Vectorize search and Lambda's use of the results) is measured in seconds to minutes. Knowledge base items change infrequently (owner manually curates). This is not a concern.

---

## Consequences

### Positive
- $0/month for RAG infrastructure (vs. $100+/month for Bedrock Knowledge Bases)
- No migration effort for knowledge base or embeddings
- Dashboard knowledge management unchanged
- Simpler CDK stack (no vector store resources)

### Negative
- Lambda cannot independently search the knowledge base (must receive pre-retrieved items)
- If a future use case requires Lambda-side retrieval, this decision would need revisiting

### Neutral
- SQS message payload grows by ~2-5KB per message (negligible)

---

## Related Pages

- [Architecture](Architecture) — How knowledge flows through the SQS pipeline
- [Knowledge Base](Knowledge-Base) — The RAG system that stays on Cloudflare
- [ADR-0003: Workers AI to Bedrock](ADR-0003-Workers-AI-to-Bedrock) — The migration that prompted this decision
