# Kill Switches & Rollback

> Every autonomous system needs an off switch. Hermes has several, operating at different granularities — from killing a single conversation to shutting down the entire pipeline.

---

## Kill Switch Decision Tree

```mermaid
flowchart TD
    START["Something is wrong"] --> Q1{"Scope?"}
    Q1 -->|"One conversation"| CONV["Per-Conversation Kill"]
    Q1 -->|"All AI responses"| PIPE["Pipeline Kill"]
    Q1 -->|"All email processing"| FULL["Full Shutdown"]

    CONV --> C1["Set is_human_managed = true"]
    CONV --> C2["Transition to GHOSTED / ESCALATED"]

    PIPE --> P1["SQS: purge queue"]
    PIPE --> P2["Lambda: set concurrency to 0"]

    FULL --> F1["Cloudflare: disable email routing"]
    FULL --> F2["Worker: wrangler rollback"]

    C1 --> VERIFY["Verify in dashboard"]
    C2 --> VERIFY
    P1 --> VERIFY
    P2 --> VERIFY
    F1 --> VERIFY
    F2 --> VERIFY
```

---

## Per-Conversation Controls

### Human Takeover (`is_human_managed`)

Stops all AI processing for a single conversation. The dashboard toggle sets this flag.

```sql
UPDATE conversations SET is_human_managed = 1 WHERE id = ?
```

When `is_human_managed = true`:
- Inbound emails are recorded but not replied to
- Daily follow-ups skip the conversation
- Poke engine skips the conversation
- Retry handler skips the conversation

The owner manages the conversation manually via the dashboard or direct email.

### Terminal States as Kill Switches

Five terminal states stop all auto-response:

| State | Meaning | How It's Set |
|-------|---------|-------------|
| `STARRED` | Recruiter starred the repo — mission accomplished | Star verification scan |
| `GHOSTED` | Recruiter stopped responding or was rejected | Follow-up day 5, rejection intent |
| `ESCALATED` | Legal threat or allowlisted company detected | Auto-escalation from quality gates |
| `IGNORED` | Unsubscribe request | Unsubscribe intent detection |
| `BOUNCED` | Email delivery permanently failed | SES bounce notification |

Once in a terminal state, `advanceState()` returns `NONE` for any intent — the conversation is frozen.

### Ghost a Specific Conversation

```bash
wrangler d1 execute hermes-db --command "UPDATE conversations SET state = 'GHOSTED' WHERE id = 123"
```

---

## Send-Side Idempotency

DLQ replay can reprocess messages that were already sent. The idempotency layer prevents duplicate sends.

**Mechanism:** `sqs_message_id` column in the `messages` table. Lambda callback checks:

```sql
SELECT id FROM messages WHERE sqs_message_id = ? LIMIT 1
```

- If found: skip insertion, clear `processing_since`, return `{ok: true, duplicate: true}`
- If not found: proceed with normal processing

**Fail-open pattern:** If the dedup check itself fails (D1 unreachable), the message is sent anyway. A potential duplicate is better than a lost message.

### Stale Follow-Up Detection

Follow-ups enqueued before a recruiter's reply are discarded:

```sql
SELECT created_at FROM messages
WHERE conversation_id = ? AND direction = 'inbound'
ORDER BY created_at DESC LIMIT 1
```

If `lastInbound.created_at > payload.enqueuedAt`, the follow-up is stale — the recruiter replied while the job was queued. Discarded with `{ok: true, stale: true}`.

---

## SQS DLQ as Circuit Breaker

Jobs failing 3 times land in the Dead Letter Queue. This is an automatic circuit breaker:

1. **Detection**: CloudWatch alarm fires when DLQ depth > 0
2. **Investigation**: Read DLQ messages to identify failure pattern
3. **Fix**: Deploy code fix or resolve infrastructure issue
4. **Replay**: `aws sqs start-message-move-task` replays DLQ back to main queue
5. **Idempotency**: Dedup layer prevents double-sends on replay

---

## Infrastructure Rollback

### Lambda Rollback

```bash
# Redeploy previous version via CDK
cd infra && npx cdk deploy HermesAiStack
```

SQS messages are preserved during Lambda downtime — they'll process when Lambda recovers. Visibility timeout (120s) prevents messages from being consumed by the broken version during rollback.

### Worker Rollback

```bash
# Roll back to previous Worker deployment
wrangler rollback
```

Instant rollback to the last known-good deployment. All Cloudflare bindings (D1, Vectorize, R2) are unaffected.

### Callback Secret Rotation

The callback secret must match on both sides (SSM parameter for Lambda, Cloudflare secret for Worker).

```bash
# 1. Generate new secret
NEW_SECRET=$(openssl rand -hex 32)

# 2. Update SSM (Lambda reads from here)
MSYS_NO_PATHCONV=1 aws ssm put-parameter \
  --name /hermes/callback-secret \
  --value "$NEW_SECRET" \
  --type SecureString \
  --overwrite

# 3. Update Worker secret
echo "$NEW_SECRET" | wrangler secret put CALLBACK_SECRET

# 4. Verify — send a test poke from the dashboard
```

**Warning:** If only one side is updated, Lambda callbacks will fail with HMAC mismatch. Always update both in the same maintenance window.

---

## Auto-Approve Safety Checks

The daily cron audit auto-approves results only when ALL conditions are met:

| Check | Requirement |
|-------|-------------|
| Confidence | >= 0.85 |
| Action | `send_follow_up` or `send_resume` only |
| Channel | Reachable (not bounced) |
| Draft | Present and > 20 characters |

Any condition unmet → queued for manual review in the dashboard Attention tab.

---

## Emergency Procedures

### Stop All Email Processing

Disable email routing rules in Cloudflare Dashboard > Email Routing. This prevents any email from reaching the Worker.

### Purge SQS Queue

```bash
MSYS_NO_PATHCONV=1 aws sqs purge-queue \
  --queue-url https://sqs.us-east-1.amazonaws.com/<redacted>/hermes-ai-queue
```

**Warning:** This destroys all pending jobs. Use only when the queue contains poison messages.

### Disable Lambda

```bash
MSYS_NO_PATHCONV=1 aws lambda put-function-concurrency \
  --function-name hermes-ai-handler \
  --reserved-concurrent-executions 0
```

This effectively pauses Lambda. Messages accumulate in SQS (14-day retention) until Lambda is re-enabled.

---

## Related Pages

- [Standards & Compliance](Standards-and-Compliance) — Framework mapping (OWASP, MITRE ATT&CK/ATLAS, NIST)
- [Observability & Monitoring](Observability-and-Monitoring) — Detecting when kill switches are needed
- [Guardrails & Evaluation](Guardrails-and-Evaluation) — Automated checks before kill switches
- [Security & Safety](Security) — Threat model and safety rails
- [Send Pipeline](Send-Pipeline) — The paths these switches affect
