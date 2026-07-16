# Dashboard

The Hermes dashboard is a React/TypeScript SPA built with Vite, shadcn/ui, and TanStack Router. It's compiled to static assets, uploaded to R2, and served by the Worker at `hermes.martymcenroe.ai/app/`.

---

## Access & Roles

### Authentication Methods

| Method | How | Role Assigned |
|--------|-----|---------------|
| API Key | `?key=...` or `Authorization: Bearer ...` | Owner |
| GitHub OAuth | "Sign in with GitHub" button | Owner (repo owner), Viewer+ (org member), Viewer (anyone) |
| Viewer Token | `?viewer=TOKEN` (admin-generated, 4hr TTL) | Viewer |

### Roles

| Capability | Owner | Viewer+ | Viewer |
|------------|:-----:|:-------:|:------:|
| Conversations (all) | Yes | Yes | Demo-labeled only |
| Compose & send email | Yes | No | No |
| Knowledge Base | CRUD | Read | No access |
| Stats | Yes | Yes | Yes |
| Observability | Yes | Yes | Yes |
| Admin (all sections) | Yes | Yes | No |
| Poke / Re-init / Delete | Yes | No | No |
| Audit approve/reject | Yes | No | No |
| Rate AI responses | Yes | No | No |
| Add/remove labels | Yes | No | No |

### Viewer Anonymization

When a Viewer accesses the dashboard, PII is masked at runtime:
- Email addresses become `Recruiter #N`
- Phone numbers become `<phone-number>`
- External URLs become `<company-url>` (github.com and martymcenroe.ai preserved)
- Sender names stripped

Viewers can only open conversations with the `demo` label.

---

## Screens

### Conversations

**Purpose:** Browse, filter, and sort all conversations.

**Use cases:**
- _As an owner, I want to filter by state so I can see which conversations are actively engaging._
- _As a viewer, I want to browse demo conversations so I can understand how Hermes works._
- _As an owner, I want to sort by star status so I can prioritize starred conversations._

**Features:**
- Filter dropdowns: State, Intent, Label
- Sortable columns: ID, Sender, Subject, State, In/Out, Intent, Rating, Labels, Star, Updated
- Star column sorts by 3-tier score: verified > username extracted > none
- Click any row to open conversation detail

---

### Conversation Detail

**Purpose:** Full message thread, audit results, manual compose, and conversation management.

**Use cases:**
- _As an owner, I want to read the full thread so I can understand what was said._
- _As an owner, I want to trigger an audit so the LLM can assess the conversation and draft a response._
- _As an owner, I want to compose a manual reply so I can handle edge cases the AI can't._
- _As an owner, I want to mark an interview date so I can track which conversations led to calls._

**Sections:**

**Metadata card** -- Sender, subject, state badge, HM badge, intent, poke count (color-coded: red >= 4, yellow >= 2), channel, timestamps, star status, labels, resume status, milestones, management toggle.

**Action buttons** (owner):
- **Poke** -- Re-init + AI respond + send
- **Audit** -- Trigger LLM audit via Lambda
- **Mark Interview** -- Adds `interviewed:YYYY-MM-DD` label
- **Delete** -- Permanent deletion

**Audit result panel** (when audit completes):
- Recommended action, confidence score, state correctness
- Outbound quality assessment, star push recommendation
- Unanswered questions, issues found
- Draft message (if generated)
- Buttons: Approve, Reject, Approve & Send

**Compose reply** (owner):
- Subject (pre-filled), body textarea, file attach, send button

**Message thread** (newest first):
- Pre-init toggle collapses messages before last re-init
- Per-message: direction, sender, timestamp, body, attachments
- Rating bar on outbound AI messages (1-5 emoji scale with notes)

---

### Stats

**Purpose:** High-level KPIs and conversion metrics.

**Use cases:**
- _As an owner, I want to see my star conversion rate so I can gauge overall effectiveness._
- _As a viewer, I want to see system scale so I can understand Hermes' reach._

**Displays:**
- Total conversations, stars verified, star rate (%)
- AI conversations, token usage (in/out), estimated neurons
- Messages in last 24 hours
- Conversations by state table

---

### Observability

**Purpose:** Token accounting, send reliability, intent trends, and failure diagnosis.

**Use cases:**
- _As an owner, I want to see failed sends so I can diagnose delivery issues._
- _As an owner, I want to see intent distribution so I can understand what recruiters are asking._
- _As an owner, I want to monitor token usage so I can track costs._

**Sections:**

| Section | What It Shows |
|---------|--------------|
| Stat cards | AI messages, template messages, tokens in/out, neurons, send success rate, failures |
| Intent distribution | Intent name, message count, conversation count, last seen (clickable to filter) |
| Conversation states | State badge + count for each state |
| Response ratings | Rating 1-5 with count |
| Messages (14 days) | Day-by-day inbound/outbound counts |
| Failed sends | Timestamp, conv ID, sender, type, error (with clear button) |
| Recent AI interactions | Last 20 AI responses with tokens, intent, state, send status (clickable) |

---

### Admin

**Purpose:** Operational control center. Owner and Viewer+ access.

The admin page uses collapsible accordion sections:

#### Attention Queue

**Purpose:** Surfaces conversations that need human eyes. Each card shows _why_ it surfaced.

**Use cases:**
- _As an owner, I want to see which conversations need my attention so I can prioritize my time._
- _As an owner, I want to snooze a conversation so it stops appearing until the recruiter writes back._

**Attention reasons:**

| Reason | Badge Color | Trigger |
|--------|-------------|---------|
| HM needs reply | Red | Human-managed + last message inbound |
| Awaiting reply | Blue | Last message inbound + non-terminal state |
| Falling behind | Yellow | More inbound than outbound messages |
| Send failed | Red | Any outbound message with `send_success = 0` |
| Unverified star | Amber | GitHub username extracted but star not confirmed |
| Starred | Green | Star verified, owner should contact recruiter |

**Snooze:** Hides the conversation from the attention queue. Auto-clears when the recruiter sends a new inbound message. Snoozed conversations still receive daily follow-ups.

**Priority:** HM + starred (highest) > HM only > everything else. Within same priority, sorted by most recent update.

#### Audit Queue

**Purpose:** Pending LLM audit results waiting for approval.

**Use cases:**
- _As an owner, I want to review audit drafts so I can approve or fix AI-generated responses before they send._

**Per-item:** Conv ID, email, state, recommended action (color-coded), confidence %, expandable details with full diagnosis, Approve/Reject buttons.

#### Stargazers

**Purpose:** Track who has starred AssemblyZero and where the star came from.

**Use cases:**
- _As an owner, I want to reconcile stargazers with GitHub so I can catch new organic stars._
- _As an owner, I want to record star sources so I can understand which channels convert._

**Actions:** Reconcile with GitHub, Run Star Scan, Add Stargazer (manual form).

**Table:** Username (linked to profile), source badge (hermes/organic/call/referral/owner), linked conversation, notes, starred timestamp. Inline editing.

#### Settings

**AI Audit Settings:**
- Audit model (Claude Sonnet 4.5, Haiku 4.5, or custom Bedrock model ID)
- Confidence threshold (0.0-1.0)
- Max audits per cycle
- Auto-approve toggle (execute when confidence exceeds threshold)

**Response Filters:**
- Patterns stripped from AI-generated replies before sending (e.g., email signatures the AI hallucinates)
- Add/disable/delete filters

#### Bulk Actions

**Purpose:** Multi-conversation operations with powerful filtering.

**Use cases:**
- _As an owner, I want to filter CONTACTED conversations older than 48 hours so I can bulk-poke them._
- _As an owner, I want to re-init all GHOSTED conversations so they restart the engagement cycle._
- _As an owner, I want to audit a batch of ENGAGING conversations so I can review AI quality._

**State chips** (click to cycle: neutral > include > exclude > neutral):

```
STARRED > AWAITING_STAR > ENGAGING > CONTACTED > INITIAL > GHOSTED > BOUNCED > ESCALATED > IGNORED
```

**Additional filters:** Label, time window (min/hrs/days), HM status, channel, domain substring, inbound count range.

**Actions on selection:**
- **Re-init** -- Reset state to INITIAL + enable AI (no email sent)
- **Poke** -- Re-init + generate AI response + send email
- **Audit** -- Trigger LLM audit on batch
- **Delete** -- Permanent deletion

#### Viewer Tokens

**Purpose:** Generate time-limited shareable links for interviews.

**Use cases:**
- _As an owner, I want to generate a viewer token before an interview so I can demo Hermes live._

Tokens expire after 4 hours. Generate, copy link, revoke.

---

## Poke Engine

The poke engine is how you re-engage recruiters from the dashboard.

| Action | What It Does |
|--------|-------------|
| **Re-init** | Reset conversation state to INITIAL, enable AI. No email sent. |
| **Poke** | Re-init + generate fresh AI response + send via Cloudflare send_email binding. |
| **Bulk Poke** | Apply poke to all selected conversations in Bulk Actions. |

All pokes go from the operator's inbound address. The Cloudflare send_email binding is free and unlimited.

---

## Related Pages

- [State Machine](Conversation-State-Machine) -- How states drive conversation behavior
- [Persona & Engagement Model](Persona) -- What the AI says and why
- [API Reference](API-Reference) -- All dashboard API endpoints
- [Security & Safety](Security) -- Auth, RBAC, anonymization details
