# Thought–Action–Observation Loop

**One-line definition:** Many agents work in a cycle: think about the next step, take an action (often a tool call), observe the result, then repeat.

## Why it matters

This loop is the heartbeat of practical agents (often called a ReAct-style pattern). If you understand the cycle, agent logs suddenly make sense.

## Diagram

```mermaid
flowchart LR
  thought[Thought] --> action[Action]
  action --> observe[Observation]
  observe --> thought
```

| Step | Meaning | Example |
| --- | --- | --- |
| Thought | Reason about state and next need | “I need order status before deciding refund.” |
| Action | Call a tool / take a step | `getOrder("A100")` |
| Observation | Read the tool result | `delivered 10 days ago` |

## Concrete mini-trace

Goal: `Can this customer get a refund?`

1. **Thought:** Check order delivery date and refund policy.
2. **Action:** `getOrder("A100")`
3. **Observation:** Delivered 10 days ago.
4. **Thought:** Policy allows 30 days → refund eligible.
5. **Action:** `createRefund("A100")`
6. **Observation:** Refund queued.
7. **Thought:** Done. Reply to user.

## Why observation matters

Without observation, the agent is just daydreaming plans. Tool results ground the next thought in reality.

## Common mistakes

- Acting without thinking (random tool spam)
- Thinking forever without acting
- Ignoring failed observations and pretending success

## Quick check

Q: Where do hallucinations hurt most in this loop?  
A: When the agent skips tools and “observes” invented facts in its own thoughts.

## Next

→ [Planning and Reflection](04-planning-and-reflection.md)

[Back to roadmap](../00-roadmap.md)
