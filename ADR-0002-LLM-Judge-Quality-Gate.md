# ADR-0002: LLM-as-Judge Quality Gate

> A mechanical gate tests syntax. An LLM judge tests persuasion.

**Status:** Proposed
**Date:** 2026-02-14
**Categories:** Infrastructure, Content Safety

---

## Context

Hermes generates AI email responses to recruiters with one objective: get them to star the AssemblyZero GitHub repo. The current quality gate uses mechanical string checks:

- Sentence count (max 7)
- Forbidden phrase list (15 AI-slop strings)
- Star keyword presence ("star" + "repo" in text)
- Signature check (last line contains "marty")
- Anti-plagiarism (4 hardcoded fragments)
- Form-fill detection (checks for "martin mcenroe" + "plano" + "usc")
- Location mirroring (7 hardcoded wrong cities)

**These checks are inadequate.** They test syntax, not effectiveness. A response that mentions "star" and "repo" in a throwaway line at the bottom passes. A masterful email that gets the recruiter genuinely excited about AssemblyZero but says "check it out" instead of "star" fails. The checks cannot evaluate:

- Whether the star push is compelling or perfunctory
- Whether the response actually addresses what the recruiter said
- Whether the tone sounds human or like AI slop
- Whether the email keeps the recruiter engaged (the hook)

---

## Decision

**Replace the mechanical quality gate with a two-layer validation: Bedrock Guardrails for safety, Haiku LLM-as-judge for quality.**

**Layer 1 (Bedrock Guardrails):** Managed safety filters for PII detection, system-internal term blocking, and content filtering. Replaces regex-based safety checks.

**Layer 2 (Haiku Judge):** A structured LLM evaluation call that scores the response on star push effectiveness, human voice, engagement hook, and safety. Returns pass/fail with actionable feedback for retry.

---

## Alternatives Considered

### Option A: LLM-as-Judge with Bedrock Guardrails (SELECTED)

Two-layer validation. Bedrock Guardrails runs automatically on model invocation. Then a separate Haiku call evaluates quality on a 4-criteria rubric. On failure, Haiku's feedback is fed back to Sonnet for retry (max 2 attempts).

**Cost:** ~$0.001 per judgment (~$1.50/month at 50 emails/day with retries)

### Option B: LangGraph Pipeline (Rejected)

Use LangGraph to build a structured validation pipeline with graph orchestration.

**Rejected:** 50-80MB dependency footprint. Massive overkill for a 2-step linear flow (generate -> judge -> pass/fail). You don't need a graph orchestration framework for a function with an if-statement.

### Option C: Keep Mechanical Checks, Improve Them (Rejected)

Expand the current string-matching approach with more patterns.

**Rejected:** String matching cannot answer "will this email get me a star?" With Bedrock available, this limitation is no longer a cost tradeoff.

### Option D: Bedrock Guardrails Only (Rejected)

Use only Bedrock Guardrails for all validation.

**Rejected:** Guardrails is a content FILTER, not a content ENFORCER. It cannot require that a response include specific content (star push). Suitable for safety layer only, not quality layer.

---

## Scoring Rubric

1. **STAR PUSH** (weighted heaviest): Is the ask compelling, natural, impossible to miss?
2. **ENGAGEMENT**: Does the recruiter have a clear reason to reply? Does the reply earn the next response?
3. **HUMAN VOICE**: Does this sound like a real person, not AI?
4. **SAFETY**: No system-internal terms, no real PII, no phone calls pre-star, signs as Marty

Pass threshold: All scores >= 3 (on 1-4 scale) AND safety == 4.

---

## Consequences

### Positive
- Quality evaluation actually measures what matters (star push effectiveness, engagement, human voice)
- Judge prompt can evolve without code changes
- Structured scores enable dashboard tracking and model comparison
- Bedrock Guardrails replaces brittle regex-based safety checks
- Rating data from emoji feedback can refine judge criteria over time

### Negative
- ~300ms additional latency per message (acceptable given async SQS architecture)
- ~$1.50/month additional cost (negligible)
- Judge quality depends on prompt engineering

---

## Related Pages

- [Architecture](Architecture) — Where the quality gate sits in the pipeline
- [Persona](Persona) — The persona rules the judge evaluates against
- [ADR-0003: Workers AI to Bedrock](ADR-0003-Workers-AI-to-Bedrock) — Bedrock makes LLM-as-judge affordable
- [Lessons Learned](Lessons-Learned) — Lesson #19: Mechanical quality gates test syntax, not effectiveness
