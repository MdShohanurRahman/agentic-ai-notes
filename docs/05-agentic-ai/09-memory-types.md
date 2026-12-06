# Memory Types for Agents

**One-line definition:** Agents use different kinds of memory — short-term conversation state, working task state, and long-term stored knowledge/preferences.

## Why it matters

Without memory design, agents forget goals mid-task or leak old irrelevant context into new tasks.

## Simple memory map

```mermaid
flowchart TD
  short[Short_term_chat_memory]
  work[Working_memory_task_state]
  long[Long_term_memory_store]
  agent[Agent]
  short --> agent
  work --> agent
  long --> agent
```

| Type | What it holds | Example |
| --- | --- | --- |
| Short-term | Recent messages | Last 10 chat turns |
| Working memory | Current plan, open steps, tool results | “Step 2 failed; retry with ID X” |
| Long-term | Durable facts / preferences / past cases | “User prefers Bengali summaries” |

## How this connects to earlier topics

- Short-term ≈ [Chat Memory](../04-tools-and-mcp/01-chat-memory.md)
- Long-term often uses DB + maybe [Vector Databases](../03-making-llms-useful/08-vector-databases.md)
- All of it must fit through [Context Engineering](../03-making-llms-useful/04-context-engineering.md)

## Concrete example

Travel-booking agent:

- Short-term: today’s chat about dates
- Working: chosen flight options still under comparison
- Long-term: passport name spelling, seat preference

## Common mistakes

- Dumping long-term memory into every prompt
- No isolation between users/tenants
- Losing working state after a tool error

## Quick check

Q: Is the model’s training data the same as agent long-term memory?  
A: No. Training data is fixed at training time. Agent long-term memory is application-managed storage.

## Next

→ [When Not to Use Agents](10-when-not-to-use-agents.md)

[Back to roadmap](../00-roadmap.md)
