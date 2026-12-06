# Context Engineering

**One-line definition:** Context engineering is the craft of choosing, shaping, and placing the right information in the model’s context window.

## Why it matters for agents

Modern agent quality is often less about a magical prompt sentence and more about what you feed the model: policies, retrieved chunks, memory, tool results, and compact state.

## Analogy

Packing a small suitcase for a trip.

- Pack only what you need
- Put passport where you can find it
- Don’t dump your whole closet

## What goes into context

```mermaid
flowchart TD
  sys[System_rules]
  mem[Useful_memory]
  rag[Retrieved_chunks]
  tools[Tool_outputs]
  state[Task_state]
  user[User_goal]
  ctx[Engineered_context]
  sys --> ctx
  mem --> ctx
  rag --> ctx
  tools --> ctx
  state --> ctx
  user --> ctx
```

## Practical rules

1. **Relevance over volume** — one right paragraph beats ten random pages
2. **Freshness** — prefer live tool data for changing facts
3. **Compression** — summarize old turns; keep decisions and constraints
4. **Structure** — labels/sections help models find what matters
5. **Budget** — always design for a token budget

## Concrete example

Bad: paste 80 pages of handbook for every question.  
Better: retrieve the 3 refund sections that match “shoes return after 40 days,” plus the user’s order status from an API.

## Common mistakes

- Confusing “more context” with “better answers”
- Losing system rules when history grows
- Letting noisy tool logs dominate the window

## Quick check

Q: Is context engineering only prompt wording?  
A: No. It includes retrieval, memory selection, summarization, and tool-result shaping.

## Next

→ [Fine-Tuning](05-fine-tuning.md)

[Back to roadmap](../00-roadmap.md)
