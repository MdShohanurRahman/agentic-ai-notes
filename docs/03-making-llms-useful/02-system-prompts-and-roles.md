# System Prompts and Roles

**One-line definition:** A system prompt is durable instruction that sets the model’s role, rules, and style before the user message.

## Why it matters for agents

In agent apps, the system prompt is where you define personality, safety rules, tool policies, and “how to think.” Weak system prompts create chaotic agents.

## Analogy

Employee handbook + job description.

- User message = today’s task
- System prompt = standing rules for every task

## Typical message roles

| Role | Purpose |
| --- | --- |
| System | Long-lived instructions and policies |
| User | The request |
| Assistant | Model replies (and sometimes tool plans) |
| Tool | Results returned from tools (in many frameworks) |

## Concrete example

```text
System:
You are a support agent for ShopLite.
Only answer from provided policy context.
If context is missing, say you do not know.
Never invent order IDs.
Prefer short bullet answers.

User:
Can I return shoes after 40 days?
```

## What belongs in a system prompt

- Role and audience
- Hard constraints (safety, privacy)
- Output style
- Tool-use rules (“call refund tool only after confirming order”)
- Escalation rules (“ask a human for chargebacks”)

## Common mistakes

- Putting all rules only in one user message (easy to forget next turn)
- Writing a novel-length system prompt full of contradictions
- No instruction for uncertainty

## Quick check

Q: Should tool allowlists live only in prose inside the system prompt?  
A: Prose helps, but real enforcement should also be in code/guardrails.

## Next

→ [Chain of Thought](03-chain-of-thought.md)

[Back to roadmap](../00-roadmap.md)
