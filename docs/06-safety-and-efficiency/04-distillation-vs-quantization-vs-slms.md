# Distillation vs Quantization vs SLMs

**One-line definition:** These are three different ways to get smaller/cheaper inference. They solve related problems with different mechanisms.

## Why it matters

Teams mix these words. Clear definitions prevent bad architecture choices.

## Quick definitions

| Approach | What you do | Main idea |
| --- | --- | --- |
| **SLM** | Choose a model that is small by design | Start small |
| **Distillation** | Train a student to mimic a teacher | Transfer behavior |
| **Quantization** | Store/compute weights with fewer bits | Compress precision |

## Diagram

```mermaid
flowchart TD
  need[Need_cheaper_faster_inference] --> path{Which_lever}
  path -->|Pick_small_model| slm[Use_an_SLM]
  path -->|Teacher_available| distill[Distill_to_student]
  path -->|Model_too_heavy_to_host| quant[Quantize_weights]
```

## How to choose (practical)

1. **Need a simple cheap classifier?** Start with an SLM.
2. **Love a big model’s behavior but need cheaper production?** Distill.
3. **Model is right but too heavy for hardware?** Quantize.
4. **Often combine:** distill to a smaller model, then quantize for deployment.

## Concrete combo example

- Teacher: large cloud model creates high-quality routing labels
- Student SLM: distilled for routing inside your agent
- Quantization: student quantized to run on modest machines beside your app

## What none of these replace

- RAG for private/changing knowledge
- Tools for live actions
- Guardrails for safety

## Common mistakes

- Saying “we quantized” when you actually switched to a different small model
- Expecting quantization alone to teach domain style
- Distilling noisy teacher outputs without filters

## Quick check

Q: Which one changes architecture by picking a smaller model family from the start?  
A: Using an SLM.

## Next

→ [Guardrails for Agents](05-guardrails-for-agents.md)

[Back to roadmap](../00-roadmap.md)
