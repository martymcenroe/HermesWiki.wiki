# MITRE ATT&CK & ATLAS Mapping

> Hermes's threat model draws on two MITRE frameworks. **ATT&CK** covers the classic infrastructure and insider-threat techniques that apply to any cloud service. **ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems) covers the AI-native techniques — prompt injection, evasion, poisoning — that ATT&CK does not. Each section below is labeled with its framework, and only techniques **genuinely relevant to Hermes** are included.

Technique identifiers are used as published. ATT&CK IDs are stable. ATLAS added generative-AI techniques in its 2025 releases; where an exact ATLAS ID is still being confirmed it is flagged rather than guessed (see [Standards & Compliance](Standards-and-Compliance) "Claims to verify" discipline).

---

## MITRE ATT&CK — infrastructure & insider techniques

| Technique (ATT&CK ID) | Relevance to Hermes | Control & residual risk |
|-----------------------|---------------------|-------------------------|
| **T1078 Valid Accounts** | The dashboard is the credentialed control surface (full CRUD, admin actions). | RBAC separates owner from viewer; viewer tokens are time-limited (4h) and revocable; owner scoping via API key or GitHub OAuth (`src/auth.js`). **Residual:** single-operator model; secret hygiene is the linchpin. |
| **T1552 Unsecured Credentials** | Compromise of a stored secret (API key, callback secret, cloud keys) would be high-impact. | All secrets encrypted at rest — Cloudflare Secrets and SSM SecureString; `.env*` gitignored and untracked; secrets are never printed to logs (project discipline). **Residual:** credential rotation is a documented procedure; migrating cloud credentials to short-lived tokens is a hardening item (**Roadmap**). |
| **T1562 Impair Defenses** | An attacker who could disable logging or kill switches could operate unseen. | Kill switches and audit controls are owner-only (auth-gated); observability is structured JSON to Cloudflare logs and CloudWatch (see [Observability](Observability-and-Monitoring)). **Residual:** audit logging is **fail-open** — under a logging-store outage, actions proceed and log rows may be dropped rather than blocking work (an availability-over-audit choice). |
| **T1567 Exfiltration Over Web Services** | The system's job is to send outbound email; that is also the only exfiltration channel. | The **only egress is outbound email** (AWS SES / Cloudflare send binding, `src/send.js`); the operator's real PII is never present in outbound content; viewer-mode anonymization prevents PII reaching demo viewers. **Residual:** outbound content is gate-validated, not full-DLP-scanned. |
| **T1059 Command & Scripting Interpreter** | The classic RCE vector — untrusted input reaching an interpreter. | **No interpreter is exposed to model output**: the agent never executes model-produced code, and there is no `eval`/dynamic-`require`/shell path for model text. Operational tooling uses opt-in `--apply` / `--execute` gates. **Residual:** effectively none on the model path. |

---

## MITRE ATLAS — AI-native techniques

| Technique (ATLAS ID) | Relevance to Hermes | Control & residual risk |
|----------------------|---------------------|-------------------------|
| **AML.T0051 LLM Prompt Injection** (direct & indirect) | Inbound recruiter email is adversary-controllable text fed to the model. | Recruiter content is confined to the `user` role; the system prompt is code-assembled, never reflected from input; deterministic first contact removes AI from the opening message; output is re-validated and token-capped (see [OWASP LLM01](OWASP-LLM-and-Agentic-Top-10)). **Residual:** in-turn influence is possible; output gates + human escalation are the backstops. |
| **AML.T0057 LLM Data Leakage** | Crafted queries could try to elicit sensitive data from the model. | The output safety gate blocks SSN-shaped patterns and system-internal identifiers (`src/quality-gates.js`, `src/safety.js`); the operator's real PII is never in the prompt; the knowledge base holds no secrets. **Residual:** paraphrase of curated, non-sensitive facts. |
| **AML.T0054 LLM Jailbreak** | An attacker may try to push the model past its behavioral rules. | Behavioral rules are enforced **after** generation by hard/soft validation gates rather than trusting the model to self-restrain; repeated gate failures escalate to a human (see [Guardrails](Guardrails-and-Evaluation)). **Residual:** a jailbreak yielding a benign-looking but off-policy reply could pass a gate; human review and quality-gate telemetry catch patterns over time. |
| **RAG Poisoning** *(ATLAS 2025; exact AML.T ID to confirm)* | Poisoning the retrieval corpus would let an attacker steer generations. | The Vectorize index is populated **only** from operator-curated knowledge (`src/knowledge.js`, `src/rag.js`); there is **no recruiter-writable path** into the corpus. **Residual:** index integrity depends on dashboard access control. |
| **AML.T0010 AI Supply Chain Compromise** | Compromise of a dependency, model, or build input. | Managed foundation models (no self-hosted weights); minimal pinned dependency surface; lockfile-enforced `npm ci`; infrastructure as code. **Residual:** no automated dependency-CVE scanning yet (**Roadmap**); see [OWASP LLM03](OWASP-LLM-and-Agentic-Top-10). |
| **AML.T0034 Cost Harvesting** | Driving up LLM/API cost by amplifying work. | Output-token caps, exchange-count escalation, batched queueing, and a provisioned AWS **budget kill switch** bound cost amplification; CloudWatch alarms on latency/throttle (see [Cost Management](Cost-Management), [Observability](Observability-and-Monitoring)). **Residual:** no synchronous per-conversation spend cap (**Roadmap**). |

---

## Why both frameworks

Several Hermes threats have both an infrastructure face and an AI-native face, and it takes both frameworks to describe them honestly:

- **Exfiltration** is `T1567` (ATT&CK, the email egress channel) *and* `AML.T0057` (ATLAS, the model as an unintended disclosure path). Hermes controls both ends.
- **Supply chain** is a generic dependency concern *and* `AML.T0010` (the AI-specific model/build surface). The same roadmap item — dependency scanning — closes both.
- **Prompt injection** (`AML.T0051`) has no clean ATT&CK equivalent; it is the canonical reason the AI-native framework exists, and it is the single risk Hermes's architecture is most deliberately shaped around.

---

## Related Pages

- [Standards & Compliance](Standards-and-Compliance) — the index and posture statement
- [OWASP LLM & Agentic Top 10](OWASP-LLM-and-Agentic-Top-10) — the same controls against the OWASP risk taxonomy
- [Security & Safety](Security) — the underlying threat model and secret management
- [NIST Alignment](NIST-Alignment) — governance and control-family mapping
- [Kill Switches & Rollback](Kill-Switches-and-Rollback) — response and containment controls
