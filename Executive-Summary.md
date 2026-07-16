# Executive Summary

> Hermes is an autonomous AI email agent running production traffic for one operator at ~$5-7/month. This page is the five-minute version of the rest of the wiki.

---

## What it is

Hermes answers recruiter email on behalf of one person. Email arrives at one of the operator's inbound addresses (four total — one primary plus three siblings), the Cloudflare Worker ingests it, and one of two paths runs:

- **First contact**: a deterministic template, no AI. This eliminates the risk of the model inventing prior conversation context.
- **Returning conversation**: the Worker pre-retrieves the top-3 RAG knowledge items from Vectorize, then pushes a job to SQS. A Lambda runs a two-stage Bedrock pipeline — Haiku to classify intent, Sonnet to generate the reply — through safety and quality gates. SES delivers. An HMAC-signed callback to the Worker updates D1.

Each conversation includes a small qualifying ask — a star on the operator's public GitHub project, [AssemblyZero](https://github.com/martymcenroe/AssemblyZero). Once a star is verified, the ask stops entirely and the system shifts into a cooperative posture.

For the data flow see [Architecture](Architecture). For the conversation logic see [Conversation-State-Machine](Conversation-State-Machine) and [Persona](Persona).

---

## Track record

Real numbers from the live system, not projections:

| Metric | Value |
|---|---|
| Conversations handled | 1,424 |
| Replies sent | 6,401 — with **0 recorded failed sends** |
| — of which AI-generated | 1,317 (the rest are deterministic templates) |
| Inbound messages processed | 2,953 |
| Model calls / tokens | 3,150+ calls, ~24M tokens, over 104 days |
| Scheduled runs (cron) | 3,954, with 8 failures — **99.8% completion** |
| Automated tests | 1,600+ across 90 suites |

It runs unattended: the operator's involvement is the attention queue, not the plumbing.

---

## What it costs

Observed at a few hundred messages per month (the token figures above are the actuals these estimates are calibrated against):

| Volume | Bedrock | SES | Monthly Total |
|---|---|---|---|
| Quiet (~100 msg/mo) | ~$0.25 | ~$0.01 | ~$0.50 |
| Normal (~500 msg/mo) | ~$1.25 | ~$0.05 | ~$2.00 |
| Busy (~1,500 msg/mo) | ~$3.75 | ~$0.15 | ~$5.00 |
| Budget ceiling (~2,000 msg/mo) | ~$5.00 | ~$0.20 | ~$7.00 |

Per message: ~$0.0025. Haiku does the cheap structured work (intent + entity extraction); Sonnet does the expensive generation. Quality-gate retries can add ~30% in the worst case.

Everything except Bedrock and SES runs free-tier. D1, Vectorize, R2, Workers AI, Lambda, SQS, CloudWatch, SNS, DynamoDB — all $0 at current usage. Free-tier headroom on the binding resources runs from 20× (Workers AI neurons) to 10,000× (Vectorize queries). See [Cost Management](Cost-Management).

---

## What controls it

Risk by risk, here is what holds the line:

| Risk | Control | Type |
|---|---|---|
| Legal threat from recruiter | Trigger words → `ESCALATED` state, no auto-response | Hard gate |
| Hostile / sarcastic tone in reply | 27-phrase pattern → correction prompt → regenerate | Soft gate (retry) |
| AI claiming a star that doesn't exist | Quality gate blocks false-star confirmations when `star_verified = false`; audit pipeline strips | Soft gate (retry) |
| Post-star leak (still pushing GitHub) | Quality gate `star_leak` check; audit pipeline strip | Soft gate (retry) |
| Hallucinated prior conversation | Deterministic first-contact template — no AI on initial email | Architectural |
| Real PII exposure | Operator's real PII is never transmitted; a hard safety gate blocks SSN-shaped patterns in output | Architectural |
| Prompt injection from recruiter body | Recruiter content lives only in `user` role; system prompt is hardcoded | Architectural |
| Duplicate sends from DLQ replay | DynamoDB send-log idempotency keyed by `jobId` | Architectural |
| Vendor account compromise | Single consolidated AWS account; HMAC-signed callbacks; secrets in SSM SecureString | Architectural |
| Silent pipeline failure | CloudWatch alarms on SQS depth, DLQ depth, Lambda errors, p90 latency, throttles → SNS → SES | Operational |

Controls in depth: [Responsible AI](Responsible-AI), [Guardrails & Evaluation](Guardrails-and-Evaluation). Human-takeover paths: [Kill Switches & Rollback](Kill-Switches-and-Rollback).

---

## What you watch

The operator dashboard at `hermes.martymcenroe.ai/app/` exposes everything needed to run the system day-to-day. The pieces that matter most:

- **Send success rate, failed sends (24h), stuck-processing count** — the closest the system has to SLO surfaces. If these drift, something is wrong now.
- **Token cost by pipeline and model** — Bedrock spend split across inbound / follow-up / audit, Haiku vs Sonnet. Catches a runaway prompt or an expensive regression.
- **Retry rate by attempt number** — quality-gate burn signal across first-contact / follow-up 1 / 2 / 3+. A rising 3+ rate means the persona is failing on a class of recruiters.
- **Attention queue** — conversations that need human eyes, grouped by recruiter, ranked by reason (human-managed needs reply, send failed, unverified star, starred).
- **Audit queue** — AI-proposed actions awaiting operator approve/reject.
- **Cron health** — every scheduled run logged with parsed `result_detail` JSON; stuck-job sweeps surface immediately.
- **Metrics page** — monthly cohorts, weekly star trend, follow-up effectiveness, cost-per-star.
- **Stargazer registry** — verified GitHub users tagged by source (hermes / call / friend / family / interview / presented / organic / referral).

See [Dashboard](Dashboard) and [Observability & Monitoring](Observability-and-Monitoring).

---

## Where it scales, where it doesn't

The infrastructure is well-headroomed. Observed traffic is two orders of magnitude below the first free-tier breakpoint. Cost projects linearly with conversation volume. The Worker is stateless. The Lambda autoscales. There is no obvious infra wall before 10× current load.

The two real ceilings are elsewhere:

1. **Operator attention.** The attention queue, audit queue, and human-managed conversations all flow to one person. Multi-operator deployment would require RBAC at the conversation level, tenant cost attribution, and model-quota partitioning — none of which exist today, by design.
2. **Persona fit.** Hermes is built for one operator, one voice. The persona is hardcoded; the RAG knowledge base is curated by the owner. Cloning the pattern to a different operator is straightforward. Cloning it to many simultaneous operators is a different system.

What is intentionally *not* here: SLA contracts, multi-region failover, model-comparison A/B harnesses, tenant isolation, formal compliance posture. These are not gaps. Hermes is a personal email tool.

---

## Related pages

- [Architecture](Architecture) — the technical version of this page
- [Persona](Persona) — the behavioral rules behind every reply
- [Cost Management](Cost-Management) — per-message economics in depth
- [Responsible AI](Responsible-AI) — the controls above, with rationale and history
- [Lessons Learned](Lessons-Learned) — what failed and what changed because of it
