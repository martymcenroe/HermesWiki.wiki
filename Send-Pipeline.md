# Send Pipeline

> Five paths, one destination. Every outbound email in Hermes follows one of these routes.

---

## Overview

Hermes has 5 distinct send paths depending on what triggered the outbound email. All paths ultimately deliver an email to a recruiter, but they differ in how the content is generated, which service sends it, and what happens on failure.

```mermaid
flowchart TD
    subgraph "Triggers"
        T1["New Inbound<br/>(no prior outbound)"]
        T2["Recruiter Reply<br/>(active conversation)"]
        T3["Daily Cron<br/>(8 AM CT)"]
        T4["Admin Poke<br/>(dashboard)"]
        T5["Retry Cron<br/>(every 6h)"]
    end

    subgraph "Processing"
        FC["First Contact<br/>Deterministic template"]
        AI["AI Pipeline<br/>Haiku classify + Sonnet generate"]
        FU["Follow-up<br/>Escalating urgency"]
        PK["Poke<br/>Re-init + AI"]
        RT["Retry<br/>Re-send original body"]
    end

    subgraph "Send Method"
        CF["Cloudflare<br/>send_email binding"]
        SES["SES<br/>via Lambda"]
        FB["sendWithFallback<br/>CF binding → Resend"]
    end

    T1 --> FC
    T2 --> AI
    T3 --> FU
    T4 --> PK
    T5 --> RT

    FC -->|"Reply to inbound"| CF
    FC -->|"Zero-message conv<br/>(via poke)"| SES
    AI --> SES
    FU --> SES
    PK --> SES
    RT --> FB

    SES --> OK{"Send OK?"}
    CF --> OK
    FB --> OK
    OK -->|"Yes"| D1["Update D1<br/>send_success = 1"]
    OK -->|"No"| FAIL["Record failure<br/>send_success = 0"]
    FAIL --> T5
```

---

## Path 1: First Contact

**Trigger:** New conversation with no prior outbound message.

**Content:** Deterministic template (`src/first-contact.js`). No AI. Asks the recruiter to star the repo before receiving the resume.

**Send method:** SQS → Lambda → SES (all paths now go through the async pipeline).

**Personalization:** First name extracted from email signature, display name, or email prefix (`src/name-extractor.js`).

See [ADR-0005](ADR-0005-Deterministic-First-Contact) for why first contact is not AI-generated.

---

## Path 2: AI Response

**Trigger:** Recruiter sends an email to an active conversation.

**Pipeline:**
1. Worker records inbound in D1
2. Worker retrieves knowledge from Vectorize (top-3 items)
3. Worker pushes job to SQS with conversation history + knowledge
4. Lambda classifies intent (Haiku, ~200ms)
5. Lambda generates response (Sonnet, ~3-5s)
6. Lambda runs quality gates (safety + quality)
7. Lambda adds a 60-120s send-pacing delay
8. Lambda sends via SES
9. Lambda callbacks to Worker (HMAC-signed)
10. Worker updates D1

**Send method:** SES via Lambda.

**Failure handling:** If callback fails, the email was sent but D1 doesn't know. See #57.

---

## Path 3: Daily Follow-up

**Trigger:** Cron at `30 12 * * 1-5` (6:30 AM CT weekdays). Finds conversations with `updated_at < 20 hours ago`.

**Content:** AI-generated follow-up, calibrated by `followup_count`. The tone stays professional throughout and the sequence is bounded — it ends automatically at the cap:

| Follow-up # | Tone | Approach |
|:-----------:|------|----------|
| 1 | Casual | Gentle reminder about the star |
| 2 | Direct | Polite restatement of the ask |
| 3 | Firm | Professional reminder |
| 4 | Firm | Final reminder before wind-down |
| 5 | Closing | Follow-ups end → GHOSTED |
| Day 7 | Re-init | Reset to INITIAL, cycle restarts |

**Send method:** SQS → Lambda → SES with 60-900s jitter delay.

**Constraints:** Weekday only (skip Sat/Sun). LIMIT 20 per run (#62).

---

## Path 4: Poke (Admin Re-engagement)

**Trigger:** Admin clicks "Poke" in the dashboard.

**Pipeline:**
1. Reset conversation state to INITIAL
2. Load first inbound message + conversation history + knowledge
3. Push to SQS as `jobType: "poke"` (or `"first_contact"` for zero-message convs)
4. Lambda processes as if the recruiter's original email just arrived
5. Sends via SES, callbacks to Worker

**Send method:** SQS → Lambda → SES.

**Variants:**
- **Re-init:** Reset state only (no AI, no send)
- **Poke:** Re-init + AI pipeline + send
- **Sweep:** Filter conversations by criteria + bulk poke

---

## Path 5: Retry (Failed Send Recovery)

**Trigger:** Cron every 6 hours (`0 */6 * * *`).

**Pipeline:**
1. Query `messages` table for `send_success = 0 AND attempts < 3`
2. Re-send original `body_text` via `sendWithFallback()`
3. Increment `retry_count`
4. After 5 failures: escalate to manual review

**Send method:** `sendWithFallback()` — tries Cloudflare binding first, falls back to Resend API.

**Known issue:** Legacy `retryFailedSends()` overwrites AI responses with generic templates (#66).

---

## Send-Side Idempotency

DLQ replay can reprocess jobs that were already sent. The `sqs_message_id` column in the `messages` table prevents duplicate sends:

1. Lambda callback includes the SQS message ID
2. Worker checks: `SELECT id FROM messages WHERE sqs_message_id = ? LIMIT 1`
3. If found → skip insertion, return `{ok: true, duplicate: true}`
4. If not found → proceed with normal processing

**Fail-open pattern:** If the dedup check itself fails (D1 unreachable), the message is sent anyway. A potential duplicate is better than a lost message.

---

## `needs_reply` Label

When a starred recruiter sends an inbound message:
- The conversation is labeled `needs_reply` via `conversation_labels` table
- The label surfaces in the dashboard Attention tab
- Cleared automatically when an outbound message is sent

This ensures starred recruiter emails (which don't get AI responses) are noticed by the owner.

---

## Auto-Forward for Starred Interviews

When a starred recruiter sends an email containing interview signals, it is auto-forwarded to `martymcenroe@gmail.com`:

**Signal detection** (`hasInterviewSignals()`):
- Keywords: interview, conference call, video call, phone screen, confirm your availability, schedule a call, scheduling, calendar invite, hiring manager has requested
- URLs: teams.microsoft.com, zoom.us, meet.google.com, webex.com, calendly.com, chime.aws

**Forward format:**
- Subject: `[Hermes] Interview/Action needed: {original subject} (Conv #{id})`
- Body: Starred recruiter email, message body, dashboard link

---

## URL Integrity

All SES sends pass through `isolateUrls()` which moves URLs to their own line before sending. This prevents RFC 2822 76-character line wrapping from breaking links — a bug that affected 17 outbound messages before the fix.

---

## Related Pages

- [Architecture](Architecture) — Where the send pipeline fits in the system
- [Monitoring](Monitoring) — Tracking send success rates
- [ADR-0005: Deterministic First Contact](ADR-0005-Deterministic-First-Contact) — Why Path 1 uses a template
- [ADR-0006: SES over Resend](ADR-0006-SES-Replaces-Resend) — Why SES is the primary send service
- [Roadmap](Roadmap) — Open issues affecting the send pipeline (#57, #58, #62, #66)
