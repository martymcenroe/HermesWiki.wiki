# ADR-0007: Same-Origin Dashboard

**Status:** Accepted
**Date:** 2026-02-20
**Deciders:** Marty McEnroe

## Context

The Hermes dashboard was originally served from a separate origin, requiring CORS headers for API calls to the Worker. This caused two problems:

1. **Brave Shields** (and similar privacy tools) blocked cross-origin requests by default, making the dashboard non-functional for privacy-conscious users
2. **CORS complexity** added headers to every API response and required preflight handling for non-simple requests

## Decision

Serve the dashboard as a React SPA from the Worker itself at `/app/`, with static assets stored in R2.

## Architecture

```mermaid
flowchart LR
    Browser -->|"GET /app/"| Worker
    Worker -->|"Fetch index.html"| R2["R2 Bucket<br/>hermes-assets"]
    R2 --> Worker
    Worker -->|"Static assets (HTML/JS/CSS)"| Browser
    Browser -->|"API calls to /api/*"| Worker
```

- Dashboard HTML is built and uploaded to R2 via `scripts/deploy-dashboard.sh`
- Worker serves `/app/` route by fetching from R2 and returning with appropriate headers
- All API calls are same-origin — no CORS needed
- `Cache-Control: no-cache` ensures users always get the latest version

## Consequences

### Positive
- Brave Shields, uBlock Origin, and corporate proxies no longer block API requests
- CORS headers removed from all API responses — simpler code
- Single deployment target (Worker + R2) instead of two separate services
- Dashboard and API version always match

### Negative
- The dashboard is a separate Vite build that must be compiled and uploaded to R2 (`scripts/deploy-dashboard.sh`), rather than served directly from Worker code
- R2 upload adds ~5 seconds to deployment
- No CDN caching for dashboard assets (acceptable at current scale)

## Alternatives Considered

| Alternative | Why Rejected |
|-------------|-------------|
| Cloudflare Pages | Separate origin — same CORS problem |
| Proxy via Cloudflare Transform Rules | Fragile, hard to debug, limited flexibility |
| Inline HTML in Worker code | File too large, Wrangler upload size limits |
