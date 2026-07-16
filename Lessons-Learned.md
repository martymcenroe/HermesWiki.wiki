# Lessons Learned

> Every production system is a museum of its own mistakes. These are ours, preserved so the next engineer doesn't repeat them.

---

## Email Infrastructure

### 1. `send_email` binding is replies-only

**What happened:** The poke engine used Cloudflare's `send_email` binding to send re-engagement emails. It silently failed for addresses not verified in Email Routing.

**Root cause:** The binding can only reply to inbound email addresses — it cannot send cold outbound. This is a Cloudflare platform limitation, not documented prominently.

**Fix:** Created `sendWithFallback()` — tries Cloudflare binding first (free), falls back to Resend API, now falls back to SQS → Lambda → SES.

**Session:** 2026-02-13, Session 2

---

### 2. Forward before you process

**What happened:** `message.forward()` to Gmail was at the end of the email handler. If the AI responder timed out, the forward never executed. Marty's Gmail monitoring copy was missing emails.

**Root cause:** The forward was a side effect of processing, not a prerequisite. Any failure in the handler prevented the forward.

**Fix:** Moved `message.forward()` to `index.js` before handler dispatch. Handlers must never forward — it's already done.

**Pattern:** Side effects that must always happen go at the top of the call chain, not the bottom.

**Session:** 2026-02-13, Session 2

---

### 3. RFC 2822 line wrapping breaks URLs

**What happened:** 17 out of 20 outbound messages had broken GitHub URLs. The URL `https://github.com/martymcenroe/AssemblyZero` was split across two lines by the email system.

**Root cause:** RFC 2822 mandates 76-character line wrapping. SES applies this to plain text bodies. A URL that starts at column 30 gets split at column 76.

**Fix:** `isolateUrls()` in `ses-client.js` moves URLs to their own line before sending, ensuring they start at column 0 and fit within the 76-character limit.

**Session:** 2026-02-14, Session 2 (Conversation Audit)

---

### 4. GAS `forward()` doesn't create forwarded message blocks

**What happened:** Gmail Apps Script's `forward()` method doesn't insert the `---------- Forwarded message ---------` block that Hermes parses to extract the original sender.

**Fix:** Used `sendEmail()` with a manually constructed body containing the forwarded message block.

**Session:** 2026-02-11

---

### 5. Resend free tier: know your limits

**What happened:** Bulk poke of 100+ conversations in one day exhausted Resend's 100/day limit. Rate limit: 2 req/sec.

**Fix:** Added retry with backoff for 429 responses. Later replaced with SES (no meaningful daily limit). See [ADR-0006](ADR-0006-SES-Replaces-Resend).

**Session:** 2026-02-11, 2026-02-12

---

## State Management

### 6. Never update state before I/O that can fail

**What happened:** The poke engine advanced conversation state to ENGAGING before sending the email. If the send failed, the conversation was stuck in ENGAGING with no email sent — and no retry would fire because the state looked "healthy."

**Root cause:** Optimistic state update before a side effect with no rollback.

**Pattern:** State only advances on successful completion. Record the attempt, execute the I/O, then update state. If the I/O fails, the old state triggers retry logic correctly.

**Session:** 2026-02-13, Session 2

---

### 7. Granular states that don't change behavior are waste

**What happened:** The state machine had 13 states (QUALIFYING, RESUME_REQUESTED, PII_FISHING, etc.). A full audit of 121 conversations found only 3 with active conversations. Lambda misclassified intents 5 times, putting conversations in wrong states that required manual correction.

**Root cause:** The states were informational, not behavioral. The AI responded the same way in QUALIFYING as in ENGAGING. The classifier wasn't accurate enough to reliably distinguish between granular intents.

**Fix:** Proposed simplification to 6 states. See [ADR-0004](ADR-0004-State-Machine-Simplification).

**Session:** 2026-02-14, Session 3

---

### 8. Design for retry from the start

**What happened:** Failed sends sat in the `messages` table with `send_success = 0` and no retry mechanism. The retry sweep only covered the legacy `emails` table.

**Fix:** Added `retryFailedMessages()`, `retry_count` column, dead-letter after 5 failures.

**Pattern:** Every outbound action should have: (a) a record of the attempt, (b) a success/failure flag, (c) a retry counter, (d) a cron or queue to retry failures.

**Session:** 2026-02-13, Session 2

---

## Dashboard UX

### 9. Browser caching breaks Worker-served SPAs

**What happened:** After deploying dashboard changes, users still saw the old version. The inline JavaScript served by the Worker was cached by the browser.

**Fix:** Added `Cache-Control: no-cache` to all dashboard HTML responses.

**Pattern:** When serving a SPA inline from a Worker (no build step, no content hash in URLs), you must set `Cache-Control: no-cache` to force revalidation.

**Session:** 2026-02-13, Session 2

---

### 10. Native `title` tooltips are too slow

**What happened:** Tooltip hover text on dashboard buttons had a ~500ms delay (browser default), making the UI feel unresponsive.

**Fix:** Replaced with CSS `[data-tip]:hover::after` pseudo-elements for instant display.

**Session:** 2026-02-13, Session 2

---

### 11. `confirm()` dialogs block the UI thread

**What happened:** Bulk actions used `confirm("Are you sure?")` which froze the browser tab. Users couldn't see results or interact with anything until dismissing the dialog.

**Fix:** Replaced with toast notifications — non-blocking, can show error details, auto-dismiss.

**Session:** 2026-02-13, Session 2

---

### 12. Loading indicators are mandatory

**What happened:** Admin action buttons appeared to do nothing on click. The network request was in progress, but the button looked unchanged on the dark theme.

**Fix:** Button text changes to "Working..." with pulse animation during API calls. Disabled state prevents double-clicks.

**Session:** 2026-02-13, Session 2

---

## Data Migration

### 13. Backfill before you need it

**What happened:** The new `conversations`/`messages` tables were empty while 108 conversations existed in the legacy `emails` table. Bulk actions, filtering, and the dashboard all depended on the new tables.

**Fix:** Migration 0005 backfilled 108 conversations + 235 messages from the legacy table.

**Pattern:** When adding new tables during a migration, backfill immediately. Don't wait for "enough new data" — the old data is your operating baseline.

**Session:** 2026-02-13, Session 2

---

### 14. Wire up functions you write

**What happened:** `getRetryMessages()` was written but never called from the cron handler. Failed messages in the new table had no retry path.

**Pattern:** Dead code is invisible tech debt. When you write a function, verify it's called. When you add a table, verify something reads it.

**Session:** 2026-02-13, Session 2

---

## Architecture

### 15. Dual-write during migration, but wire both paths

**What happened:** During the v2-to-v3 migration, both the legacy `emails` table and new `messages` table were written on every interaction. But the cron retry only swept the legacy table.

**Fix:** Added `retryFailedMessages()` to sweep the new table in the same cron.

**Pattern:** Dual-write means dual-read. Every process that reads the old table must also read the new one, or you have silent data loss.

**Session:** 2026-02-13, Session 2

---

### 17. Deep links are cheap and valuable

**What happened:** Admin table rows required clicking, finding the conversation in the list, then clicking again to see details. Multiple clicks for every review.

**Fix:** Added `?conv=123` URL parameter support. Admin rows link directly to conversation details in new tabs.

**Session:** 2026-02-13, Session 2

---

## AI Quality

### 18. Small models can't follow complex persona instructions

**What happened:** Llama 3.2 3B (Workers AI) couldn't reliably maintain a consistent voice. It drifted into a generic chatbot tone within 2-3 exchanges. The RAG pipeline, quality gates, and retry logic existed primarily to compensate for the model's inadequacy.

**Fix:** Migrated to AWS Bedrock with Claude Sonnet, which holds the voice across long conversations. See [ADR-0003](ADR-0003-Workers-AI-to-Bedrock).

**Session:** 2026-02-14, Session 1

---

### 19. Mechanical quality gates test syntax, not effectiveness

**What happened:** The quality gate checked for sentence count, forbidden phrases, and star keyword presence. A response mentioning "star" in a throwaway line at the bottom passed. A compelling email that said "check it out" instead of "star" failed.

**Fix:** Proposed LLM-as-judge with Haiku ($0.001/judgment) to evaluate star push effectiveness, human voice, and engagement. See [ADR-0002](ADR-0002-LLM-Judge-Quality-Gate).

**Session:** 2026-02-14, Session 1

---

### 20. Auto-compaction can destroy critical context

**What happened:** Claude Code's auto-compaction compressed a conversation mid-audit, destroying the full context of what had been examined and what remained.

**Fix:** Session logs, memory files, and GitHub issues are the insurance policy. Write findings to persistent storage before compaction can erase them.

**Pattern:** Treat AI agent context as volatile memory. Anything important goes to disk immediately.

**Session:** 2026-02-14 (noted in session log)

---

## AWS / Lambda

### 21. Lambda transitive imports crash on Worker-specific modules

**What happened:** `star-weaver.js` imported `send.js`, which imported `cloudflare:email`. When bundled for Lambda, `esbuild` with `externalModules` left a `require('cloudflare:email')` that Node.js can't resolve. Lambda crashed on cold start.

**Root cause:** Transitive dependency chain pulled a Cloudflare-only module into a Lambda bundle. The `externalModules` config was designed for Node.js builtins, not platform-specific modules.

**Fix:** Refactored `star-weaver.js` to not transitively depend on `send.js`. Extracted shared logic into `star-orchestrator.js`.

**Pattern:** When code runs on two runtimes (Worker + Lambda), audit transitive imports. A module safe on Cloudflare can crash Lambda if it transitively reaches platform-specific bindings.

---

### 22. Bedrock model agreements must be accepted per-account

**What happened:** Lambda got `AccessDeniedException` calling Bedrock despite the IAM role having `bedrock:InvokeModel` permission. The error message was misleading ("not authorized to perform").

**Root cause:** AWS Bedrock requires explicit model access agreements via `create-foundation-model-agreement`. This is per-account, not per-role. The Lambda role also needed `aws-marketplace:ViewSubscriptions` and `Subscribe` permissions.

**Fix:** Accepted model agreements for Claude Haiku and Sonnet in `hermes-developer` account. Added marketplace permissions to Lambda role.

---

### 23. Callback secret mismatch fails silently

**What happened:** Lambda callbacks returned 403 but the conversation appeared "stuck" — no error surfaced in the dashboard, no retry triggered.

**Root cause:** The callback secret in SSM (`/hermes/callback-secret`) diverged from the Worker's `CALLBACK_SECRET`. They're set independently and can drift during rotation. The Worker correctly rejected the HMAC, but Lambda treated the 403 as a non-retryable error.

**Fix:** Added callback failure logging with explicit "HMAC mismatch" detection. Documented coordinated rotation procedure in [Kill Switches & Rollback](Kill-Switches-and-Rollback).

---

### 24. Unsubscribe regex matches email footer boilerplate

**What happened:** Legitimate recruiter emails containing "unsubscribe" links in their email footer were being classified as unsubscribe requests and auto-ignored.

**Root cause:** The unsubscribe regex matched against the raw email body, which included standard footer text like "Click here to unsubscribe from this mailing list."

**Fix:** Strip URL-containing lines from the email body before running unsubscribe detection. Footer boilerplate almost always contains URLs. The actual unsubscribe intent ("please unsubscribe me") doesn't.

---

### 25. GitHub API rate limits shared across Cloudflare Worker IPs

**What happened:** Star verification scans started returning 403s intermittently. The hourly star scan worked fine, then suddenly hit rate limits.

**Root cause:** Unauthenticated GitHub API calls share a 60 req/hr limit across the Cloudflare Worker IP range. Multiple Workers (ours and others) share the same egress IPs.

**Pattern:** For shared-IP environments, treat unauthenticated API rate limits as much lower than documented. Consider authenticated access or caching aggressively.

---

### 26. Credentials in session transcripts

**What happened:** Commands like `aws configure get` and `aws iam create-access-key` can print secrets directly to stdout, which a session transcript would then capture. Any credential that reached a transcript was rotated immediately, and the credentials in question were narrowly scoped.

**Root cause:** Session transcripts capture all stdout. Any command that prints secrets to the terminal permanently records them.

**Fix:** Established patterns — redirect key creation to temp files, use `jq` piping to avoid intermediate stdout, delete temp files immediately. See [Security](Security) for safe rotation procedures.

**Pattern:** Treat AI agent stdout as a permanent, potentially shared log. Never pipe secrets through it.

**Session:** 2026-02-24

---

## Related Pages

- [Architecture](Architecture) — System design informed by these lessons
- [Roadmap](Roadmap) — Open issues driven by these findings
- [Observability & Monitoring](Observability-and-Monitoring) — Monitoring driven by lessons #21-25
- [ADR-0003: Workers AI to Bedrock](ADR-0003-Workers-AI-to-Bedrock) — Lessons #18-19 led to this decision
- [ADR-0004: State Machine Simplification](ADR-0004-State-Machine-Simplification) — Lesson #7 led to this proposal
