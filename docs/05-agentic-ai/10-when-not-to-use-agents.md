# When Not to Use Agents

**One-line definition:** Agents are powerful but costly and less predictable. Use simpler solutions when a script, form, workflow, or plain LLM call is enough.

## Why it matters

The fastest way to fail an AI project is to over-agent a problem that needed a checkbox and an API call.

## Prefer something simpler when...

| Situation | Better fit |
| --- | --- |
| Single deterministic step | Normal code / workflow |
| Strict compliance path | Fixed workflow + validation |
| One FAQ answer from docs | RAG chatbot |
| Pure writing help | Plain LLM |
| Need guaranteed latency/cost | Narrow tool-using call or non-LLM logic |

## Cost and reliability reality

Agents often:

- use more tokens (many thoughts + tool results)
- take longer (multi-step loops)
- fail in new ways (wrong tool, infinite retries)
- need stronger monitoring and guardrails

## Diagram

```mermaid
flowchart TD
  need[Need_AI_feature] --> q1{Needs_multi_step_autonomy}
  q1 -->|No| simple[Chat_RAG_or_one_tool_call]
  q1 -->|Yes| q2{Can_a_workflow_encode_it}
  q2 -->|Yes| workflow[Workflow_plus_LLM_steps]
  q2 -->|No| agent[Agent_loop_with_limits]
```

## Concrete example

“Generate a monthly sales PDF from the database” is usually a scheduled job, not an agent.

“Investigate why this customer’s onboarding is stuck across 4 systems and propose fixes” is closer to an agent (with human approval).

## Healthy defaults

1. Start simple
2. Add tools
3. Add workflows
4. Add agent loops only where flexibility pays for itself
5. Always set max steps, budgets, and approvals for risky actions

## Common mistakes

- Multi-agent demo for a CRUD form
- No owner watching failure rates/cost
- Measuring only happy-path demos

## Quick check

Q: What is a good first question before building an agent?  
A: “Would a workflow or single tool-calling LLM call solve this reliably?”

## Next module

→ [Guardrails](../06-safety-and-efficiency/01-guardrails.md)

[Back to roadmap](../00-roadmap.md)
