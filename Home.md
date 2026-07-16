# Hermes Wiki

Hermes is a personal email-triage system for inbound recruiter outreach. It runs on Cloudflare Workers with AWS Bedrock for language-model inference. Every conversation includes a small qualifying signal — a star on the operator's public GitHub project, [AssemblyZero](https://github.com/martymcenroe/AssemblyZero) — before the operator invests significant attention.

> **First time here? Read the [Executive Summary](Executive-Summary)** — the five-minute version of this wiki.
>
> Want to see how decisions get made? **[Decision Frames](Decision-Frames)** extracts the reusable logic underneath the ADR set.
>
> Reviewing for security or safety? Start with **[Guardrails & Evaluation](Guardrails-and-Evaluation)**, then the threat-model pages: **[OWASP LLM & Agentic Top 10](OWASP-LLM-and-Agentic-Top-10)**, **[MITRE ATT&CK/ATLAS](MITRE-ATTACK-and-ATLAS-Mapping)**, **[NIST Alignment](NIST-Alignment)**.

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

## In production

Numbers from the live system, not projections:

- **1,424 conversations** handled and **6,400+ replies** sent — with **zero recorded failed sends**.
- **~24M tokens** across **3,150+ model calls** over 100+ days of operation, validating the ~$5/month running cost against actuals.
- **3,950+ scheduled runs** (cron), 8 failures — **99.8% completion**.
- **1,600+ automated tests** across 90 suites gate every change.
- A two-stage **Haiku → Sonnet** pipeline separates cheap structured work (intent, extraction) from expensive generation.
- Threat-modeled against the **[OWASP LLM & Agentic Top 10](OWASP-LLM-and-Agentic-Top-10)**, **[MITRE ATT&CK / ATLAS](MITRE-ATTACK-and-ATLAS-Mapping)**, and the **[NIST AI RMF](NIST-Alignment)**.

See [Executive Summary](Executive-Summary) for the full production picture and [Guardrails & Evaluation](Guardrails-and-Evaluation) for how response quality is measured.
