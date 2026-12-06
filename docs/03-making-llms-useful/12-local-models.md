# Local Models (Ollama Idea)

**One-line definition:** Local models run on your machine or private servers instead of a vendor cloud API. Tools like Ollama make that workflow easier.

## Why it matters for agents

Local models help with privacy, offline demos, cost control, and experimenting without sending every prompt to an external API.

## Analogy

Cooking at home vs ordering delivery.

- Home (local): more control, you manage ingredients/equipment
- Delivery (API): convenient, someone else runs the kitchen

## Diagram

```mermaid
flowchart LR
  app[Your_agent_app] --> local[Local_model_runtime]
  local --> gpu[Your_CPU_or_GPU]
```

## Pros and cons

| Pros | Cons |
| --- | --- |
| Data can stay private | Hardware limits quality/speed |
| No per-token API bill (still electricity/hardware) | You manage updates and ops |
| Great for learning and prototypes | Top frontier quality may still be cloud-only |

## Concrete example

You install a local runtime, pull a 7B–8B instruct model, and point your app at `localhost`. Your agent still uses the same ideas: prompts, tools, RAG — only the model hosting changed.

## Links to later topics

- [Quantization](../06-safety-and-efficiency/03-quantization.md) helps big models fit on smaller machines
- [SLMs](11-reasoning-models-and-slms.md) are common local choices
- [Open vs Closed Models](../02-llm-internals/06-open-vs-closed-models.md)

## Common mistakes

- Expecting a laptop SLM to match the best cloud model on every task
- Forgetting backups, model versioning, and evals for local deploys
- Assuming “local” automatically means “secure” (device security still matters)

## Quick check

Q: Does running locally remove the need for RAG?  
A: No. Local models still lack your private docs unless you provide them.

## Next module

→ [Chat Memory](../04-tools-and-mcp/01-chat-memory.md)

[Back to roadmap](../00-roadmap.md)
