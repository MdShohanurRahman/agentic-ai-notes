# Chain of Thought (CoT)

**One-line definition:** Chain of Thought means asking the model to reason step by step before giving the final answer.

## Why it matters for agents

Agents already “think” in loops. CoT-style reasoning helps with multi-step goals, math-ish logic, and planning — but can also leak private reasoning if you expose it carelessly.

## Analogy

Show your work on a math test instead of only writing the final number.

## Direct answer vs CoT

**Direct:**

- Q: A shop has 3 boxes with 12 pens each. How many pens?
- A: `36`

**With CoT:**

- Step 1: 3 boxes
- Step 2: each has 12 pens
- Step 3: 3 × 12 = 36
- Final: `36`

## Diagram

```mermaid
flowchart LR
  q[Question] --> steps[Intermediate_steps]
  steps --> final[Final_answer]
```

## When CoT helps

- Multi-step reasoning
- Debugging plans
- Comparing options before acting

## When to be careful

- User-facing apps where hidden reasoning should stay hidden
- Tasks that need tools/facts more than verbal reasoning
- Latency/cost: more tokens out = slower/costlier

## Agent connection

In agent loops, “Thought” is often a form of CoT. The difference is that agents may also **Act** with tools and **Observe** results, not only talk through steps.

## Common mistakes

- Forcing long CoT for simple extraction tasks
- Trusting wrong steps because they look logical
- Exposing internal scratchpads that contain sensitive data

## Quick check

Q: Does CoT guarantee correctness?  
A: No. It often improves hard reasoning, but steps can still be wrong.

## Next

→ [Context Engineering](04-context-engineering.md)

[Back to roadmap](../00-roadmap.md)
