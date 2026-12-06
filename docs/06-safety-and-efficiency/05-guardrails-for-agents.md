# Guardrails for Agents

**One-line definition:** Agent guardrails are stronger controls for systems that can loop and take actions — including tool allowlists, step budgets, spend limits, and human approvals.

## Why it matters

A chatbot hallucination is embarrassing. An agent hallucination can move money, delete data, or spam customers.

## Why agents need stronger rails

```mermaid
flowchart TD
  loop[Agent_loop] --> moreCalls[Many_model_and_tool_calls]
  moreCalls --> moreRisk[More_ways_to_fail]
  moreRisk --> rails[Stronger_guardrails]
```

Agents multiply risk because they:

- retry automatically
- chain tools
- accumulate context errors
- may act without a human in every step

## Essential agent controls

| Control | What it does |
| --- | --- |
| Tool allowlist | Only approved tools exist |
| Arg validation | Reject dangerous arguments |
| Max steps | Stop infinite loops |
| Time / token budget | Cap cost and latency |
| Rate limits | Prevent storming APIs |
| Human approval gates | Confirm high-risk actions |
| Audit logs | Reconstruct what happened |
| Blast-radius limits | Staging creds, scoped tokens |

## Concrete policy example

Refund agent rules:

1. Can call `getOrder`, `createRefundDraft`
2. Cannot call `wireTransfer`
3. Refunds over $50 require human approval
4. Max 8 loop steps per request
5. If policy docs not retrieved, do not invent eligibility

## Defense in depth

Do not rely on one layer:

1. Prompt policies (help the model behave)
2. Code enforcement (block disallowed actions)
3. Infrastructure permissions (least privilege)
4. Monitoring / alerts (catch drift and abuse)

## Common mistakes

- “The system prompt says not to…” as the only control
- Shared admin credentials for all tools
- No kill switch when an agent misbehaves in production

## Quick check

Q: What is one must-have for any write-capable agent?  
A: Hard enforcement of permissions + clear human approval for high-impact actions.

## Done with Module 6

→ Review the [Glossary](../07-glossary.md)  
→ Return to the [Roadmap](../00-roadmap.md)

When you finish theory, move to Phase 2 coding under `practical/` (coming later).
