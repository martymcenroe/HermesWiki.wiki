# Roadmap

> What remains to be done. Down from 18 open issues to 7 after a week of intensive development.

---

## Priority Matrix

| Priority | Category | Issues | Impact |
|:--------:|----------|--------|--------|
| **P1** | Features | #88, #89 | Post-star engagement, multi-intent classification |
| **P2** | Migration | #123, #124 | Phase 3 (PDF extraction) + Phase 4 (model comparison) |
| **P3** | Deep Freeze | #37, #69, #70 | Knowledge sync, blocked sender handling |

---

## Open Issues

### Features

| Issue | Description | Status |
|-------|-------------|--------|
| #88 | Post-star engagement: AI continues after star, human-to-AI handback | Active |
| #89 | Multi-intent classification with confidence thresholds and mechanical actions | Active |

### AWS Bedrock Migration (Issue #52)

Phases 1 and 2 are complete. Remaining phases:

| Phase | Status | Description |
|-------|--------|-------------|
| Phase 1: Direct Bedrock | **Complete** | Worker calls Bedrock via aws4fetch |
| Phase 2: SQS + Lambda + SES | **Complete** | Full async decouple, SES outbound |
| Phase 3: PDF extraction (#123) | Planned | Extract text from recruiter-attached PDFs in Lambda |
| Phase 4: Model comparison (#124) | Planned | Dashboard A/B testing between models |

### Deep Freeze

Issues parked for later consideration:

| Issue | Description | Reason |
|-------|-------------|--------|
| #37 | GitHub Action to sync career knowledge from AssemblyZero | Low priority |
| #69 | Stop forwarding blocked senders to Gmail | Edge case |
| #70 | How to handle blocked senders in recruiter table | Edge case |

---

## Recently Completed (Feb 21-26)

Major work shipped since the last roadmap update:

| Issue(s) | Description |
|----------|-------------|
| #237, #238 | Auto-forward starred interview emails, `needs_reply` label |
| #236 | Tighten github_username intent classifier — require actual username |
| #234, #235 | Hostile tone gate, persona rewrite, cron observability, auto-ghost |
| #223-#231 (#232) | 9-module deduplication refactor |
| #195-#221 (#222) | 27 new test files; suite now over 1,600 tests across 90 suites |
| #131 | Send-side idempotency (DynamoDB dedup on jobId) |
| #132 | Observability overhaul (structured logging, CloudWatch alarms) |
| #133 | Architecture refactor |
| #120 | SES account consolidation (single AWS account) |
| #57-#68 | All 12 error handling / race condition / security issues resolved |

---

## Open Issue Count

| Category | Open |
|----------|:----:|
| Features | 2 |
| Migration | 2 |
| Deep Freeze | 3 |
| **Total** | **7** |

---

## Related Pages

- [Architecture](Architecture) — System context for these issues
- [Lessons Learned](Lessons-Learned) — Insights that drove these issues
- [Observability & Monitoring](Observability-and-Monitoring) — Monitoring infrastructure built during this sprint
- [Cost Management](Cost-Management) — Budget considerations for remaining phases
