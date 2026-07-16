# Architecture

> *"The message is the important thing. The messenger is expendable."* — The Clacks Protocol

---

## System Overview

Hermes is a hybrid-cloud system. **Cloudflare's edge** handles email ingress, the dashboard, data storage, and RAG retrieval. **AWS** handles the computationally expensive work: LLM inference, async processing, and outbound email delivery.

The two halves communicate through SQS (Worker → Lambda) and HMAC-authenticated HTTP callbacks (Lambda → Worker).

```mermaid
flowchart TD
    subgraph CF["Cloudflare Edge"]
        EM["Email Routing<br/>recruit@ / connect@<br/>sell2me@ / me.forward@"]
        WK["Worker<br/>index.js"]
        D1["D1 Database<br/>hermes-db"]
        VZ["Vectorize<br/>hermes-knowledge<br/>(384-dim cosine)"]
        EMB["Workers AI<br/>BGE Small EN v1.5<br/>(embeddings only)"]
        R2["R2 Bucket<br/>hermes-assets"]
        DASH["Dashboard<br/>React SPA (Vite)<br/>static assets in R2"]
    end

    subgraph AWS["Amazon Web Services"]
        SQS["SQS Queue<br/>hermes-ai-queue"]
        DLQ["SQS DLQ<br/>hermes-ai-dlq"]
        LAMBDA["Lambda<br/>hermes-ai-handler<br/>(Node.js 20, ARM64)"]
        BEDROCK["Bedrock<br/>Converse API"]
        SES["SES<br/>martymcenroe.ai<br/>(DKIM verified)"]
    end

    subgraph EXT["External"]
        GM["Gmail<br/>Monitoring copy"]
        GH["GitHub API<br/>Star verification"]
    end

    EM -->|"Inbound email"| WK
    WK --> D1
    WK --> VZ
    VZ --> EMB
    WK -->|"Forward copy"| GM
    WK -->|"Push job + knowledge"| SQS
    SQS --> LAMBDA
    SQS -->|"3 failures"| DLQ
    LAMBDA --> BEDROCK
    LAMBDA -->|"Send reply"| SES
    LAMBDA -.->|"POST /api/callback<br/>(HMAC-SHA256)"| WK
    DASH --> D1
    WK --> GH
    WK --> R2
```

---

## Request Flow: Inbound Email

Every recruiter email follows this path from arrival to AI-generated reply.

```mermaid
sequenceDiagram
    participant R as "Recruiter"
    participant CF as "Cloudflare<br/>Email Routing"
    participant W as "Worker"
    participant DB as "D1"
    participant VZ as "Vectorize"
    participant GM as "Gmail"
    participant SQ as "SQS"
    participant L as "Lambda"
    participant BR as "Bedrock"
    participant SE as "SES"

    R->>CF: Send email to recruit@
    CF->>W: email() handler
    W->>GM: message.forward() (always first)
    W->>DB: getOrCreateConversation()
    W->>DB: insertMessage(inbound)

    alt Starred Recruiter
        W-->>W: Skip AI (already starred)
    else First Contact (no prior outbound)
        W->>SE: Deterministic template (no AI)
        W->>DB: insertMessage(outbound)
    else Returning Conversation
        W->>VZ: retrieveKnowledge(email body)
        VZ-->>W: Top-3 knowledge items
        W->>SQ: pushToSQS(job + knowledge + history)
        Note over SQ,L: Async handoff — Worker returns immediately
        SQ->>L: Trigger (batchSize: 1)
        L->>BR: Stage 1: classifyIntent (Haiku)
        BR-->>L: Intent + confidence
        L->>L: advanceState(current, intent)
        L->>BR: Stage 2: generateResponse (Sonnet)
        BR-->>L: AI response
        L->>L: validateSafety() + validateQuality()
        L->>SE: Send reply email
        SE-->>R: Outbound email
        L->>W: POST /api/callback (HMAC signed)
        W->>DB: updateConversation + insertMessage(outbound)
    end
```

---

## SQS Job Payload

The Worker pre-retrieves knowledge items ([ADR-0001](ADR-0001-RAG-Stays-on-Cloudflare)) and sends everything Lambda needs in a single SQS message.

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `jobType` | string | Worker | `inbound_reply`, `follow_up`, `poke`, `first_contact` |
| `conversationId` | int | D1 | Conversation primary key |
| `senderEmail` | string | D1 | Recruiter's email address |
| `toAddress` | string | D1 | Which Hermes address received the email |
| `emailBody` | string | Inbound | Raw email body text |
| `subject` | string | Inbound | Email subject line |
| `messageId` | string | Inbound | RFC 5322 Message-ID |
| `conversationState` | string | D1 | Current state (e.g., ENGAGING) |
| `messageCount` | int | D1 | Total messages in conversation |
| `followupCount` | int | D1 | Follow-ups sent so far |
| `history` | array | D1 | Last N messages (role + content) |
| `knowledgeItems` | array | Vectorize | Pre-retrieved RAG items |
| `callbackUrl` | string | env | `https://hermes.martymcenroe.ai/api/callback` |
| `callbackSecret` | string | env | HMAC-SHA256 shared secret |

---

## Lambda Callback Contract

After processing, Lambda POSTs back to the Worker with these fields.

| Field | Type | Description |
|-------|------|-------------|
| `conversationId` | int | Which conversation to update |
| `success` | bool | Pipeline completed without error |
| `sendSuccess` | bool | SES send succeeded |
| `response` | string | The AI-generated email body |
| `newState` | string | State to transition to (if any) |
| `intent` | string | Classified intent |
| `aiModel` | string | Bedrock model ID used |
| `tokensIn` | int | Input tokens consumed |
| `tokensOut` | int | Output tokens generated |
| `templateUsed` | string | Template ID (for first-contact) |
| `sendVia` | string | `ses` |
| `error` | string | Error message (if failed) |

---

## Two-Stage AI Pipeline

Lambda uses two Bedrock models in sequence via the Converse API.

| Stage | Model | Purpose | Temperature |
|-------|-------|---------|-------------|
| **Extract** | Claude Haiku | Classify intent, extract structured data | 0.1 |
| **Construct** | Claude Sonnet | Generate conversational email response | 0.7 |

The Extract stage returns structured JSON (intent, confidence, extracted entities). The Construct stage receives the full context (persona, state instructions, knowledge items, conversation history, star push instruction) and generates the reply.

After generation and quality gate validation, Lambda adds a **60-120 second send-pacing delay** before sending via SES. This spaces outbound sends to a natural cadence and avoids burst-sending.

---

## RAG Pipeline

Knowledge retrieval stays on Cloudflare ([ADR-0001](ADR-0001-RAG-Stays-on-Cloudflare)). The Worker embeds, searches, and serializes results into the SQS payload.

```mermaid
flowchart TD
    A["Recruiter's Email Body"] --> B["Generate Embedding<br/>BGE Small EN v1.5<br/>(Workers AI)"]
    B --> C["Query Vectorize<br/>Top-3 Cosine Similarity"]
    C --> D["Fetch Records from D1<br/>by embedding_id"]
    D --> E{"Category?"}
    E -->|"career_fact"| F["key: value"]
    E -->|"qa_pair"| G["Q: ... A: ..."]
    E -->|"filled_table"| H["Reference table"]
    E -->|"example_conversation"| I["Few-shot example"]
    F --> J["Serialize into<br/>SQS Payload"]
    G --> J
    H --> J
    I --> J
    J --> K["Lambda receives<br/>pre-retrieved knowledge"]
```

---

## Cloudflare Bindings

| Binding | Type | Resource | Purpose |
|---------|------|----------|---------|
| `env.DB` | D1 Database | hermes-db | All persistent data |
| `env.AI` | Workers AI | -- | BGE Small EN v1.5 (embeddings only) |
| `env.KNOWLEDGE_INDEX` | Vectorize | hermes-knowledge | 384-dim cosine similarity index |
| `env.ASSETS` | R2 Bucket | hermes-assets | Resume PDFs, static assets |
| `env.SEND` | Send Email | -- | Reply to verified inbound addresses |

---

## AWS Resources

All resources in account `<redacted>` (`hermes-developer`). See [ADR-0008](ADR-0008-SES-Account-Consolidation).

| Resource | Type | Configuration |
|----------|------|---------------|
| `hermes-ai-queue` | SQS Standard | Visibility timeout 120s |
| `hermes-ai-dlq` | SQS Standard | Max receive count 3, 14-day retention |
| `hermes-ai-handler` | Lambda | Node.js 20, ARM64, 256MB, 60s timeout |
| `hermes-send-log` | DynamoDB | PAY_PER_REQUEST, send-side idempotency dedup |
| `hermes-alerts` | SNS Topic | Email notifications for all CloudWatch alarms |
| CloudWatch Alarms (5) | Alarms | SQS depth, DLQ depth, Lambda errors, p90 latency, throttles |
| Bedrock | Converse API | Claude Haiku + Claude Sonnet, us-east-1 |
| SES | Email | martymcenroe.ai domain, DKIM verified |
| SSM | Parameter Store | `/hermes/callback-secret` (SecureString) |

---

## Database Schema

### conversations

```sql
CREATE TABLE conversations (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    sender_email    TEXT NOT NULL,
    sender_name     TEXT,
    sender_domain   TEXT,
    to_address      TEXT NOT NULL,
    channel         TEXT DEFAULT 'direct',
    subject         TEXT,
    state           TEXT DEFAULT 'INITIAL',
    ai_enabled      INTEGER DEFAULT 0,
    is_human_managed INTEGER DEFAULT 0,
    github_username TEXT,
    star_verified   INTEGER DEFAULT 0,
    job_title       TEXT,
    job_company     TEXT,
    message_count   INTEGER DEFAULT 0,
    followup_count  INTEGER DEFAULT 0,
    last_init_at    TEXT,
    created_at      TEXT NOT NULL,
    updated_at      TEXT NOT NULL
);
```

### messages

```sql
CREATE TABLE messages (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    conversation_id INTEGER NOT NULL,
    direction       TEXT NOT NULL,          -- inbound | outbound
    body_text       TEXT,
    subject         TEXT,
    message_id      TEXT,                   -- RFC 5322 Message-ID
    template_used   TEXT,
    ai_model        TEXT,
    ai_tokens_in    INTEGER,
    ai_tokens_out   INTEGER,
    ai_intent       TEXT,
    send_success    INTEGER DEFAULT 1,
    error_notes     TEXT,
    created_at      TEXT NOT NULL,
    FOREIGN KEY (conversation_id) REFERENCES conversations(id)
);
```

### recruiters

```sql
CREATE TABLE recruiters (
    id                  INTEGER PRIMARY KEY AUTOINCREMENT,
    email               TEXT NOT NULL UNIQUE,
    first_name          TEXT,
    last_name           TEXT,
    company             TEXT,
    domain              TEXT,
    star_test_sent      INTEGER DEFAULT 0,
    star_test_passed    INTEGER DEFAULT 0,
    conversations_count INTEGER DEFAULT 0,
    first_seen_at       TEXT NOT NULL,
    last_seen_at        TEXT NOT NULL
);
```

### cron_log (Migration 0022, extended 0024)

```sql
CREATE TABLE cron_log (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    cron_name       TEXT NOT NULL,
    cron_schedule   TEXT,
    started_at      TEXT NOT NULL,
    completed_at    TEXT,
    status          TEXT DEFAULT 'running',
    error_message   TEXT,
    items_processed INTEGER DEFAULT 0,
    result_detail   TEXT    -- Structured JSON output
);
```

### stargazers

Tracks GitHub stargazers with source attribution (`hermes`, `call`, `unknown`, `owner`).

### audit_log

Records dashboard admin actions (poke, sweep, re-init, human takeover toggle).

### conversation_labels

Labels attached to conversations (`needs_reply`, `demo`, custom labels). Used by dashboard filtering.

### Other Tables

`knowledge_base`, `recruiters`, `response_ratings`, `viewer_tokens`, `sessions`, `emails_legacy` — see [API Reference](API-Reference) for full schema.

---

## Module Map

| Layer | Modules | Purpose |
|-------|---------|---------|
| **Entry** | `index.js` | Routes email(), fetch(), scheduled() |
| **Handlers** | `standard.js`, `forwarded.js`, `retry.js` | Channel-specific inbound processing |
| **AI Pipeline** | `sqs-producer.js`, `lambda-callback.js` | SQS push + callback handling |
| **Behavior** | `persona.js`, `state-machine.js`, `star-weaver.js` | Personality, state transitions, star logic |
| **Knowledge** | `rag.js`, `knowledge.js` | RAG retrieval and CRUD |
| **Safety** | `quality-gates.js` | Safety validation + quality scoring |
| **Data** | `conversations.js`, `recruiters.js` | D1 query layer |
| **Email** | `email-parser.js`, `send.js`, `github.js` | Parse, send, star verify |
| **First Contact** | `first-contact.js`, `name-extractor.js` | Deterministic template, name parsing |
| **Engagement** | `daily-followup.js`, `poke.js` | Follow-up cron, re-engagement engine |
| **Content** | `resume-generator.js`, `assets.js` | Resume PDFs, static assets |
| **Shared** | `d1-helpers.js`, `email-utils.js`, `star-orchestrator.js`, `shared-inbound.js`, `cron-log.js` | Cross-cutting helpers (refactor #232) |
| **Dashboard** | `router.js`, `views.js`, `anonymize.js` | Web UI, API, viewer masking |
| **Auth** | `auth.js` | OAuth, sessions, RBAC |
| **Logging** | `observability.js` | Structured JSON logs |
| **Config** | `config.js` | Address routing, templates |

### Lambda Modules (`infra/lambda/`)

| Module | Purpose |
|--------|---------|
| `handler.js` | SQS event router (by jobType) |
| `bedrock-client.js` | Converse API: classifyIntent + generateResponse |
| `ses-client.js` | SES SendEmail + URL isolation |
| `callback-client.js` | HMAC-signed POST to Worker |
| `pipelines/inbound.js` | Full AI pipeline for inbound replies |
| `pipelines/followup.js` | Escalating follow-up pipeline |
| `pipelines/poke.js` | Re-engagement pipeline |
| `pipelines/first-contact.js` | Deterministic template via SES |

---

## Related Pages

- [Send Pipeline](Send-Pipeline) — The 5 outbound email paths
- [Persona & Engagement Model](Persona) — AI behavioral rules
- [Security & Safety](Security) — Threat model, HMAC auth, quality gates
- [Deployment](Deployment) — Setup instructions for both clouds
- [ADR-0001: RAG Stays on Cloudflare](ADR-0001-RAG-Stays-on-Cloudflare) — Why knowledge retrieval doesn't move to AWS
