# What is an AI Agent?

**One-line definition:** An AI agent is a system that uses an LLM as its brain to pursue a goal by planning, calling tools, observing results, and continuing until the goal is complete or blocked.

## Why it matters

This is the core idea of the repo. Everything earlier (prompts, RAG, tools, MCP) becomes parts around this brain.

## Recipe of an agent

```mermaid
flowchart TD
  goal[Goal_from_user_or_event] --> brain[LLM_brain]
  brain --> plan[Plan_or_decide]
  plan --> tools[Tools_APIs_MCP]
  tools --> observe[Observe_results]
  observe --> brain
  brain --> done[Final_result]
```

Core pieces:

1. **Goal** — what success means
2. **Brain (LLM)** — reasoning and decisions
3. **Tools** — ways to act or fetch facts
4. **Memory / context** — what it can see now
5. **Loop** — keep going until done or stop conditions hit

## Concrete example

Goal: `Create a GitHub issue summarizing today's failing tests`

1. Read CI logs (tool)
2. Summarize failures (LLM)
3. Open GitHub issue (tool)
4. Return issue URL

## Agent vs plain LLM

| Plain LLM | AI Agent |
| --- | --- |
| Answers in text | Works toward a goal |
| No external actions by default | Uses tools/resources |
| One-shot reply common | Multi-step loop common |

## Common mistakes

- Building an agent when a form + script is enough
- No stop conditions (infinite loops)
- Goal too vague (“make things better”)

## Quick check

Q: What is usually the “brain” of a modern AI agent?  
A: An LLM (sometimes plus routing logic around it).

## Next

→ [Thought–Action–Observation](03-thought-action-observation.md)

[Back to roadmap](../00-roadmap.md)
