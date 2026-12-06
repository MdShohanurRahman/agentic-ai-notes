# Supervisor / Orchestrator Pattern

**One-line definition:** A supervisor agent (orchestrator) receives the goal, chooses which worker agents or tools should act, and combines their results.

## Why it matters

It is a common multi-agent design: one “manager” brain, several specialists.

## Analogy

A restaurant floor manager assigns waiters and kitchen stations, then checks that the table’s full order is complete.

## Diagram

```mermaid
flowchart TD
  user[User_request] --> supervisor[Supervisor_agent]
  supervisor --> billing[Billing_agent]
  supervisor --> tech[Tech_agent]
  supervisor --> docs[Docs_RAG_agent]
  billing --> supervisor
  tech --> supervisor
  docs --> supervisor
  supervisor --> reply[Final_response]
```

## What the supervisor decides

- Which sub-agent should handle this part
- Whether to call specialists in sequence or parallel
- When the overall goal is complete
- What to tell the user

## Concrete example

User: `I was charged twice and the app crashes on receipt download`

Supervisor plan:

1. Ask billing agent to inspect duplicate charges
2. Ask tech agent to check crash logs for receipt download
3. Merge findings into one reply with next actions

## Design tips

- Give workers narrow tools and clear contracts
- Keep supervisor responsible for final user communication
- Pass structured outputs between agents when possible
- Cap handoffs (avoid infinite supervisor ↔ worker ping-pong)

## Common mistakes

- Supervisor that also owns every tool (not actually specialized)
- Workers that talk directly to the user with conflicting messages
- No shared definition of “done”

## Quick check

Q: Is a supervisor required for multi-agent systems?  
A: No, but it is a popular and understandable orchestration pattern.

## Next

→ [Memory Types for Agents](09-memory-types.md)

[Back to roadmap](../00-roadmap.md)
