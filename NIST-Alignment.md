# NIST Alignment

> This page maps Hermes to the **NIST AI Risk Management Framework** (AI RMF 1.0) functions, to the **NIST SP 800-53 Rev. 5** control families it genuinely touches, and notes its adjacency to **ISO/IEC 42001**. Hermes is not assessed or certified against any of these — the mapping shows where the design already reflects the frameworks' intent, and is explicit about what is partial or absent.

---

## NIST AI RMF — Govern · Map · Measure · Manage

| Function | How Hermes addresses it | Evidence |
|----------|-------------------------|----------|
| **Govern** — a culture of risk management | Design decisions are recorded as ADRs with context, decision, and consequences; a "Decision Frames" doctrine guides them; there is a single accountable owner; a roadmap tracks deferred work. | [ADR-0001](ADR-0001-RAG-Stays-on-Cloudflare)–[ADR-0008](ADR-0008-SES-Account-Consolidation), [Decision Frames](Decision-Frames), [Roadmap](Roadmap), this Standards & Compliance section |
| **Map** — context and risk identification | A documented threat model with mitigations; a full data-flow architecture; this framework cross-walk (OWASP/ATT&CK/ATLAS) maps risks to controls. | [Security & Safety](Security), [Architecture](Architecture), [OWASP mapping](OWASP-LLM-and-Agentic-Top-10), [MITRE mapping](MITRE-ATTACK-and-ATLAS-Mapping) |
| **Measure** — analyze, assess, track | **1,600+ automated tests across 90 test suites**, green, run in CI on every push/PR; hard safety gates and ~a dozen soft quality gates on every generation; structured observability and per-failure quality-gate telemetry (`error_notes`). | `.github/workflows/ci.yml`, [Guardrails & Evaluation](Guardrails-and-Evaluation), [Observability & Monitoring](Observability-and-Monitoring) |
| **Manage** — act on risk | Layered kill switches and rollback; SQS DLQ circuit breaker; auto-escalation of legal threats and high-value inbound to a human; CloudWatch alarms routed to email; human review queues for AI-proposed actions. | [Kill Switches & Rollback](Kill-Switches-and-Rollback), [Responsible AI](Responsible-AI), [Observability & Monitoring](Observability-and-Monitoring) |
| **Measure — ongoing evaluation** | **Roadmap:** an LLM-as-judge evaluator to score generations on quality and safety, replacing the current mechanical checks. | [ADR-0002](ADR-0002-LLM-Judge-Quality-Gate) (proposed) |

---

## NIST SP 800-53 Rev. 5 — control families Hermes touches

Only the families with a real Hermes control are listed. Coverage is **informal** (design-level, not assessed against the catalog).

| Family | Representative intent | Hermes implementation | Coverage |
|--------|-----------------------|------------------------|----------|
| **AC — Access Control** | Least privilege, role separation, session management | Owner/viewer RBAC across three auth methods; time-limited, revocable viewer tokens; session TTLs; least-privilege CI token (`contents: read`) | Implemented (`src/auth.js`) |
| **AU — Audit & Accountability** | Event logging, review, retention | Structured AI-interaction logs (`src/observability.js`); a forensic interaction log (`src/interaction-log.js`); `cron_log` execution records; per-failure quality-gate codes | Implemented; **fail-open** logging (availability-over-audit) |
| **SC — System & Communications Protection** | Transmission confidentiality/integrity, cryptographic protection | TLS on all hops; **HMAC-SHA256, constant-time-verified** inter-service callback (`src/lambda-callback.js`, `src/crypto.js`); SigV4-signed AWS calls; secrets encrypted at rest | Implemented |
| **SI — System & Information Integrity** | Input validation, flaw remediation, monitoring | Untrusted input isolated to the `user` role; hard/soft output-validation gates; PII-pattern blocking; a suite of 1,600+ automated tests gating regressions | Implemented |
| **IR — Incident Response** | Detection, response, containment | Escalation states (legal threat, allowlisted company); CloudWatch alarms → SNS → email; layered kill switches; a DLQ investigation runbook | Implemented (informal — no formal IR plan document) |
| **CM — Configuration Management** | Baseline configuration, change control | Infrastructure as code (AWS CDK, `wrangler.toml`); all configuration in version control; tracked D1 migrations | Implemented |
| **CP — Contingency Planning** | Recovery and continuity | Instant Worker rollback (`wrangler rollback`), Lambda rollback, SQS 14-day message retention | Partial — no multi-region failover (out of scope by design) |
| **SR — Supply Chain Risk Management** | Component authenticity, vulnerability management | Pinned dependencies + lockfile-enforced installs; managed foundation models | Partial — **no automated vulnerability scanning yet** (**Roadmap**) |

### Families not addressed (honest gaps)

| Family | Status |
|--------|--------|
| **PE — Physical Protection** | Not applicable — fully cloud-hosted on managed providers (Cloudflare, AWS). |
| **AT — Awareness & Training** | Not applicable — single operator, no workforce. |
| **CA / RA — Assessment, Authorization & Risk Assessment** | **Not formally addressed** — no certification, formal risk assessment, or third-party authorization. Risk is managed via ADRs and this mapping, not a formal program. |
| **PL / PM — Planning & Program Management** | Not formally addressed — appropriate to a personal tool, not an organizational AI program. |

---

## ISO/IEC 42001 adjacency

ISO/IEC 42001 defines an **AI management system** — the organizational processes for governing AI responsibly across its lifecycle. Hermes is a single-operator project, not an organization, so 42001 **conformance is neither claimed nor applicable**. Several of its practices are nonetheless mirrored informally:

| ISO/IEC 42001 theme | Hermes analogue |
|---------------------|-----------------|
| Documented AI policy and objectives | A single, explicit system objective and a documented persona/behavioral policy ([Persona](Persona), [Responsible AI](Responsible-AI)) |
| Risk-based decision records | ADRs 0001–0008 with context/decision/consequences |
| Lifecycle management | Roadmap, tracked migrations, deploy-and-verify discipline |
| Audit trail | Structured interaction and escalation logging |
| Transparency | A public wiki documenting design, controls, and limitations |

This is **adjacency, not conformance** — there is no ISO management-system audit.

---

## The honest bottom line

Hermes reflects the *intent* of the NIST AI RMF well for its size: decisions are governed and recorded, risks are mapped, generations are measured and gated, and failures are managed with real containment controls. Against SP 800-53 it has genuine controls in AC, AU, SC, SI, IR, and CM, and partial coverage in CP and SR. What it does **not** have is a **formal assurance program** — no certification, no external assessment, no continuous vulnerability scanning yet. For a personal, single-operator tool that is a deliberate and appropriate scope; this page states it plainly rather than implying more.

---

## Related Pages

- [Standards & Compliance](Standards-and-Compliance) — the index and posture statement
- [OWASP LLM & Agentic Top 10](OWASP-LLM-and-Agentic-Top-10) — risk-taxonomy mapping
- [MITRE ATT&CK & ATLAS Mapping](MITRE-ATTACK-and-ATLAS-Mapping) — attacker-technique mapping
- [Guardrails & Evaluation](Guardrails-and-Evaluation) — the Measure-function controls in detail
- [Observability & Monitoring](Observability-and-Monitoring) — logging and alerting
- [Kill Switches & Rollback](Kill-Switches-and-Rollback) — the Manage-function controls
