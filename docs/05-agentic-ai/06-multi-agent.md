# Multi-Agent Collaboration

**One-line definition:** Multi-agent systems split work across specialized agents that communicate or hand off results to achieve one overall goal.

## Why it matters

Specialization can improve quality and safety boundaries — if coordination is designed well.

## Analogy

A small company:

- Researcher gathers facts
- Writer drafts the document
- Reviewer checks quality
- Manager assigns who goes next

## Diagram

```mermaid
flowchart LR
  user[User_goal] --> manager[Coordinator]
  manager --> research[Research_agent]
  manager --> writer[Writer_agent]
  manager --> reviewer[Reviewer_agent]
  research --> manager
  writer --> manager
  reviewer --> manager
  manager --> result[Final_output]
```

## Collaboration styles (simple)

| Style | Idea |
| --- | --- |
| Sequential handoff | A finishes, passes output to B |
| Parallel specialists | A and B work at the same time, then merge |
| Debate / review | One proposes, another critiques |
| Supervisor routing | A boss agent chooses who acts |

## Concrete example

Goal: `Write a competitive brief on Product X`

1. Research agent collects public feature notes
2. Writer agent drafts the brief
3. Reviewer agent flags unsupported claims
4. Writer revises
5. Supervisor returns the final brief

## Benefits

- Narrower prompts per role
- Different tools/permissions per role
- Easier to evaluate each specialty

## Costs

- More tokens and latency
- Harder debugging
- Risk of agents arguing forever without a stop rule

## Common mistakes

- Too many agents with overlapping jobs
- No shared memory/state contract
- No single owner for the final answer

## Quick check

Q: What should you try before multi-agent?  
A: A strong single agent with clear tools and prompts.

## Next

→ [Workflows vs Pure Agents](07-workflows-vs-agents.md)

[Back to roadmap](../00-roadmap.md)
