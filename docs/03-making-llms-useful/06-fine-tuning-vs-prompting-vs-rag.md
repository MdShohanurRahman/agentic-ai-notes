# Fine-Tuning vs Prompting vs RAG

**One-line definition:** These are three ways to improve LLM behavior. Prompting steers with words, RAG steers with retrieved facts, fine-tuning steers by changing weights.

## Why it matters for agents

Picking the wrong lever wastes weeks. Agents usually combine them: prompts for policy, RAG for knowledge, tools for live actions, fine-tuning only when needed.

## Decision triangle

```mermaid
flowchart TD
  need{What_do_you_need}
  need -->|Better_instructions_style| prompt[Prompting_few_shot]
  need -->|Private_or_fresh_knowledge| rag[RAG]
  need -->|Stable_specialized_behavior| ft[Fine_tuning]
```

## Side-by-side

| Approach | Changes model weights? | Best for | Cost profile |
| --- | --- | --- | --- |
| Prompting | No | Instructions, format, light style | Lowest to start |
| RAG | No | Docs/knowledge grounding | Medium (index + retrieval) |
| Fine-tuning | Yes | Persistent style/task specialization | Higher setup cost |

## Concrete examples

1. “Answer as a polite banking assistant in bullets” → **prompting**
2. “Use our internal leave policy PDF” → **RAG**
3. “Always emit our exact 12-field claim JSON with company tone” after prompts fail → consider **fine-tuning**

## Recommended default order

1. Prompting + good context engineering
2. Add RAG for private/fresh knowledge
3. Add tools for actions and live data
4. Fine-tune only if quality/latency/cost still demand it

## Common mistakes

- Fine-tuning to inject a wiki that changes monthly
- RAG with terrible chunking, then blaming the model
- Giant prompts that should be retrieval instead

## Quick check

Q: Can you use all three together?  
A: Yes. Many production systems do.

## Next

→ [RAG Pipeline and Chunking](07-rag-pipeline-and-chunking.md)

[Back to roadmap](../00-roadmap.md)
