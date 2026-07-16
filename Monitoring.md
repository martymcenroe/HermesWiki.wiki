# Monitoring

> This page has moved. See **[Observability & Monitoring](Observability-and-Monitoring)** for the full guide covering CloudWatch alarms, structured logging, cron observability, dashboard health, SQS/DLQ monitoring, SES monitoring, and Bedrock usage tracking.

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
| Recruiter got two responses | `sqs_message_id` dedup | Check if DLQ replay occurred — idempotency should prevent this |

---

## Related Pages

- [Observability & Monitoring](Observability-and-Monitoring) — Full monitoring guide
- [Architecture](Architecture) — System components being monitored
- [Kill Switches & Rollback](Kill-Switches-and-Rollback) — When monitoring finds problems
