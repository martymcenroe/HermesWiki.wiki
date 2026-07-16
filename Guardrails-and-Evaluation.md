# Guardrails & Evaluation

> Every AI-generated email passes through two layers of validation. The safety layer kills dangerous messages. The quality layer improves mediocre ones.

---

## Two-Layer Validation Architecture

```mermaid
flowchart TD
    GEN["Generate Response<br/>(Sonnet)"] --> SAFE{"Safety Gate<br/>(Hard — no retry)"}
    SAFE -->|"FAIL"| KILL["Kill message<br/>Escalate after 3 failures"]
    SAFE -->|"PASS"| QUAL{"Quality Gate<br/>(Soft — retry with correction)"}
    QUAL -->|"FAIL"| CORR["Build correction prompt"]
    CORR --> GEN
    QUAL -->|"PASS"| SEND["Send via SES"]
    CORR -.->|"Max 3 retries"| KILL
```

**Safety gates** catch responses that must never be sent — system-internal terms, real PII, empty responses. Failure is terminal; no retry can fix these.

**Quality gates** catch responses that are sendable but suboptimal — too long, missing star push, wrong tone. Failure triggers a targeted correction prompt and retry (up to 3 attempts).

---

## Safety Gates (Hard, No Retry)

### System-Internal Terms

A blocklist catches outbound drafts that include system-internal terminology — model names, infrastructure references, generic chatbot self-references. These represent broken output rather than intended communication; any match kills the response immediately. The specific list is maintained in the source code and updated as models and patterns evolve.

### Real PII Detection

| Pattern | Regex | What It Catches |
|---------|-------|-----------------|
| Full SSN | `\b\d{3}-\d{2}-\d{4}\b` | 123-45-6789 format |

### Empty Response

Null, empty, or whitespace-only responses are killed.

---

## Quality Gates (Soft, Retry with Correction)

7 quality checks run in sequence. First failure short-circuits.

### 1. Sentence Count

Max 7 sentences. Filtered to exclude URLs and ellipsis-only lines.

**Failure code:** `too_long_{count}_sentences`

### 2. Forbidden AI-Slop Phrases

15 phrases that make responses sound like a chatbot:

> "thrilled", "excited", "aligns perfectly", "leveraging", "would love the opportunity", "look forward to", "don't hesitate", "eager to", "my expertise", "my extensive experience", "with over", "thank you for considering", "best regards", "i'm confident that", "i believe my skills"

**Failure code:** `forbidden_phrase:{phrase}`

### 3. Star Push Validation (Context-Dependent)

**Pre-star** (`star_verified = false`): Response MUST contain the repo URL (`github.com/martymcenroe/AssemblyZero`) OR both "star" and "repo"/"github". Pre-star, every reply carries the qualifying ask; this gate enforces that it isn't silently dropped.

**Post-star** (`star_verified = true`): Response must NOT mention stars, GitHub, or AssemblyZero. The star demand stops the moment they've starred. Leaking star references into post-star conversations breaks the persona shift.

**Failure codes:** `missing_star_push` (pre-star), `star_leak` (post-star)

### 4. Signature

Last line must contain "marty" (case-insensitive).

**Failure code:** `missing_signature`

### 5. Hostile Tone

27 phrases that signal sarcasm, condescension, guilt-tripping, or bridge-burning:

> "tells me everything i need to know", "good luck filling", "i can't work with you", "i question how serious", "you clearly", "if you can't even", "if you can't follow through", "can't be bothered", "speaks volumes about", "waste my time", "wasting my time", "not worth my time", "you people", "your loss", "don't bother", "good luck with that", "clearly not serious", "unprofessional", "how hard is it", "it's a simple ask", "all i asked", "disappointing", "frankly", "honestly pathetic", "laughable"

**Failure code:** `hostile_tone:{phrase}`

### 6. Anti-Plagiarism

Checks against 4 hardcoded example conversation fragments. If >= 2 fragments match, the AI copied the few-shot examples instead of composing a response.

**Failure code:** `plagiarized_example`

### 7. Location Mirroring

Extracts the recruiter's mentioned city. Fails if the response contains a wrong city (Austin, Chicago, Denver, Seattle, Portland) instead of matching the recruiter's location.

**Failure code:** `wrong_location:{city}`

---

## Correction Prompt Builder

Each failure type maps to a specific, targeted correction instruction:

| Failure | Correction Prompt |
|---------|-------------------|
| `too_long` | "WAY TOO LONG. Rewrite in 2-4 sentences MAX." |
| `forbidden_phrase` | "Rewrite casually — sound like a real person, not a chatbot." |
| `missing_star_push` | "Include: https://github.com/martymcenroe/AssemblyZero" |
| `star_leak` | "REMOVE all references to GitHub, starring, repos, and AssemblyZero." |
| `missing_signature` | "Sign off as 'Marty' on the last line." |
| `plagiarized_example` | "DO NOT copy examples. Read the ACTUAL email." |
| `hostile_tone` | "Your tone is HOSTILE, SARCASTIC, or CONDESCENDING. REWRITE with professional, friendly tone." |
| `wrong_location` | "READ THE EMAIL and use THEIR EXACT city." |

The correction prompt is appended to the original prompt, and Sonnet regenerates. After 3 failed attempts, the pipeline escalates.

---

## Audit Pipeline Safety

### Star Leak Stripping

Post-star conversations must never reference starring or AssemblyZero. The audit pipeline strips star references from drafts destined for post-star conversations.

### Hallucination Blocking

The audit pipeline detects false star confirmation ("I see you starred") when `star_verified = false`. Prevents the AI from claiming a star happened when it didn't.

---

## Intent Classifier Guardrails

The `github_username` intent requires actual username provision — not just GitHub discussion. Tightened in #236:

- **Context gate**: Email must contain GitHub-context words (github, star, starred, username, repo, repository, handle, account)
- **Negative filter**: "don't have github", "no github", "not on github" → returns null immediately
- **Trusted declarations**: "my github username is X" → accepted without API verification
- **Verified declarations**: "github: X", "I'm X on github" → requires GitHub API verification (`GET /users/{username}`)
- **Skip words**: 110+ common English words excluded from candidate matching

---

## Evaluation

Evaluation here is **layered and continuous**, not a single held-out benchmark — appropriate for a system whose "correct output" is a judgment call about tone and fit, not a labelable answer. Four layers, fastest feedback to slowest:

### 1. The correction loop, measured

Every quality-gate failure is logged per message (`gate_failures`, `retry_count`, `error_notes`), so the gates' effectiveness is observable in production, not assumed. Across the AI-generated replies sent so far:

| Corrections needed | Share of AI drafts |
|---|:---:|
| 0 — passed on the first try | ~49% |
| resolved within 2 corrections | ~97% |
| hit the 3-retry cap → escalate to human | ~3% |

This makes the gates a **live quality gauge**, not just a safety net: a rising cap-hit rate concentrated in one class of recruiter is the earliest signal that the persona is failing on that class.

### 2. An independent audit pass

A separate Sonnet pipeline audits generated output *after* the gates — stripping star references from post-star drafts, catching false "I see you starred" confirmations, and proposing actions for operator approval. In token terms it is the **largest consumer in the system**: roughly 20M of ~24M total tokens and 2,500 of ~3,150 model calls. The system spends far more inference on checking its own output than on producing the first draft.

### 3. A human rating loop

The operator scores individual responses on a 1–5 scale (`response_ratings`); low scores drive prompt and gate changes. It is small and deliberate — this is the **ground-truth signal** the automated layers are tuned against.

### 4. Regression tests

1,600+ automated tests across 90 suites gate every change, concentrated on the components most likely to silently regress a prompt tweak: the rate extractor, the state machine, the quality gates themselves, and the persona/prompt builder.

**The honest tradeoff:** there is no large labeled offline eval set with automated scoring. For a single-operator system whose quality bar is one person's voice, the human rating loop *is* the eval set — which means evaluation depth scales with operator attention, not automatically. [ADR-0002](ADR-0002-LLM-Judge-Quality-Gate) below is the proposed path to close that gap.

---

## LLM-as-Judge (Proposed)

[ADR-0002](ADR-0002-LLM-Judge-Quality-Gate) proposes replacing mechanical quality checks with a Haiku LLM judge evaluating:

| Criterion | Weight | Question |
|-----------|--------|----------|
| Star push | Highest | Is it compelling, natural, impossible to miss? |
| Engagement | High | Does the recruiter have a reason to reply? |
| Human voice | Medium | Does it sound like a real person? |
| Safety | Hard gate | No system-internal terms, no real PII, signs as Marty? |

- Pass threshold: All scores >= 3 (1-4 scale), safety == 4
- Cost: ~$0.001/judgment
- Latency: ~300ms additional (acceptable in async SQS pipeline)

---

## Related Pages

- [Standards & Compliance](Standards-and-Compliance) — Framework mapping (OWASP, MITRE ATT&CK/ATLAS, NIST)
- [Responsible AI](Responsible-AI) — Ethical considerations and safety practices
- [Kill Switches & Rollback](Kill-Switches-and-Rollback) — What happens when guardrails fail
- [Persona](Persona) — The behavioral rules guardrails enforce
- [ADR-0002: LLM-as-Judge](ADR-0002-LLM-Judge-Quality-Gate) — Proposed replacement for mechanical gates
