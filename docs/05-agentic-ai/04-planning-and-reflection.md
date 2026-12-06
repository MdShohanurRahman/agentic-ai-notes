# Planning and Reflection

**One-line definition:** Planning breaks a goal into steps before acting. Reflection checks results and updates the plan when something fails or looks wrong.

## Why it matters for agents

Simple loops can thrash. Planning gives direction. Reflection gives course correction.

## Analogy

Cooking a new dish:

- **Plan:** read recipe, list steps, gather ingredients
- **Act:** cook step by step
- **Reflect:** taste; if too salty, adjust next steps

## Diagram

```mermaid
flowchart TD
  goal[Goal] --> plan[Make_plan]
  plan --> act[Execute_next_step]
  act --> reflect{Looks_good}
  reflect -->|Yes| next[Next_step_or_finish]
  reflect -->|No| revise[Revise_plan]
  revise --> act
  next --> act
```

## Planning example

Goal: `Launch a blog post from a rough draft`

Plan:

1. Improve outline
2. Draft sections
3. Fact-check claims with sources
4. Generate title options
5. Format for CMS
6. Submit for human approval

## Reflection example

Step 3 finds a claim with no source.

Reflection:

- Mark claim as unsupported
- Either remove it, or search for a source
- Update the remaining plan

## Practical tips

- Keep plans short and revisable
- Reflect especially after tool errors
- Don’t reflect so much that no work happens
- Store the current plan in context/memory for long tasks

## Common mistakes

- Giant perfect plan that never executes
- No reflection after repeated tool failures
- Reflecting in user-visible text when a private scratchpad is better

## Quick check

Q: Is planning only for multi-agent systems?  
A: No. Even a single agent benefits from plan + reflect.

## Next

→ [Single Agent vs Agentic System](05-single-vs-agentic-system.md)

[Back to roadmap](../00-roadmap.md)
