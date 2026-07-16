# ADR-0005: Deterministic First Contact

> The most important email in the pipeline uses zero AI.

**Status:** Implemented
**Date:** 2026-02-14

---

## Context

When a recruiter first emails Hermes, the response is the most critical message in the conversation. It must:

1. **Establish the star test.** Every first contact asks the recruiter to star the AssemblyZero repo before receiving the resume.
2. **Be fast.** Recruiters send dozens of outreach emails daily. The first response that arrives gets their attention.
3. **Be reliable.** A failed or delayed first-contact means the recruiter moves on.
4. **Be consistent.** The star test wording must be identical every time — it's been iterated and tested.

AI generation adds latency (5-15 seconds for Bedrock), cost ($0.01-0.05 per call), unpredictability (Sonnet might soften the star ask), and a failure point (if Bedrock is down, no response goes out).

---

## Decision

First-contact emails use a **deterministic template** with no AI involvement.

```
{firstName}, I screen my recruiters the same way you screen candidates.

Before I send my resume, I ask for one thing: star my GitHub project at
https://github.com/martymcenroe/AssemblyZero. 30 seconds.

It's a small thing, but it tells me a lot about follow-through. The
conversations that have gone furthest have been the ones that starred first.

I'd like to work with you. Let's get going -- star the repo and reply
with your GitHub username.

Marty
```

Name personalization comes from `src/name-extractor.js`, which parses the recruiter's name from their email signature ("Thanks, Iris"), display name, or email prefix — in that priority order.

---

## Send Paths

First-contact has two send paths depending on the trigger:

| Trigger | Send Path | Why |
|---------|-----------|-----|
| New inbound email (standard/forwarded handler) | Worker -> Cloudflare `send_email` binding | Fast, free, verified address reply |
| Admin poke on zero-message conversation | Worker -> SQS -> Lambda -> SES | Cloudflare binding requires inbound message to reply to; SES can send cold |

Both paths use the same template text. The Lambda path adds a 60-120 second send-pacing delay.

---

## Alternatives Considered

### A. AI-generated first contact

Let Sonnet generate a personalized first response based on the recruiter's email content.

**Rejected:** The recruiter's first email is usually a generic job description. There's nothing to personalize against that justifies the cost and risk. The star test wording has been iterated — AI would "improve" it into something less effective.

### B. Multiple first-contact templates (A/B test)

Rotate between 2-3 templates to test which star conversion rate is higher.

**Rejected for now:** Not enough volume to reach statistical significance. With ~120 conversations total, you'd need months of data. Revisit when volume justifies it.

---

## Consequences

### Positive
- **Zero latency.** Template response goes out in <1 second via Cloudflare binding.
- **Zero cost.** No Bedrock tokens consumed.
- **100% reliability.** No model failures, no quality gate rejections, no retry needed.
- **Consistent star test.** Every recruiter gets the same proven wording.

### Negative
- **No personalization beyond name.** The template doesn't reference the specific job or company. This is intentional — the star test is the priority, not the job.
- **Two send paths.** The Cloudflare binding path and the SQS/Lambda/SES path diverge for the same template.

---

## Related Pages

- [Send Pipeline](Send-Pipeline) — Path 1: First Contact
- [Persona](Persona) — The star push strategy that first contact establishes
- [Architecture](Architecture) — Both send paths in the system diagram
- [ADR-0003: Workers AI to Bedrock](ADR-0003-Workers-AI-to-Bedrock) — AI reserved for follow-up, not first contact
