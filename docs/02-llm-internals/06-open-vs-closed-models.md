# Open vs Closed Models

**One-line definition:** Closed models are accessed mainly through a vendor API. Open models can be downloaded and run (with licenses) on your own machines or cloud.

## Why it matters for agents

Your agent’s brain may be GPT-class (closed) or Llama-class (open). The choice affects cost, privacy, control, and ops work.

## Comparison

| | Closed models | Open models |
| --- | --- | --- |
| Access | API from provider | Weights you can host |
| Examples | GPT, Claude (API products) | Llama, Mistral, Qwen (families) |
| Strength | Easy, strong quality, managed infra | Control, privacy options, local use |
| Tradeoff | Data leaves your app to vendor | You handle GPUs, updates, scaling |

## Diagram

```mermaid
flowchart TD
  app[Your_agent_app]
  app -->|API_call| closed[Closed_model_API]
  app -->|Local_or_self_hosted| open[Open_model_runtime]
```

## Concrete example

- Startup prototype: call a closed API, ship fast
- Hospital internal assistant: prefer open/self-hosted for stricter data control
- Hybrid: closed model for hard reasoning, small open model for cheap classification

## Common mistakes

- Assuming “open” always means “free forever” (infra still costs)
- Assuming closed models cannot be used with private RAG (they can, carefully)
- Ignoring license terms of open weights

## Quick check

Q: If you use Ollama on your laptop, are you closer to open or closed?  
A: Open-model style: the model runs in your environment.

## Next

→ [Hallucinations](07-hallucinations.md)

[Back to roadmap](../00-roadmap.md)
