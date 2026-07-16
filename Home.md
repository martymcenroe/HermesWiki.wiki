# Hermes Wiki

Hermes is a personal email-triage system for inbound recruiter outreach. It runs on Cloudflare Workers with AWS Bedrock for language-model inference. Every conversation includes a small qualifying signal — a star on the operator's public GitHub project, [AssemblyZero](https://github.com/martymcenroe/AssemblyZero) — before the operator invests significant attention.

> **First time here? Read the [Executive Summary](Executive-Summary)** — the five-minute version of this wiki.
>
> Want to see how decisions get made? **[Decision Frames](Decision-Frames)** extracts the reusable logic underneath the ADR set.

```mermaid
flowchart TD
    A["Recruiter Email Arrives"] --> B{"Which Address?"}
    B --> |"recruit@ / connect@ / sell2me@"| C["Standard Handler"]
    B --> |"me.forward@"| D["Forwarded Handler"]
    C --> E["Record in D1"]
    D --> E
    E --> F{"First Contact?"}
    F --> |"Yes"| G["Deterministic Template<br/>(no AI)"]
    F --> |"No"| H["Retrieve Knowledge (RAG)"]
    H --> I["Push to SQS"]
    I --> J["Lambda: Classify Intent (Haiku)"]
    J --> K["Lambda: Generate Response (Sonnet)"]
    K --> L{"Safety + Quality Gates"}
    L --> |"Pass"| M["Send via SES"]
    L --> |"Fail"| N["Retry with correction<br/>(max 3)"]
    N --> K
    M --> O["Callback to Worker"]
    O --> P["Update D1 + Forward to Gmail"]
```

## Pages

| Page | Description |
|------|-------------|
| [[About]] | What Hermes is, why it exists, design philosophy, license |
| [[Architecture]] | System design, component diagram, data flow, module map |
| [[Security]] | Safety rails, PII handling, secret management, incident response |
| [[Conversation-State-Machine]] | States, intents, transitions, escalation triggers |
| [[Knowledge-Base]] | RAG pipeline, categories, management, seeding |
| [[Persona]] | Voice and behavior guidelines, qualifying ask, post-star behavior |
| [[Deployment]] | Setup, deploy, rollback, environment configuration |
| [[Dashboard]] | Web UI, auth, roles, admin actions, poke engine |
| [[API-Reference]] | Dashboard API endpoints and usage |

### LLM Operations

| Page | Description |
|------|-------------|
| [[Observability-and-Monitoring]] | CloudWatch alarms, structured logging, cron observability, health endpoint |
| [[Cost-Management]] | Per-message costs, two-stage pipeline rationale, budget tracking |
| [[Guardrails-and-Evaluation]] | Safety gates, quality gates, correction prompts, intent classifier guardrails |
| [[Kill-Switches-and-Rollback]] | Human takeover, terminal states, idempotency, rollback procedures |
| [[Responsible-AI]] | Safety controls, escalation, hostile-tone gate, operator oversight, transparency |

## Quick Links

| Resource | URL |
|----------|-----|
| Dashboard | `https://hermes.martymcenroe.ai/app/` (sign in with GitHub) |
| Runbook | `docs/runbooks/operations.md` |
| Wrangler Tail | `npx wrangler tail --format=json` |

## Cost

Estimated $5-7/month (Bedrock + SES). All Cloudflare services on free tier.

| Service | Tier | Estimated Monthly |
|---------|------|:-----------------:|
| Bedrock (Haiku + Sonnet) | Pay-per-token | $3-5 |
| SES | $0.10/1,000 emails | ~$0.05 |
| Lambda, SQS, CloudWatch | Free tier | $0 |
| Workers, D1, Vectorize, R2 | Free tier | $0 |
| Workers AI (embeddings only) | Free tier | $0 |
| **Total** | | **$5-7** |

See [Cost Management](Cost-Management) for per-message breakdown and budget monitoring.

## Recent Highlights

- **1,600+ tests** across 90 test suites — comprehensive coverage of all modules
- **5 CloudWatch alarms** with SNS alerting for SQS, DLQ, Lambda errors, latency, throttles
- **Hostile tone gate** — 27-phrase blocklist prevents sarcasm and bridge-burning
- **Auto-forward** — starred recruiter interview emails forwarded to owner
- **Send-side idempotency** — DLQ replay can't cause duplicate sends
- **Cron observability** — `cron_log` table with structured `result_detail` JSON
- **9-module dedup refactor** — eliminated duplication across shared modules
- **`needs_reply` labels** — starred recruiter inbound emails flagged for attention
