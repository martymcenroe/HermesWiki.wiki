# Deployment

> Two clouds, one deploy pipeline. Cloudflare edge + AWS backend.

---

## Prerequisites

- Node.js 18+
- Wrangler CLI: `npm install -g wrangler`
- AWS CLI v2 + CDK: `npm install -g aws-cdk`
- Cloudflare account with: Workers, D1, R2, Vectorize, Email Routing, Workers AI
- AWS account with: Bedrock model access (Claude Haiku + Sonnet), SES domain verification

---

## Cloudflare Setup

### 1. Get the Source and Install

The application source lives in a private repository. From your local checkout:

```bash
npm install
```

### 2. Create Cloudflare Resources

```bash
# D1 Database
wrangler d1 create hermes-db
# Note the database_id and update wrangler.toml

# Vectorize Index
wrangler vectorize create hermes-knowledge --dimensions=384 --metric=cosine

# R2 Bucket
wrangler r2 bucket create hermes-assets
```

### 3. Run Database Migration

```bash
wrangler d1 execute hermes-db --file=schema.sql
```

### 4. Set Cloudflare Secrets

```bash
# Dashboard auth key (hex only, no special chars)
# Generate: openssl rand -hex 32
wrangler secret put DASHBOARD_API_KEY

# Resend API key (emergency fallback only)
wrangler secret put RESEND_API_KEY

# AWS credentials for SQS push
wrangler secret put AWS_ACCESS_KEY_ID
wrangler secret put AWS_SECRET_ACCESS_KEY

# Lambda callback authentication
wrangler secret put CALLBACK_SECRET
```

### 5. Configure Email Routing

In Cloudflare Dashboard > Email Routing:

1. Add MX records for your domain
2. Create routing rules:
   - `recruit@yourdomain.ai` -> Worker: hermes
   - `connect@yourdomain.ai` -> Worker: hermes
   - `sell2me@yourdomain.ai` -> Worker: hermes
   - `me.forward@yourdomain.ai` -> Worker: hermes

### 6. Configure DNS (for Dashboard)

In Cloudflare Dashboard > DNS:

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| AAAA | hermes | 100:: | Proxied |

This creates `hermes.yourdomain.ai` pointing to the Worker.

### 7. Deploy Worker

```bash
npm run deploy
```

---

## AWS Setup

### 1. Configure AWS Credentials

```bash
aws configure
# Region: us-east-1
```

### 2. Enable Bedrock Model Access

In AWS Console > Bedrock > Model access:
- Enable **Claude 3.5 Haiku** (intent classification)
- Enable **Claude 3.5 Sonnet** (response generation)

### 3. Verify SES Domain

In AWS Console > SES > Verified identities:

1. Add domain `yourdomain.ai`
2. Add DKIM CNAME records to Cloudflare DNS (3 records)
3. Add SPF TXT record: `v=spf1 include:amazonses.com ~all`
4. Request production access (exits sandbox)

### 4. Deploy AWS Infrastructure

```bash
cd infra
npm install
npx cdk bootstrap    # First time only
npx cdk deploy
```

This creates:
- SQS queue (`hermes-ai-queue`) + dead letter queue
- Lambda function (`hermes-ai-handler`)
- IAM roles for Lambda (Bedrock, SES, SQS access)

### 5. Set Lambda Environment Variables

The CDK stack handles most variables. Verify in AWS Console > Lambda:

| Variable | Purpose |
|----------|---------|
| `CALLBACK_URL` | `https://hermes.yourdomain.ai/api/callback` |
| `CALLBACK_SECRET` | Must match Cloudflare secret |
| `FROM_EMAIL` | `recruit@yourdomain.ai` |
| `FROM_NAME` | `Marty` |

---

## Deployment Flow

```mermaid
flowchart TD
    subgraph "Cloudflare Deploy"
        A["Code Changes<br/>(src/)"] --> B["npm run deploy<br/>(wrangler deploy)"]
        B --> C["Upload to Cloudflare<br/>Workers Edge Network"]
        C --> D["Bindings Verified:<br/>D1, AI, Vectorize, R2, Email"]
        D --> E["Routes Applied:<br/>hermes.domain.ai/*"]
        E --> F["Crons Registered:<br/>*/6h retry + daily follow-up"]
        F --> G["Live in <10 seconds"]
    end

    subgraph "AWS Deploy"
        H["Code Changes<br/>(infra/)"] --> I["npx cdk deploy"]
        I --> J["CloudFormation<br/>Stack Update"]
        J --> K["Lambda Updated<br/>SQS Configured"]
    end
```

---

## Verify Deployment

```bash
# Check dashboard responds
curl -s -o /dev/null -w "%{http_code}" \
  "https://hermes.martymcenroe.ai/?key=YOUR_KEY"
# Expected: 200

# Check stats
curl -s "https://hermes.martymcenroe.ai/api/stats?key=YOUR_KEY" \
  | python3 -m json.tool

# Check live logs (Cloudflare)
npx wrangler tail --format=json

# Check Lambda logs (AWS)
aws logs tail /aws/lambda/hermes-ai-handler --follow --format short

# Check SQS DLQ depth
aws sqs get-queue-attributes \
  --queue-url https://sqs.us-east-1.amazonaws.com/ACCOUNT/hermes-ai-dlq \
  --attribute-names ApproximateNumberOfMessages
```

---

## Rollback

### Cloudflare Worker

Via Cloudflare Dashboard:
1. Go to Workers > hermes > Deployments
2. Select previous version
3. Click "Rollback"

Via Git:
```bash
git revert HEAD
npm run deploy
```

### AWS Lambda

```bash
cd infra
npx cdk deploy    # Redeploys from current code
```

---

## Environment Configuration

### wrangler.toml Bindings

```toml
name = "hermes"
main = "src/index.js"
compatibility_date = "2024-01-01"

[triggers]
crons = ["0 */6 * * *", "0 14 * * *"]

routes = [
  { pattern = "hermes.martymcenroe.ai/*", zone_name = "martymcenroe.ai" }
]

[ai]
binding = "AI"

[[d1_databases]]
binding = "DB"
database_name = "hermes-db"
database_id = "your-database-id"

[[r2_buckets]]
binding = "ASSETS"
bucket_name = "hermes-assets"

[[vectorize]]
binding = "KNOWLEDGE_INDEX"
index_name = "hermes-knowledge"

[send_email]
binding = "SEND"
```

### Secrets (not in wrangler.toml)

| Secret | Purpose | Example Value |
|--------|---------|---------------|
| `DASHBOARD_API_KEY` | Dashboard auth | `a1b2c3d4...` (hex) |
| `RESEND_API_KEY` | Emergency fallback send | `re_...` |
| `AWS_ACCESS_KEY_ID` | SQS push from Worker | `AKIA...` |
| `AWS_SECRET_ACCESS_KEY` | SQS push from Worker | `wJal...` |
| `CALLBACK_SECRET` | HMAC auth for Lambda callbacks | `hex string` |

---

## Cron Schedules

| Cron | Schedule | Handler |
|------|----------|---------|
| `0 */6 * * *` | Every 6 hours | `retryFailedSends()` + `retryFailedMessages()` |
| `0 14 * * *` | 8 AM CT daily | `dailyFollowUp()` — weekdays only |

---

## Local Development

```bash
npm run dev    # Starts wrangler dev with local D1
```

Note: Local dev uses a local D1 database. Vectorize, R2, and Workers AI require `--remote` flag:

```bash
npx wrangler dev --remote
```

Lambda development requires a separate local setup or deployment to a dev stack.

---

## Database Migrations

Migration files live in `migrations/`:

```bash
# Apply all pending migrations
wrangler d1 migrations apply hermes-db

# Or run a specific SQL file
wrangler d1 execute hermes-db --file=migrations/0010-recruiters.sql
```

---

## Related Pages

- [Architecture](Architecture) — System components being deployed
- [Monitoring](Monitoring) — Post-deployment verification
- [API Reference](API-Reference) — Endpoints served by the Worker
- [ADR-0003: Workers AI to Bedrock](ADR-0003-Workers-AI-to-Bedrock) — Why AWS infrastructure exists
- [ADR-0006: SES over Resend](ADR-0006-SES-Replaces-Resend) — Why SES is the primary send service
