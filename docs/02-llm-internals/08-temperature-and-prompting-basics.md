# Temperature and Prompting Basics

**One-line definition:** Temperature controls how adventurous the model’s next-token choices are. Prompting is how you ask so the model has a better chance of doing what you want.

## Why it matters for agents

Agents need stable behavior for tools and planning. High temperature can make creative writing nicer and structured actions worse.

## Temperature in plain English

| Temperature | Behavior | Good for |
| --- | --- | --- |
| Low (near 0) | More deterministic, focused | Extraction, JSON, tool choice |
| Medium | Balanced | General chat |
| High | More varied / surprising | Brainstorming, creative drafts |

Analogy: low temperature = careful student; high temperature = playful improvisation.

## Prompting basics

A useful prompt often includes:

1. **Role / goal** — what the model should optimize for
2. **Context** — facts it must use
3. **Constraints** — format, length, what not to do
4. **Input** — the actual user request

### Weak prompt

`Fix this.`

### Stronger prompt

```text
You are a careful code reviewer.
Explain the bug in 3 bullets.
Then propose a minimal fix.
Do not rewrite unrelated code.

Code:
...
```

## Diagram

```mermaid
flowchart TD
  goal[Clear_goal] --> prompt[Prompt]
  context[Relevant_context] --> prompt
  constraints[Constraints_and_format] --> prompt
  prompt --> llm[LLM]
  temp[Temperature_setting] --> llm
  llm --> output[Output]
```

## Concrete agent tip

For “decide which tool to call”, keep temperature low and demand a strict format. Save higher temperature for drafting the final customer-facing message.

## Common mistakes

- Using poetic prompts for tasks that need JSON
- Hiding critical constraints at the end of a giant paste
- Tuning temperature while the real problem is missing context

## Quick check

Q: Should tool-calling agents usually use high temperature?  
A: Usually no. Lower temperature is safer for reliable decisions.

## Next module

→ [Prompting and Few-Shot](../03-making-llms-useful/01-prompting-and-few-shot.md)

[Back to roadmap](../00-roadmap.md)
