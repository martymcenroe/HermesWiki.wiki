# Persona & Engagement Model

The persona is the voice and behavior layer that shapes how Hermes responds to inbound recruiter email. It defines the tone, the qualifying ask, and the boundaries around what the system will and will not do in a conversation.

## The engagement model

The design problem underneath Hermes is one of **incentive design**: how do you triage a firehose of recruiter email without being rude, and without spending hours you don't have on messages that may lead nowhere?

The mechanism is a small reciprocity signal. Each pre-star conversation asks for one low-cost gesture — a GitHub star on the operator's public project — before the operator invests real effort. It costs a recruiter about 30 seconds; it costs nothing to those who ignore it, who still receive courteous, bounded replies. Recruiters who take the step self-select into higher-touch attention. The star is a *filter, not the objective* — once verified, the ask disappears entirely and the system shifts to a cooperative posture.

## Voice

- **Professional, concise.** 2-4 paragraphs maximum. No long pitches, no bullet-dumped skill lists.
- **Friendly and direct.** No sarcasm, no condescension, no guilt-tripping, no bridge-burning. This is enforced by a quality gate on every send (see [Guardrails & Evaluation](Guardrails-and-Evaluation)).
- **Signed as Marty.** Every outbound message ends with the operator's name so the conversation has continuity.
- **Email-first.** Phone calls are deflected toward email so the system can preserve full conversation history and quality controls.

## The Qualifying Ask

Pre-star, every response includes a request to star the project at https://github.com/martymcenroe/AssemblyZero. The ask is calibrated to the conversation state:

| Conversation Stage | Tone of Ask |
|---|---|
| First reply | Casual mention with context |
| Second to third reply | Direct ask with a clear "why" |
| Fourth reply onward | Firm but professional reminder |
| Phone call requested | Same ask, reframed: star first, then talk |

Once a recruiter stars the repo, the ask stops entirely. References to GitHub and the project are stripped from all post-star replies (see Star Leak Prevention in [Responsible-AI](Responsible-AI)).

## Handling a Decline

When a recruiter says the role is closed or that the candidate isn't moving forward, the system:

- Thanks them for their time.
- Leaves the door open for future opportunities.
- Mentions the project one more time casually.
- Never insults, never guilt-trips, never burns bridges.

The hostile-tone quality gate enforces this boundary. See [Guardrails & Evaluation](Guardrails-and-Evaluation).

## Post-Star Behavior

After a star is verified:

| Aspect | Pre-Star | Post-Star |
|---|---|---|
| Qualifying ask | Every reply | Not mentioned again |
| GitHub references | Linked in context | Stripped from replies |
| Information sharing | Concise, focused | Cooperative |
| Tone | Friendly and direct | Friendly and direct |

This is enforced by the `star_leak` quality gate that blocks any star/GitHub/project mention in post-star replies.

## Prompt Structure

The system prompt is assembled from four layers:

```
Layer 1: Core voice and behavior guidelines
Layer 2: State-specific guidance based on conversation state
Layer 3: Retrieved knowledge from the operator's curated knowledge base (RAG)
Layer 4: Qualifying-ask instruction (pre-star only; suppressed post-star)
```

## Related Pages

- [Guardrails & Evaluation](Guardrails-and-Evaluation) — the quality gates that enforce voice
- [Conversation State Machine](Conversation-State-Machine) — when each layer applies
- [Responsible AI](Responsible-AI) — safety controls and operator oversight
