# Quantization

**One-line definition:** Quantization reduces the numeric precision of model weights (for example 16-bit → 4-bit) so the model uses less memory and often runs faster, with some quality tradeoff.

## Why it matters for agents

Local and cost-sensitive agent deployments often depend on quantized models so they fit on available GPUs/CPUs.

## Analogy

Saving a high-resolution photo as a smaller compressed image.

- Much lighter to store and send
- Usually still recognizable
- Some fine detail may be lost

## Diagram

```mermaid
flowchart LR
  full[Full_precision_weights] --> quant[Quantization]
  quant --> small[Smaller_memory_footprint]
  small --> runtime[Runs_on_smaller_hardware]
```

## Plain-English precision idea

| Precision | Intuition |
| --- | --- |
| FP16 / BF16 | Common high-quality serving precision |
| INT8 | Smaller, often strong quality |
| INT4 / similar | Much smaller; quality depends on method/model |

Exact formats vary by tooling. Keep the idea: **fewer bits per weight ≈ smaller model footprint**.

## Concrete example

A 70B model may be too large for your laptop in full precision. A quantized version might fit and still be useful for coding help or drafting, especially for non-critical tasks.

## Benefits

- Lower memory use
- Better chance of local runtime
- Often better throughput on constrained hardware

## Tradeoffs

- Possible accuracy drop
- Some ops/tooling complexity
- Not a substitute for good prompting/RAG/tools

## Common mistakes

- Assuming all 4-bit models are equal
- Skipping evals after quantization
- Confusing quantization with distillation or with “a different architecture”

## Quick check

Q: If you only quantize, did you train a new smaller architecture?  
A: Not necessarily. You often keep the same architecture with compressed weights.

## Next

→ [Distillation vs Quantization vs SLMs](04-distillation-vs-quantization-vs-slms.md)

[Back to roadmap](../00-roadmap.md)
