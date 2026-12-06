# Reasoning Models and SLMs

**One-line definition:** Reasoning models are optimized to work through harder multi-step problems. Small Language Models (SLMs) are compact models that trade some power for speed, cost, and easier local deployment.

## Why it matters for agents

Not every agent step needs a giant frontier model. Smart systems route easy tasks to SLMs and hard planning to stronger reasoning models.

## Reasoning models (intuition)

- Spend more internal effort on difficult questions
- Useful for planning, coding help, multi-constraint problems
- Often slower/costlier per request than a normal chat model

Analogy: a specialist who takes longer but checks the work carefully.

## SLMs (intuition)

- Fewer parameters than large LLMs
- Faster and cheaper
- Good for classification, routing, simple extraction, on-device/privacy use cases

Analogy: a skilled junior for routine tickets; escalate hard cases.

## Diagram

```mermaid
flowchart TD
  task[Incoming_task] --> router{Hard_reasoning_needed}
  router -->|No| slm[SLM_fast_path]
  router -->|Yes| reason[Reasoning_model]
```

## Concrete agent pattern

1. SLM classifies intent: `refund`, `tracking`, `other`
2. Tracking → call shipping API (no heavy reasoning)
3. Complex dispute → reasoning model plans steps + tools

## Common mistakes

- Using the biggest model for every tiny classification
- Expecting an SLM to match a frontier model on deep reasoning
- Ignoring that “reasoning” still needs tools for live facts

## Quick check

Q: Are SLMs useless for agents?  
A: No. They are excellent for cheap, frequent sub-tasks inside an agent system.

## Next

→ [Local Models](12-local-models.md)

[Back to roadmap](../00-roadmap.md)
