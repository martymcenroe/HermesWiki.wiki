# Observability & Monitoring

> LLM systems fail silently — a model can degrade without throwing errors. Observability means detecting when "technically working" stops meaning "working well."

---

## CloudWatch Alarms

Five alarms cover the critical failure modes. All route through the `hermes-alerts` SNS topic to email.

| Alarm | Metric | Threshold | Rationale |
|-------|--------|-----------|-----------|
| **SQS Queue Depth** | `ApproximateNumberOfMessagesVisible` | > 50 for 5 min | Lambda not consuming — either crashed or throttled |
| **DLQ Depth** | `ApproximateNumberOfMessagesVisible` (DLQ) | > 0 for 1 min | Any DLQ message means a job failed 3 times — investigate immediately |
| **Lambda Errors** | `Errors` | > 0 for 5 min | Code bug or dependency failure |
| **Lambda p90 Latency** | `Duration` p90 | > 120s for 10 min | Bedrock slowdown or infinite retry loop |
| **Lambda Throttles** | `Throttles` | > 0 for 5 min | Concurrency limit hit — increase reserved concurrency |

```mermaid
flowchart LR
    CW["CloudWatch Metric"] --> AL["Alarm Triggers"]
    AL --> SNS["hermes-alerts SNS Topic"]
    SNS --> EMAIL["Email Notification"]
    SNS --> DASH["Dashboard /api/health"]
```

---

## Structured Logging

### Worker Logs (Cloudflare)

Three structured event types emitted by `src/observability.js`:

**AI Interaction Log** (`type: "ai_interaction"`):
- `conversation_id`, `sender`, `state_before`, `state_after`
- `intent`, `intent_confidence`, `action`
- `tokens_in`, `tokens_out`, `model`
- `safety_passed`, `safety_reasons[]`
- `fallback` (boolean), `latency_ms`, `error`

**Escalation Log** (`type: "escalation"`):
- `conversation_id`, `sender`, `reasons[]`, `message_count`

**Knowledge Retrieval Log** (`type: "knowledge_retrieval"`):
- `conversation_id`, `query_length`, `results_count`, `categories[]`, `latency_ms`

### Lambda Logs (CloudWatch)

Lambda logs to `/aws/lambda/hermes-ai-handler`. Key patterns:

| Pattern | Meaning |
|---------|---------|
| `Processing job: inbound_reply` | AI pipeline started |
| `classifyIntent result:` | Haiku classification (intent + confidence) |
| `generateResponse tokens:` | Sonnet token usage |
| `First-contact send OK` / `FAILED` | Template delivery |
| `Callback attempt N failed` | Worker unreachable |
| `Pipeline error for` | Unhandled exception (SQS will retry) |

```bash
# Tail Lambda logs
aws logs tail /aws/lambda/hermes-ai-handler --follow --format short
```

---

## Cron Observability

### `cron_log` Table (Migration 0022, extended 0024)

Every cron execution is recorded with structured results.

```sql
CREATE TABLE cron_log (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  cron_name TEXT NOT NULL,
  cron_schedule TEXT,
  started_at TEXT NOT NULL,
  completed_at TEXT,
  status TEXT DEFAULT 'running',   -- running | completed | failed
  error_message TEXT,
  items_processed INTEGER DEFAULT 0,
  result_detail TEXT               -- Structured JSON (migration 0024)
);
```

### Helpers (`src/cron-log.js`)

```
logCronStart(db, name, schedule) → logId
logCronEnd(db, logId, status, items, error, detail) → void
```

`result_detail` stores structured JSON per cron type — counts, error breakdowns, skip reasons. The dashboard CronHealth accordion surfaces this with filter breakdowns.

### Cron Schedule

| Schedule | Handler | Description |
|----------|---------|-------------|
| `0 */6 * * *` | Retry | Re-send failed messages (every 6h) |
| `30 12 * * 1-5` | Daily follow-up | 6:30 AM CT weekdays |
| `0 * * * *` | Star scan + limbo | Hourly star verification, limbo cleanup |

---

## Dashboard Health

### `/api/health` Endpoint

Returns system health snapshot:
- **Stuck conversations**: Conversations in non-terminal states with no activity for > 48h
- **Last outbound**: Timestamp of most recent sent message
- **Failed sends**: Count of `send_success = 0` in last 24h
- **Cron log**: Recent cron executions with status

### Observability Tab

Available at `https://hermes.martymcenroe.ai/app/`:
- Failed sends in last 24h (with conversation links)
- Internal metrics (inbound count, outbound count, AI calls, star verifications)
- 14-day activity chart (messages per day)
- CronHealth accordion with filter breakdowns from `result_detail`
- Clear Failed Sends button

---

## SQS / DLQ Monitoring

### Queue Health

```bash
# Check main queue depth
MSYS_NO_PATHCONV=1 aws sqs get-queue-attributes \
  --queue-url https://sqs.us-east-1.amazonaws.com/<redacted>/hermes-ai-queue \
  --attribute-names ApproximateNumberOfMessages

# Check DLQ depth
MSYS_NO_PATHCONV=1 aws sqs get-queue-attributes \
  --queue-url https://sqs.us-east-1.amazonaws.com/<redacted>/hermes-ai-dlq \
  --attribute-names ApproximateNumberOfMessages
```

### DLQ Replay Procedure

```bash
# Replay all DLQ messages back to main queue
MSYS_NO_PATHCONV=1 aws sqs start-message-move-task \
  --source-arn arn:aws:sqs:us-east-1:<redacted>:hermes-ai-dlq \
  --destination-arn arn:aws:sqs:us-east-1:<redacted>:hermes-ai-queue
```

Messages in DLQ retain their original payload. Send-side idempotency (via `sqs_message_id` dedup in D1) prevents duplicate sends on replay.

---

## SES Monitoring

| Metric | Threshold | Action |
|--------|-----------|--------|
| Bounce rate | > 5% | SES suspension risk — check suppression list |
| Complaint rate | > 0.1% | Reputation risk — review outbound content |
| Send volume | 0 for 24h | Pipeline broken — check Lambda + SQS |

Monitor at: AWS Console > SES > Account dashboard

---

## Quality Gate Telemetry

Every quality gate failure is logged with a specific failure code in the `messages` table (`error_notes` column). Codes follow the pattern `{check}:{detail}`:

- `hostile_tone:your_loss`, `hostile_tone:good_luck_filling`
- `missing_star_push`, `star_leak`
- `too_long_9_sentences`
- `forbidden_phrase:thrilled`, `forbidden_phrase:leveraging`
- `wrong_location:austin`

Aggregating these over time reveals which quality issues are most common:

```sql
-- Top quality gate failures in the last 30 days
SELECT error_notes, COUNT(*) as count
FROM messages
WHERE error_notes IS NOT NULL
  AND created_at > datetime('now', '-30 days')
GROUP BY error_notes
ORDER BY count DESC;
```

This telemetry drives correction prompt tuning and persona instruction refinement. The hostile tone gate, for example, was added after observing that `forbidden_phrase` failures weren't catching tone issues — the model could avoid AI-slop words while still being condescending.

---

## Bedrock Usage

- **Token consumption**: AWS Cost Explorer filtered by Amazon Bedrock
- **Throttle detection**: CloudWatch `ThrottlingException` metric
- **Model access**: Verify model agreements accepted via Bedrock console
- **Cost tracking**: See [Cost Management](Cost-Management) for per-message breakdown

---

## Troubleshooting Quick Reference

| Symptom | Check | Likely Cause |
|---------|-------|-------------|
| No AI responses going out | CloudWatch Lambda logs | Lambda error, Bedrock throttle, or SQS issue |
| "Callback failed" in wrangler tail | CALLBACK_SECRET match | Secret rotated on one side but not the other |
| DLQ depth > 0 | DLQ messages | Lambda crashing — check CloudWatch for stack trace |
| SES bounce rate rising | SES suppression list | Sending to invalid addresses — add suppression |
| Dashboard shows stale data | Worker deploy status | Worker redeploying; Ctrl+Shift+R to clear cache |
| Cron not running | `cron_log` table | Check `status` column — `failed` entries have `error_message` |
| Star scan missing stars | GitHub API rate limit | 60 req/hr shared across Cloudflare Worker IPs (unauthenticated) |

---

## Diagnostic Trick

`wrangler dev --remote` + curl to `/api/admin/followup` reproduces cron behavior with visible errors. The HTTP handler catches what `ctx.waitUntil()` in cron silently swallows.

---

## Related Pages

- [Standards & Compliance](Standards-and-Compliance) — Framework mapping (OWASP, MITRE ATT&CK/ATLAS, NIST)
- [Architecture](Architecture) — System components being monitored
- [Cost Management](Cost-Management) — Budget tracking and per-message costs
- [Kill Switches & Rollback](Kill-Switches-and-Rollback) — When alarms fire, what to do
- [Send Pipeline](Send-Pipeline) — The paths being monitored
