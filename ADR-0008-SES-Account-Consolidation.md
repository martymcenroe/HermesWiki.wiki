# ADR-0008: SES Account Consolidation

**Status:** Accepted
**Date:** 2026-02-22
**Deciders:** Marty McEnroe

## Context

Hermes originally used a split-account AWS architecture:

- **Account A** (`<redacted>`, `aletheia-developer`): SES with verified `martymcenroe.ai` domain
- **Account B** (`<redacted>`, `hermes-developer`): Lambda, SQS, DLQ, Bedrock, CloudWatch

This split meant Lambda in Account B needed cross-account SES access to send emails through Account A, requiring:
- Cross-account IAM roles
- SES sending authorization policies
- Complex debugging when sends failed (which account? which IAM role?)

## Decision

Consolidate all AWS services into a single account: `hermes-developer` (`<redacted>`).

- Move SES domain verification to `hermes-developer`
- Re-verify `martymcenroe.ai` DKIM in the new account
- Update DNS records (DKIM CNAME, MX, SPF) to point to the new account
- Remove cross-account IAM roles

## Consequences

### Positive
- Single AWS account for all Hermes infrastructure — simpler IAM, simpler debugging
- Lambda sends email to SES in the same account — no cross-account permissions needed
- CloudWatch alarms can directly monitor SES metrics (same account)
- One set of AWS credentials in Cloudflare Worker secrets
- SNS alert topic (`hermes-alerts`) in the same account as all resources

### Negative
- Required DNS changes during migration (brief email delivery gap)
- SES reputation starts fresh in the new account (mitigated: low volume, verified domain)
- `aletheia-developer` account retains SES config (orphaned, to be cleaned up)

## Migration Steps

1. Verify `martymcenroe.ai` domain in `hermes-developer` SES
2. Add DKIM CNAME records for new account
3. Request production access (out of sandbox) in new account
4. Update Lambda IAM role to use local SES (remove cross-account assume-role)
5. Update Worker AWS credentials to `hermes-developer` keys
6. Verify sends work end-to-end
7. Remove cross-account IAM policies from `aletheia-developer`

## Current State

All resources now in `<redacted>` (`hermes-developer`):
- SQS: `hermes-ai-queue`, `hermes-ai-dlq`
- Lambda: `hermes-ai-handler`
- SES: `martymcenroe.ai` (DKIM verified, production access)
- CloudWatch: 5 alarms → `hermes-alerts` SNS topic
- SSM: `/hermes/callback-secret`
- Bedrock: Claude Haiku + Sonnet (model agreements accepted)
