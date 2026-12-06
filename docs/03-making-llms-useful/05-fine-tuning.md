# Fine-Tuning

**One-line definition:** Fine-tuning continues training a pretrained model on your examples so it better matches a style, format, or domain behavior.

## Why it matters for agents

Most agent projects should try prompting + RAG + tools first. Fine-tuning helps when you need consistent specialized behavior that prompts cannot reliably lock in.

## Analogy

A general doctor (base model) takes an extra cardiology course (fine-tuning) to get better at heart cases.

## What fine-tuning changes

- Model weights (parameters)
- Typical style and format habits
- Domain phrasing and task patterns

What it does **not** magically give you:

- Always-up-to-date private facts (use RAG/tools for that)
- Perfect truthfulness
- Free compute (training and serving still cost)

## Concrete example

You want every support reply in a strict company tone and JSON ticket schema. After many carefully labeled examples, a fine-tuned model emits that style more reliably than prompting alone.

## When fine-tuning is a good fit

| Good fit | Poor fit |
| --- | --- |
| Stable style/format requirements | Facts that change every day |
| Specialized jargon generation | “Just answer from this PDF today” |
| High-volume repeated task patterns | One-off prototypes |

## Common mistakes

- Fine-tuning to “add documents” instead of using RAG
- Training on low-quality or inconsistent examples
- Skipping evaluation after fine-tuning

## Quick check

Q: If your product catalog changes weekly, should fine-tuning be the main knowledge strategy?  
A: No. Prefer RAG or database/tool lookups for changing facts.

## Next

→ [Fine-Tuning vs Prompting vs RAG](06-fine-tuning-vs-prompting-vs-rag.md)

[Back to roadmap](../00-roadmap.md)
