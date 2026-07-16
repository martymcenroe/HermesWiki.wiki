# ADR-0006: SES Replaces Resend for Outbound Email

> When your free tier caps at 100 emails/day and you have 94 active conversations, the math does itself.

**Status:** Implemented
**Date:** 2026-02-14

---

## Context

Hermes originally used the **Resend API** for all outbound email that couldn't go through Cloudflare's `send_email` binding (which only works for verified address replies). Resend was chosen for its simple API and generous free tier.

The free tier limitations became blocking:

| Constraint | Resend Free Tier | Impact |
|------------|-----------------|--------|
| Daily limit | 100 emails/day | With 94+ ENGAGING conversations, a single poke sweep could exhaust the quota |
| Rate limit | 2 requests/second | Bulk operations (sweep, daily follow-up) hit throttling |
| Bounce limit | 4% before suspension | Recruiter email addresses are unverified; bounce rates are inherently higher |
| No SQS integration | N/A | Resend requires synchronous API calls from the Worker, blocking execution |

The SQS + Lambda architecture (Phase 2 of the Bedrock migration) naturally positions SES as the outbound email service: Lambda runs in AWS, SES is an AWS service with native SDK support, and SES has no meaningful daily limit once you exit the sandbox.

---

## Decision

**AWS SES** replaces Resend as the primary outbound email service for all Lambda-originated sends.

- **Domain verification:** `martymcenroe.ai` verified with DKIM CNAME records in Cloudflare DNS.
- **SPF:** TXT record includes `amazonses.com`.
- **Production access:** Requested (exits sandbox, removes destination address restrictions).
- **URL isolation:** `isolateUrls()` in `ses-client.js` moves URLs to their own line before sending, preventing RFC 2822 76-character line wrapping from breaking links.

---

## Send Path After Migration

| Scenario | Send Method | Service |
|----------|------------|---------|
| First-contact reply to inbound | `send_email` binding | Cloudflare |
| AI response (via Lambda) | SES SendEmail | AWS |
| Daily follow-up (via Lambda) | SES SendEmail | AWS |
| Poke re-engagement (via Lambda) | SES SendEmail | AWS |
| Retry of failed sends | `sendWithFallback()` | Cloudflare -> Resend (fallback) |

Resend is **retained as an emergency fallback** in `sendWithFallback()` for retries of messages that failed through the primary path. It will be removed entirely once SES production access is confirmed stable.

---

## Alternatives Considered

### A. Stay on Resend, upgrade to paid plan

Resend Pro: $20/month for 50,000 emails/day.

**Rejected:** $20/month for a service we'd use for ~50-200 emails/day. SES costs ~$0.10/1000 emails.

### B. SendGrid or Mailgun

Alternative transactional email services with free tiers.

**Rejected:** Same problem as Resend — external API requiring synchronous calls. SES is already in the same cloud as Lambda.

### C. Cloudflare send_email for everything

Extend the Cloudflare binding to handle all outbound.

**Rejected:** The binding only works for replies to verified inbound addresses. Cold outbound requires a different send path.

---

## Consequences

### Positive
- **No daily limit.** SES production access supports thousands of emails/day.
- **Native Lambda integration.** SES SDK calls from Lambda are fast and reliable (same region, same AWS account).
- **DKIM + SPF.** Proper email authentication reduces spam classification.
- **URL integrity.** `isolateUrls()` prevents the RFC 2822 line-wrapping bug that broke URLs in 17 outbound messages.
- **Cost: ~$0.10-0.50/month.** At current volume, SES cost is negligible.

### Negative
- **SES sandbox period.** Until production access is approved (~24h), SES can only send to verified addresses.
- **Bounce handling.** SES suspends sending if bounce rate exceeds 5%. Need to monitor via SES dashboard and suppress bouncing addresses.
- **Domain reputation.** Sending to unverified recruiter addresses means some will bounce.

---

## Related Pages

- [Send Pipeline](Send-Pipeline) — All 5 send paths and their services
- [Architecture](Architecture) — SES in the AWS stack
- [Monitoring](Monitoring) — SES bounce rate monitoring
- [ADR-0003: Workers AI to Bedrock](ADR-0003-Workers-AI-to-Bedrock) — SES arrives with the Bedrock migration
- [Lessons Learned](Lessons-Learned) — Lesson #5: Resend free tier limits
