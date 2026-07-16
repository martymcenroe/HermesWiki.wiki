# Cron Jobs

> All scheduled tasks that keep Hermes running autonomously.

---

## Schedule Overview

| Schedule | CT Time | Name | What It Does | Cost |
|----------|---------|------|--------------|------|
| `0 * * * *` | :00 every hour | starScan+limbo | Checks GitHub stars for unverified usernames; re-pushes stuck SQS messages | $0 |
| `10 * * * *` | :10 every hour | gmailInboxScan | Scans Gmail inbox for recruiter pitches, forwards to Hermes pipeline | $0 |
| `30 12 * * 1-5` | 6:30 AM weekdays | dailyFollowUp | Audit-gated follow-up pokes for unstarred recruiters via SQS/Lambda/Bedrock. **Cap: 2 AI follow-ups (Tier 1)** | ~$1-4/mo |
| `0 14 * * 0` | 9:00 AM Sunday | weeklyFollowUp | Tier 2 follow-up — deterministic template sent to recruiters past Tier 1. **Cap: 14 follow-up sends, then auto-GHOSTED (#496)** | ~$0.10/mo |

---

## starScan+limbo (`0 * * * *`)

**Purpose:** Two jobs bundled into one cron invocation to save Worker triggers.

### Star Scan
- Queries conversations with `github_username` set but `star_verified = 0`
- Checks GitHub API for each candidate (max 50)
- On star match: updates state to `STARRED`, sends owner alert email via SES
- **Resources:** GitHub API (free, authenticated via `GITHUB_API_TOKEN`), D1

### Limbo Sweep
- Finds conversations stuck with `processing_since` older than 10 minutes
- Re-pushes their SQS jobs so Lambda retries
- **Resources:** D1, SQS (free tier)

**Subrequest budget:** ~2 D1 queries + up to 50 GitHub API calls + 1 SES alert = well under 50 limit.

---

## gmailInboxScan (`10 * * * *`)

**Purpose:** Recruiter emails sent to `the recruiter signup inbox` (the signup email on 50+ job boards) never reach Hermes natively. This cron bridges Gmail to the Hermes pipeline automatically.

### Flow

```
Recruiter -> the recruiter signup inbox (Gmail inbox)
    | [hourly cron at :10]
Gmail scanner classifies -> "forward" or "skip"
    | [forward only]
Gmail API messages.send -> me.forward@martymcenroe.ai
    | [Cloudflare Email Routing]
Worker email() -> handleForwarded()
    |
parseForwardedMessage() -> extract original sender
    |
getOrCreateConversation() -> queue AI reply via SQS
```

### Classification Logic (`gmail-classifier.js`)

Default is **forward** -- missing a recruiter pitch is worse than a false positive (Hermes has dedup + bounce detection downstream).

**Skip rules (in order):**
1. Exact sender match: `savedjobunconfirmedemail@postjobfree.com`, `noreply@postjobfree.com`
2. ATS domains: myworkday.com, greenhouse.io, lever.co, icims.com, smartrecruiters.com, jobvite.com, ashbyhq.com, workable.com, taleo.net, brassring.com, ultipro.com, successfactors.com
3. System domains: google.com, amazon.com, linkedin.com, github.com, microsoft.com, etc.
4. Subject patterns: "Complete your application", "Password reset", "Security alert", "Survey", "Auto-reply", "Delivery failure", etc.

Everything else forwards.

### Subrequest Budget (max 15 messages per invocation)

| Operation | Fetches |
|-----------|---------|
| Token refresh | 1 |
| Label list/create | 1-2 |
| List messages | 1 |
| Get details (N) | 15 |
| Send forwards (F <= N) | 15 |
| Batch label | 1 |
| **Worst case** | **35** (under 50 limit) |

### Gmail API Quota

- Daily quota: 1,000,000,000 units
- Per invocation worst case: ~1,631 units (15 messages, all forwarded)
- Hourly for 24 hours: ~39,144 units/day
- **Headroom: 25,000x**

### Secrets Required

| Secret | Source |
|--------|--------|
| `GMAIL_CLIENT_ID` | Google Cloud Console OAuth2 credentials |
| `GMAIL_CLIENT_SECRET` | Google Cloud Console OAuth2 credentials |
| `GMAIL_REFRESH_TOKEN` | OAuth2 offline access grant for `the recruiter signup inbox` |

### Labeling

All processed messages (forwarded AND skipped) receive the `forwarded_to_Hermes` label and are removed from `INBOX`. Failed forwards are NOT labeled, so they'll be retried next hour.

---

## dailyFollowUp (`30 12 * * 1-5`)

**Purpose:** Push audit-gated follow-up pokes to SQS for recruiters who haven't starred yet. Lambda generates draft responses, operator reviews and approves before sending.

### Candidate Selection

A conversation qualifies for Tier 1 (AI) follow-up when ALL of these are true:
- Not in a terminal state (GHOSTED, STARRED, ESCALATED, IGNORED, BOUNCED)
- Not INITIAL (never received a first response)
- Not human-managed
- Not star-verified
- Has at least 1 message
- Last outbound message > 20 hours ago
- `followup_count` < 2 (the Tier 1 / Tier 2 boundary — after 2 AI follow-ups the conversation falls to the weekly follow-up)
- No `processing_since` within the last 10 minutes (not currently in Lambda)
- No pending `audit_result` (awaiting operator review)
- No unanswered inbound (recruiter replied, we haven't responded yet)

### Cost Breakdown

**Per candidate (1 audit job):**

| Step | Model | Input Tokens | Output Tokens | Cost |
|------|-------|:------------:|:-------------:|:----:|
| Main audit call | Sonnet 4.5 | ~1,500 | ~800 | ~$0.0165 |
| Draft regen (30% of jobs) | Sonnet 4.5 | ~300 | ~400 | ~$0.007 |
| **Weighted average** | | | | **~$0.019** |

**Bedrock pricing (cross-region `us.` prefix):**
- Sonnet 4.5: $3.00/M input, $15.00/M output

**Monthly projection:**

| Scenario | Candidates/Day | Weekdays/Month | Monthly Cost |
|----------|:--------------:|:--------------:|:------------:|
| Low (current) | 2 | 22 | ~$0.84 |
| Medium | 5 | 22 | ~$2.09 |
| High | 10 | 22 | ~$4.18 |

Other costs (SQS, Lambda, D1): $0 -- all within free tiers.

---

## weeklyFollowUp (`0 14 * * 0`)

**Purpose:** Tier 2 of the two-tier follow-up system. Recruiters who have exhausted their 2 Tier 1 (AI) follow-ups without responding fall to a weekly deterministic template. No AI, no Lambda, no SQS. Pure Worker → SES.

### Candidate Selection

A conversation qualifies for the weekly follow-up when ALL of these are true:
- Not in a terminal state (GHOSTED, STARRED, ESCALATED, IGNORED, BOUNCED)
- Not INITIAL
- Not permanently muted
- Not human-managed
- Not star-verified
- `followup_count` >= 2 (past Tier 1)
- `followup_count` < 16 (the hard cap — 2 AI + 14 follow-up)
- Last outbound message > 7 days ago (`COOLDOWN_DAYS`)

### Cap & Terminal Transition (#496)

After the **14th** follow-up send, the conversation transitions to `GHOSTED` in the same atomic update as the followup_count increment. Once `GHOSTED`, the candidate query filters it out automatically. The operator can manually re-engage via the dashboard "Re-init" action.

### Template Variants

`src/shared/followup-template.js` defines 8 rotating variants. Selection is `VARIANTS[followup_count % 8]`, so the same recipient sees the same variant once every 8 weeks. Variants range from "Star? [URL] — Marty" (variant 6, minimal) to a 3-sentence pitch with social proof.

Every send includes:
- Personalized greeting from `extractFirstName(sender_name)` (best-effort, omitted if name is missing or looks like an email/company)
- Original conversation subject prefixed with "Re: " (for threading)
- RFC 8058 one-click unsubscribe link (signed with `CALLBACK_SECRET`)

### Cost

- **Per send:** ~$0.0001 (SES only)
- **Per week (40-conversation batch max):** ~$0.004
- **Monthly:** ~$0.02-$0.10

### Subrequest Budget

`BATCH_LIMIT = 40` conversations per invocation. Each sends 1 D1 read, 1 SES send, 2 D1 writes (insertMessage, updateConversation). Well under Worker's 50-subrequest limit.

### Failure Modes

- **Hard bounce:** detected by error containing `MessageRejected`, `Bounce`, or `does not exist`. State → `BOUNCED`. No further sends.
- **Soft failure:** error logged in `messages.error_notes`, state unchanged. Conversation retries next week.

---

## Parallel Execution Safety

The four crons are **fully independent** -- no shared mutable state:

| Cron | Reads | Writes | External APIs |
|------|-------|--------|---------------|
| starScan+limbo | D1 conversations | D1 state updates | GitHub API, SES |
| gmailInboxScan | (nothing in D1) | (nothing in D1) | Gmail API |
| dailyFollowUp | D1 conversations, messages | D1 processing_since | SQS |
| weeklyFollowUp | D1 conversations, messages | D1 followup_count, state (GHOSTED on cap) | SES |

- The 10-minute stagger between hourly jobs means they never overlap in practice
- Even if they did overlap, they touch completely different resources
- D1 handles concurrent reads without issue
- gmailInboxScan has zero D1 interaction -- it only talks to Gmail API

---

## Architectural Limits at Current Volume

| Resource | Limit | Hermes Usage | Headroom |
|----------|:-----:|:------------:|:--------:|
| Cloudflare subrequests | 50/invocation | 35 worst case (Gmail) | 1.4x |
| Gmail API quota | 1B units/day | ~39K/day | 25,000x |
| GitHub API (authenticated) | 5,000 req/hour | ~50/hour | 100x |
| D1 reads | 5M/day | ~5,000/day | 1,000x |
| Workers invocations | 100K/day | ~250/day | 400x |
| SQS requests | 1M/month | ~3,000/month | 333x |
| Lambda invocations | 1M/month | ~1,500/month | 666x |

The tightest constraint is **Cloudflare subrequests** (1.4x headroom on Gmail scanner worst case). In practice, most hourly scans find 0-3 messages, using 5-15 subrequests.

---

## Monitoring

All cron jobs log to the `cron_log` D1 table via `logCronStart()` / `logCronEnd()`:
- `job_name` -- identifies which cron ran
- `status` -- `completed` or `failed`
- `items_processed` -- count of actions taken
- `detail` -- JSON with per-job specifics (candidates checked, stars found, messages forwarded, etc.)
- `error` -- error message on failure

View in the dashboard Stats tab or query directly:
```sql
SELECT * FROM cron_log ORDER BY started_at DESC LIMIT 20;
```

---

## Related Pages

- [Architecture](Architecture) -- Infrastructure overview
- [Cost Management](Cost-Management) -- Full cost breakdown across all services
- [Monitoring](Monitoring) -- Observability and alerting
- [Send Pipeline](Send-Pipeline) -- How forwarded emails flow through Hermes
