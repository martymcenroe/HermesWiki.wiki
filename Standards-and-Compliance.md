# Standards & Compliance

> Hermes is a single-operator autonomous email agent, not a multi-tenant enterprise platform. This section maps the controls that **actually exist in the codebase** to the major AI-security and governance frameworks — honestly, including where coverage is partial, on the roadmap, or deliberately out of scope. Every mapping cites the real mechanism behind it.

---

## Posture Statement

Hermes answers recruiter email on behalf of one person, in production, at a few hundred messages per month (~$5–7/mo). Its security posture follows from three facts about its design:

- **One untrusted input.** The only adversary-controlled data is inbound recruiter email. It is treated as data, never as instructions — it lives exclusively in the model's `user` role and is never promoted into the system prompt or the knowledge base. See [Responsible AI](Responsible-AI) and [Security & Safety](Security).
- **A narrow blast radius.** The agent's only external action is *drafting an email reply*. Model output is never executed as code, never used to build SQL or shell. A deterministic [state machine](Conversation-State-Machine) bounds what can happen next, hard and soft [validation gates](Guardrails-and-Evaluation) sit between generation and send, and layered [kill switches](Kill-Switches-and-Rollback) stop the system at conversation, pipeline, or full-shutdown granularity.
- **Curated trust anchors.** The persona is hardcoded; the RAG knowledge base is operator-curated in D1. The model is a managed AWS Bedrock foundation model — there are no self-hosted weights to tamper with and no fine-tuning corpus to poison.

**Data handled.** The personal data Hermes processes is inbound recruiter correspondence (names, email addresses, message content), used to generate a reply and retained in the operator's private D1 database for conversation continuity. Dashboard "viewer" access masks it at render time (`src/dashboard/anonymize.js`). The operator's own sensitive PII (SSN, date of birth, home address, driver's license) is **never transmitted** by the system.

**What this mapping is — and is not.** Hermes is **not certified** against any framework. There is no SOC 2, no ISO audit, no third-party penetration test on record. Its single-operator scope means several enterprise controls (multi-tenant isolation, a formal incident-response program, continuous vulnerability scanning) are either on the roadmap or intentionally absent. The purpose of this section is to demonstrate that the architecture was **built with these frameworks in mind**, and to be candid about the gaps — an honest control map, not a compliance certificate.

---

## How to read these pages

- Each control is cited to a **real file or mechanism**. Where a control is not yet built, it is marked **Roadmap**. Where a framework item is genuinely unaddressed, it says so.
- Every mapping row states the **residual risk** that remains after the control. A control that reduces a risk is not the same as one that eliminates it.
- Framework identifiers are used as published: OWASP LLM Top 10 (2025), OWASP Agentic Top 10 (2026), MITRE ATT&CK, MITRE ATLAS, NIST AI RMF, NIST SP 800-53 Rev. 5, ISO/IEC 42001.

---

## The section

| Page | What it maps |
|------|--------------|
| [OWASP LLM & Agentic Top 10](OWASP-LLM-and-Agentic-Top-10) | Each 2025 LLM risk (LLM01–LLM10) and 2026 Agentic risk (ASI01–ASI10) → Hermes control → residual risk |
| [MITRE ATT&CK & ATLAS Mapping](MITRE-ATTACK-and-ATLAS-Mapping) | Infrastructure/insider techniques (ATT&CK) and AI-native techniques (ATLAS), each row labeled by framework |
| [NIST Alignment](NIST-Alignment) | NIST AI RMF functions (Govern/Map/Measure/Manage), SP 800-53 Rev. 5 control families Hermes touches, and ISO/IEC 42001 adjacency |

## Related control documentation

These existing pages are the primary sources the mappings above cite:

| Page | Role in the control set |
|------|------------------------|
| [Security & Safety](Security) | Threat model, secret management, prompt-injection isolation, dashboard auth |
| [Responsible AI](Responsible-AI) | Disclosure, escalation, human oversight, prompt-injection defense, ethical framework |
| [Guardrails & Evaluation](Guardrails-and-Evaluation) | The safety (hard) and quality (soft) validation gates in detail |
| [Kill Switches & Rollback](Kill-Switches-and-Rollback) | Per-conversation, pipeline, and full-shutdown controls; rollback procedures |
| [Observability & Monitoring](Observability-and-Monitoring) | CloudWatch alarms, structured logging, audit telemetry |
| [Executive Summary](Executive-Summary) | The five-minute overview of what Hermes is and what controls it |

---

## Assurance snapshot

| Dimension | State |
|-----------|-------|
| Automated tests | **1,600+ tests across 90 test suites**, green; run in CI on every push and PR (`.github/workflows/ci.yml`) |
| Infrastructure as code | AWS via CDK; Cloudflare via `wrangler.toml`; all in version control |
| Secret handling | Encrypted at rest (Cloudflare Secrets, SSM SecureString); `.env*` gitignored and untracked |
| Inter-service auth | HMAC-SHA256, constant-time verified, fail-closed (`src/lambda-callback.js`) |
| Formal certification | None — single-operator personal tool (by design) |
| Continuous vuln scanning | Not yet enabled (**Roadmap**) |

---

## Related Pages

- [Executive Summary](Executive-Summary) — what Hermes is, in five minutes
- [Architecture](Architecture) — the data-flow this posture protects
- [Security & Safety](Security) — threat model and secret management
- [Responsible AI](Responsible-AI) — the ethical framework behind the controls
