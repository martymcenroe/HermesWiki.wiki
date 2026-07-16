# Conversation State Machine

> Every recruiter conversation follows a state machine that governs what the AI does next. The state determines persona behavior, star push intensity, daily follow-up eligibility, and when to stop responding.

---

## States

Hermes uses 9 states. Four are active (the AI continues engaging) and five are terminal (no further auto-responses).

```mermaid
stateDiagram-v2
    [*] --> INITIAL : Inbound email arrives

    INITIAL --> CONTACTED : First contact sent

    CONTACTED --> ENGAGING : resume_request / pii_request / other
    CONTACTED --> AWAITING_STAR : github_username
    CONTACTED --> GHOSTED : rejection

    ENGAGING --> ENGAGING : resume_request / pii_request / other
    ENGAGING --> AWAITING_STAR : github_username
    ENGAGING --> GHOSTED : rejection

    AWAITING_STAR --> AWAITING_STAR : github_username / other
    AWAITING_STAR --> GHOSTED : rejection

    CONTACTED --> ESCALATED : legal threat / msg > 10 / VIP
    ENGAGING --> ESCALATED : legal threat / msg > 10 / VIP
    AWAITING_STAR --> ESCALATED : legal threat / msg > 10 / VIP

    GHOSTED --> INITIAL : day 7 re-init

    note right of STARRED : Terminal - mission accomplished
    note right of BOUNCED : Terminal - non-human address
    note right of ESCALATED : Terminal - owner alert
    note right of IGNORED : Terminal - never responded
```

### Active States

| State | Description | Auto-Reply? | Daily Poke? |
|-------|-------------|:-----------:|:-----------:|
| `INITIAL` | New sender, no outbound yet. Triggers deterministic first-contact template. | Yes | No |
| `CONTACTED` | First contact sent, recruiter has replied at least once. | Yes | Yes |
| `ENGAGING` | Multi-turn conversation in progress (resume sent, questions answered, etc.) | Yes | Yes |
| `AWAITING_STAR` | GitHub username extracted, waiting for star verification on AssemblyZero. Star push at maximum intensity. | Yes | Yes |

### Terminal States

| State | Description | Auto-Reply? | Daily Poke? | How It Resolves |
|-------|-------------|:-----------:|:-----------:|-----------------|
| `STARRED` | Star verified on GitHub. Mission accomplished. | **No** | **No** | Owner contacts recruiter directly |
| `GHOSTED` | Rejection received, or 5 daily pokes with no reply. | **No** | **No** | Auto re-init on day 7 restarts the cycle |
| `ESCALATED` | Legal threat, 10+ messages, or allowlisted company detected. | **No** | **No** | Owner reviews manually |
| `IGNORED` | Never responded to first contact. System email or irrelevant sender. | **No** | **No** | Dead end |
| `BOUNCED` | Marketing automation, bounce handler, or non-human channel. | **No** | **No** | Dead end |

---

## State Transitions

### Normal Flow

The typical happy path:

```
INITIAL → CONTACTED → ENGAGING → AWAITING_STAR → STARRED
```

1. Recruiter emails the operator's inbound address
2. Worker creates conversation in `INITIAL`, sends deterministic first-contact (resume + star ask)
3. Recruiter replies → state advances to `CONTACTED`
4. Conversation continues → state advances to `ENGAGING` on any substantive exchange
5. Recruiter provides GitHub username → state advances to `AWAITING_STAR`
6. Star verified on AssemblyZero → state advances to `STARRED`, owner alerted

### Intent-Driven Transitions

Lambda's Haiku model classifies each inbound email into an intent. The intent drives the state transition.

| Intent | From CONTACTED | From ENGAGING | From AWAITING_STAR |
|--------|---------------|---------------|-------------------|
| `resume_request` | ENGAGING | stays | stays |
| `pii_request` | ENGAGING | stays | stays |
| `github_username` | AWAITING_STAR | AWAITING_STAR | stays (re-check) |
| `rejection` | GHOSTED | GHOSTED | GHOSTED |
| `qualifying_question` | ENGAGING | stays | stays |
| `phone_request` | ENGAGING | stays | stays |
| `form_request` | ENGAGING | stays | stays |
| `follow_up` | ENGAGING | stays | stays |
| `other` | ENGAGING | stays | stays |

### Escalation (Overrides Everything)

Escalation checks run **before** normal state transitions. They always win.

```mermaid
flowchart TD
    A["Inbound Email"] --> B{"Legal threat<br/>detected?"}
    B -->|"Yes"| E["ESCALATED"]
    B -->|"No"| C{"Message count<br/>> 10?"}
    C -->|"Yes"| E
    C -->|"No"| D{"Allowlisted<br/>company?"}
    D -->|"Yes"| E
    D -->|"No"| F["Normal state<br/>transition"]
```

Once escalated, no further auto-replies are sent. The dashboard alerts the owner for manual review.

### Ghost-to-Reinit Cycle

Ghosted conversations aren't abandoned -- they're recycled. On day 7, the daily follow-up cron resets the conversation to `INITIAL` and the cycle restarts fresh. This means every recruiter gets multiple chances to engage.

### Star Verification

When an email contains a GitHub username, the Worker verifies against the GitHub API.

```mermaid
flowchart TD
    A["Email contains<br/>GitHub username"] --> B["Extract username"]
    B --> C{"Trusted<br/>declaration?"}
    C -->|"Yes"| D["Skip API check"]
    C -->|"No"| E["isGithubUser() API check"]
    E --> F{"Valid user?"}
    F -->|"No"| G["Discard, stay in state"]
    F -->|"Yes"| D
    D --> H["Store github_username"]
    H --> I["GET /users/{user}/starred<br/>/martymcenroe/AssemblyZero"]
    I --> J{"204?"}
    J -->|"Yes"| K["STARRED! Alert owner"]
    J -->|"No"| L["AWAITING_STAR<br/>Push harder"]
```

**Trusted declarations** (e.g., "my github username is X") skip the `isGithubUser()` API check. **Verified declarations** (e.g., "github: X") still require API verification to prevent extracting URLs or common words.

---

## Daily Follow-Up Eligibility

The weekday cron (`6:30 AM CT`) selects conversations for AI-generated follow-ups. A conversation is eligible if **all** conditions are met:

| Condition | Why |
|-----------|-----|
| State NOT IN (GHOSTED, STARRED, ESCALATED, INITIAL, IGNORED, BOUNCED) | Only active conversations |
| `is_human_managed = 0` | Don't poke conversations under manual control |
| `star_verified = 0` | Already won, don't keep pushing |
| `message_count >= 1` | Must have had at least one exchange |
| `followup_count < 5` | Max 5 pokes before auto-ghost |
| Last outbound > 20 hours ago | Don't double-send |
| No pending audit result | Wait for current audit to complete |
| No unanswered inbound | Don't poke if they just wrote |

After 5 unanswered pokes, the conversation auto-transitions to `GHOSTED`.

---

## Actions

Each state transition triggers an action that determines the AI's response type.

| Action | Description |
|--------|-------------|
| `RESPOND` | Generate contextual AI response via Bedrock |
| `SEND_RESUME` | Generate response + attach resume PDF |
| `SEND_FORM_RESPONSE` | Generate a reply when a recruiter sends an intake form |
| `CHECK_STAR` | Verify star on GitHub, then respond accordingly |
| `ESCALATE` | Stop auto-reply, alert owner |
| `GHOST` | Stop responding |
| `NONE` | Terminal state, no action |

---

## Related Pages

- [Architecture](Architecture) -- Where the state machine fits in the pipeline
- [Persona & Engagement Model](Persona) -- How state drives AI behavior
- [Send Pipeline](Send-Pipeline) -- Follow-up escalation and ghost-to-reinit
- [Dashboard Guide](Dashboard) -- Managing conversations through their lifecycle
