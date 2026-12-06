# Single Agent vs Agentic System

**One-line definition:** One capable agent can still be “agentic.” An agentic system may include one agent or many agents working together under orchestration.

## Why it matters

Video 2 style teaching often stresses this: **agentic AI ≠ must be multi-agent**. Autonomy and tool-using loops matter more than headcount.

## Diagram

```mermaid
flowchart TD
  subgraph single [Single_agent_system]
    a1[One_agent_many_tools]
  end
  subgraph multi [Multi_agent_system]
    s[Supervisor]
    b[Research_agent]
    c[Writer_agent]
    d[Reviewer_agent]
    s --> b
    s --> c
    s --> d
  end
```

## Comparison

| | Single agent | Multi-agent system |
| --- | --- | --- |
| Setup | Simpler | More moving parts |
| Best when | One role can own the goal | Clear specialties / separation help |
| Risk | Overloaded prompt/tools | Coordination overhead, higher cost |

## Concrete example

**Single agent:** support agent with tools for orders, refunds, and FAQ RAG.

**Multi-agent:** triage agent routes to billing agent / tech agent / returns agent.

Both can be agentic if they pursue goals with autonomous tool-using loops.

## Rule of thumb

Start with one agent. Split into multiple agents when:

- prompts become conflicting
- tools permissions must differ by role
- specialists clearly improve quality

## Common mistakes

- Creating five agents for a FAQ bot
- Calling a pipeline of scripts “multi-agent” with no LLM decisions
- No shared definition of done across agents

## Quick check

Q: Can a system with one agent be called agentic AI?  
A: Yes, if that agent autonomously works toward goals with tools/reasoning loops.

## Next

→ [Multi-Agent Collaboration](06-multi-agent.md)

[Back to roadmap](../00-roadmap.md)
