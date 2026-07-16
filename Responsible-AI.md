# Responsible AI

> Hermes is an autonomous AI system that sends emails on behalf of a real person. Every design decision prioritizes preventing harm — to recipients, to the operator, and to the email ecosystem.

---

## Deterministic First Contact

The first email to any recruiter is a hardcoded template, not AI-generated ([ADR-0005](ADR-0005-Deterministic-First-Contact)). This eliminates the risk of the model inventing prior conversation context, false confirmations, or otherwise misrepresenting the operator on the most consequential message in the thread. The AI pipeline only engages after the recruiter responds to the deterministic template.

## Disclosure

Every first-contact template includes an explicit footer disclosing that the email and subsequent replies in the thread are sent by an autonomous email triage system, with a link to the operator's portfolio for details. The disclosure runs only on first contact — not on follow-ups, not on the weekly template — because the recipient has already been informed via the first message; the disclosure does not need to repeat.

Why first contact only and not every message: a disclosure that repeats on every reply trains recipients to ignore it. Putting it on the message they read most carefully — the one that introduces the unusual interaction pattern — is the placement that actually communicates.

The disclosure is in the system's deterministic-template path. It is not subject to AI generation; the wording cannot drift.

---

## Hostile Tone Prevention

**Type:** Soft quality gate (retry with correction prompt)

27 phrase patterns catch sarcasm, condescension, guilt-tripping, and bridge-burning language. Examples:

- Guilt-tripping: "tells me everything I need to know", "good luck filling"
- Condescension: "you clearly", "if you can't even", "how hard is it"
- Bridge-burning: "your loss", "don't bother", "waste my time"
- Unprofessional: "honestly pathetic", "laughable", "disappointing"

On detection, the correction prompt instructs the model to rewrite with a professional, friendly tone. This gate was added after observing that persistent communication can drift into hostile territory in adversarial threads.

---

## Escalation on Legal Threats

Legal threat detection is automatic and terminal.

**Trigger words:** lawyer, attorney, legal action, lawsuit, litigation, cease and desist, subpoena, court order, legal counsel

**Response:** Conversation transitions to `ESCALATED` state → all auto-response stops → conversation appears in dashboard Attention tab for human review.

No AI response is generated or sent. The system errs on the side of silence.

---

## Human Oversight

### Dashboard Audit Queue

Every AI-generated email is visible in the dashboard with full context:
- The recruiter's email
- The AI's draft response
- Intent classification and confidence score
- Quality gate results (pass / fail with specific codes)
- Token usage and model used

### Attention Queue

Conversations requiring human attention surface in a dedicated tab:
- Escalated conversations (legal threats, allowlisted companies)
- Failed quality gates after max retries
- High-value conversations the operator flagged
- Cold inbound from senders not yet vetted

### Manual Approval

For non-auto-approved drafts, the operator reviews and approves or rejects:
- Approve → action executes (send follow-up, send resume link)
- Reject → conversation flagged, no action taken

### Viewer Tokens

Time-limited, read-only access tokens (4-hour TTL) allow external reviewers to inspect conversations. Recruiter emails are anonymized at render time (sender addresses masked, phone numbers redacted).

---

## Cold Inbound Defaults to Human-Managed

The Trust Model change in spring 2026 made cold direct inbound to the public system address default to `is_human_managed = 1`. The conversation is recorded; the AI does not generate a reply until the operator decides to release it back to the AI pipeline. This was added after a real hiring conversation was mishandled by auto-engagement on a cold inbound address — see [Lessons Learned](Lessons-Learned).

---

## Post-Star Behavior Change

Once a recruiter stars the project, the entire interaction shifts:

| Aspect | Pre-Star | Post-Star |
|---|---|---|
| Qualifying ask | Every reply | Not mentioned again |
| GitHub references | Linked in context | Stripped from replies |
| Information sharing | Concise, focused | Cooperative, generous |

This is enforced by the `star_leak` quality gate that blocks any star / GitHub / project reference in post-star responses. Soft gate — triggers a correction prompt that instructs the model to remove the references.

---

## Hallucination Blocking

The audit pipeline detects false-confirmation claims — for example, the model claiming "I see you starred the repo" when the star has not been verified. This prevents the system from prematurely ending a flow on a hallucinated event.

---

## Prompt Injection Defense

The prompt structure isolates untrusted content by role:

```
[SYSTEM] Voice and behavior guidelines (from code)
[SYSTEM] State-specific guidance (from code)
[SYSTEM] Knowledge base items (curated by operator, from D1)
---
[USER]   Recruiter's email body         ← Only untrusted content
[ASSISTANT] Previous AI responses
[USER]   Latest recruiter email          ← Only untrusted content
```

- Recruiter emails are always in the `user` role — never injected into the system prompt
- Knowledge base entries are curated by the operator through the dashboard
- System prompt content is assembled from hardcoded code, not from recipient input
- No prompt content is derived from recruiter-controlled data

---

## Transparency

- **Public documentation**: All design documentation (including this page) is published at [martymcenroe/HermesWiki](https://github.com/martymcenroe/HermesWiki)
- **Documented architecture**: Quality gates, safety controls, and design decisions are documented in full
- **Audit trail**: Every AI interaction is logged with intent, confidence, model, tokens, and gate results

---

## Related Pages

- [Standards & Compliance](Standards-and-Compliance) — Framework mapping (OWASP, MITRE ATT&CK/ATLAS, NIST)
- [Guardrails & Evaluation](Guardrails-and-Evaluation) — Technical details of safety and quality gates
- [Kill Switches & Rollback](Kill-Switches-and-Rollback) — Emergency controls
- [Security & Safety](Security) — Threat model and secret management
- [Persona](Persona) — Voice and behavior guidelines
- [Lessons Learned](Lessons-Learned) — What failed and what changed because of it
