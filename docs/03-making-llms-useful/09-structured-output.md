# Structured Output

**One-line definition:** Structured output means forcing the model to answer in a strict machine-readable shape (often JSON) that your code can parse reliably.

## Why it matters for agents

Agents and tools need fields, not poetry. Structured output turns LLM text into something your program can trust enough to branch on.

## Analogy

Ask someone to fill a form with fixed boxes, not write a free essay.

## Example

Unstructured:

```text
Sure — I think this is high priority and maybe assign it to billing.
```

Structured:

```json
{
  "priority": "High",
  "team": "Billing",
  "needs_human": false
}
```

## Diagram

```mermaid
flowchart LR
  user[User_request] --> llm[LLM_with_schema]
  llm --> json[Valid_JSON]
  json --> code[Your_application_logic]
```

## Where it shines

- Routing decisions
- Extracting entities (dates, IDs, amounts)
- Planning steps as a list of objects
- Preparing arguments before a tool call

## Design tips

1. Keep schemas small and clear
2. Use enums for fixed choices
3. Validate in code even if the model claims JSON
4. Lower temperature for extraction tasks

## Common mistakes

- Accepting “almost JSON” with trailing commentary
- Huge nested schemas that models frequently break
- No retry/repair when validation fails

## Quick check

Q: Is structured output the same as tool calling?  
A: Related but different. Structured output shapes the answer. Tool calling asks the runtime to execute a function. Agents often use both.

## Next

→ [Multimodal Models](10-multimodal-models.md)

[Back to roadmap](../00-roadmap.md)
