# Cost Management

> Budget-conscious by design: production-quality AI email handling for under $7/month.

---

## Per-Message Cost Breakdown

Every AI-generated reply costs approximately $0.0025.

| Step | Service | Model/Tier | Cost |
|------|---------|------------|------|
| Intent classification | Bedrock | Claude Haiku | ~$0.00008 |
| Entity extraction | Bedrock | Claude Haiku | ~$0.00005 |
| Response generation | Bedrock | Claude Sonnet | ~$0.0015 |
| Email delivery | SES | Standard | ~$0.0001 |
| State updates | D1 | Free tier | $0 |
| Knowledge retrieval | Vectorize + Workers AI | Free tier | $0 |
| Queue processing | SQS + Lambda | Free tier | $0 |
| **Total per message** | | | **~$0.0025** |

---

## Two-Stage Pipeline Rationale

The cost advantage comes from using the right model for each task.

| Stage | Model | Why This Model | Cost Ratio |
|-------|-------|----------------|:----------:|
| **Extract** (classify + extract) | Claude Haiku | Structured output, low creativity needed | 1x |
| **Construct** (generate reply) | Claude Sonnet | Persona adherence, creative star pushing | ~20x |

If Sonnet handled everything: ~$0.005/message (2x cost). Haiku pre-processing cuts total cost nearly in half by keeping the expensive model focused on generation only.

---

## Monthly Budget

| Scenario | Messages/Month | Bedrock Cost | SES Cost | Total |
|----------|:--------------:|:------------:|:--------:|:-----:|
| Quiet month | ~100 | ~$0.25 | ~$0.01 | ~$0.50 |
| Normal month | ~500 | ~$1.25 | ~$0.05 | ~$2.00 |
| Busy month | ~1500 | ~$3.75 | ~$0.15 | ~$5.00 |
| **Budget ceiling** | ~2000 | ~$5.00 | ~$0.20 | **~$7.00** |

Quality gate retries (max 3 attempts) add ~30% to Bedrock costs in the worst case.

---

## Cloudflare Free Tier Maximization

Every Cloudflare service runs within free tier limits.

| Service | Free Tier Limit | Hermes Usage | Headroom |
|---------|:---------------:|:------------:|:--------:|
| Workers | 100,000 req/day | ~200/day | 500x |
| D1 | 5M rows read/day | ~5,000/day | 1000x |
| Vectorize | 5M queries/month | ~500/month | 10,000x |
| R2 | 10GB storage | ~50MB | 200x |
| Workers AI (embeddings) | 10,000 neurons/day | ~500/day | 20x |
| Email Routing | Unlimited | ~50/day | Unlimited |

---

## AWS Free Tier Usage

| Service | Free Tier | Hermes Usage | Cost |
|---------|-----------|:------------:|:----:|
| Lambda | 1M requests + 400K GB-sec/month | ~1,500 invocations | $0 |
| SQS | 1M requests/month | ~3,000 messages | $0 |
| DynamoDB | 25 RCU + 25 WCU | PAY_PER_REQUEST, minimal | ~$0 |
| CloudWatch | 10 alarms free | 5 alarms | $0 |
| SNS | 1,000 emails/month | ~10 alerts | $0 |
| SES | $0.10/1,000 emails | ~500/month | ~$0.05 |

DynamoDB uses PAY_PER_REQUEST mode — zero cost in low-usage periods, auto-scales without provisioning.

---

## Cost Decision: Workers AI vs. Bedrock

| Factor | Workers AI ($0/month) | Bedrock ($5-7/month) |
|--------|:---------------------:|:--------------------:|
| Model quality | Llama 3.2 3B — poor persona adherence | Claude Sonnet — excellent |
| Star push compliance | ~60% of emails included star push | ~98% |
| Retry rate | ~40% failed quality gates | ~10% |
| Persona drift | Significant after 2-3 exchanges | Stable across entire conversation |
| Net cost | $0 + engineering time to compensate | $5-7 + it just works |

The quality difference justified the spend. See [ADR-0003](ADR-0003-Workers-AI-to-Bedrock).

---

## Budget Monitoring

### AWS Cost Explorer

- Filter by service: Amazon Bedrock, Amazon SES, AWS Lambda
- Set monthly budget alert at $10 (buffer above $7 ceiling)
- Check weekly for anomalies

### Bedrock Usage Metrics

CloudWatch metrics for Bedrock:
- `InvocationCount` — total API calls
- `InputTokenCount` / `OutputTokenCount` — token consumption
- `ThrottlingException` — if hitting rate limits, consider requesting quota increase

### Per-Conversation Tracking

Every Lambda callback reports `tokensIn` and `tokensOut`, stored in the `messages` table:
- `ai_tokens_in` — input tokens consumed
- `ai_tokens_out` — output tokens generated
- `ai_model` — which Bedrock model was used

Dashboard Stats tab aggregates these for total token usage over time.

---

## Related Pages

- [Architecture](Architecture) — Infrastructure that drives these costs
- [Observability & Monitoring](Observability-and-Monitoring) — Tracking spend in real-time
- [ADR-0003: Workers AI to Bedrock](ADR-0003-Workers-AI-to-Bedrock) — Why we accepted the cost increase
