# About Hermes

## What Hermes Is

Hermes is a personal email-triage system for inbound recruiter outreach. It runs on Cloudflare Workers, uses AWS Bedrock for language-model inference, and manages every conversation through a finite state machine, a curated RAG knowledge base, and a set of safety and quality gates.

It is built and operated by one person, for one person. It is not a product, a service, or a commercial offering.

## Why It Exists

Tech professionals receive a high volume of recruiter outreach across email, job boards, LinkedIn InMail, and ATS systems. The arithmetic doesn't work: thoughtfully responding to every inbound message — reading the role, evaluating fit, replying in a way that respects the sender — would consume hours per week. Most people end up either ignoring the firehose (which closes doors) or bulk-deleting it (which feels rude).

Hermes is one experiment in a third path: engage every inbound message courteously, but introduce a small reciprocity signal — a GitHub star on a personal public project — before investing in a deeper conversation. Recruiters who take 30 seconds to star self-select into higher-touch attention. The rest receive bounded, polite responses.

The signal is small enough not to be insulting and concrete enough to be a real filter.

## How It Works

| Stage | Behavior |
|---|---|
| First inbound | Deterministic template reply, no AI generation — fast, consistent, safe |
| Subsequent replies | AI-generated reply through a two-stage Bedrock pipeline (intent extraction + response generation) |
| Quality controls | Safety gates (legal-threat escalation, hostile-tone prevention, prompt-injection isolation) and quality gates (intent validation, format checks) on every outbound message |
| Post-star | Qualifying ask is dropped; references to the project are stripped from replies; cooperative tone going forward |
| Operator oversight | Every AI interaction is visible in a dashboard; the operator can take over any conversation at any time |

See [Architecture](Architecture) for the full system diagram and [Conversation State Machine](Conversation-State-Machine) for the state transitions.

## What It Will Not Do

- Send messages flagged by the safety gates — those messages are killed, the conversation is paused, and the operator is alerted
- Continue auto-engagement after a recruiter signals they want to stop (unsubscribe keyword detection, explicit opt-out)
- Auto-engage with cold inbound to the system's public address — those conversations are routed to operator-managed by default (see Trust Model in [Architecture](Architecture))
- Respond to legal-threat keywords; those conversations transition to ESCALATED and the operator handles them directly

## Technical Stack

- **Cloudflare Workers** — serverless edge compute for email ingest, the web dashboard, and cron jobs
- **Cloudflare D1** — SQLite database for conversations, messages, and curated knowledge
- **Cloudflare Vectorize + Workers AI** — semantic search and embeddings for the operator's knowledge base
- **Cloudflare R2** — object storage for static assets
- **Cloudflare Email Routing** — inbound email routing
- **AWS Bedrock (Claude Haiku + Sonnet)** — language-model inference
- **AWS Lambda + SQS** — async processing
- **AWS SES** — outbound email delivery

Total infrastructure cost at observed volume: ~$5-7 / month.

## Author

Built by Martin McEnroe ([martymcenroe.ai](https://martymcenroe.ai)).

## License

[Polyform Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/). Noncommercial use only. Commercial use requires written permission from the author.
