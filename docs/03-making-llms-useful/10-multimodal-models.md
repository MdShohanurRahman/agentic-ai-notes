# Multimodal Models

**One-line definition:** Multimodal models can understand (and sometimes generate) more than one kind of data — for example text + images, or text + audio.

## Why it matters for agents

Real work is not only text. An agent may read a screenshot of an error, a PDF scan, or a product photo, then decide the next action.

## Analogy

A teammate who can read the chat *and* look at the attached picture.

## Diagram

```mermaid
flowchart TD
  text[Text] --> model[Multimodal_model]
  image[Image] --> model
  audio[Audio] --> model
  model --> out[Text_plan_or_answer]
```

## Concrete example

User uploads a screenshot of a checkout error and asks, “Why is payment failing?”

A multimodal model can:

1. Read the error text in the image
2. Combine it with policy/docs via RAG
3. Suggest next troubleshooting steps or call a tool

## Common modalities

| Input | Example use |
| --- | --- |
| Text | Chat, tickets, code |
| Image | Screenshots, diagrams, receipts |
| Audio | Call transcripts / voice commands |
| Video | Frame-level understanding in advanced systems |

## Common mistakes

- Assuming every LLM is multimodal
- Sending giant images when a cropped region is enough
- Trusting OCR-like reading without verification for critical numbers

## Quick check

Q: If a model only accepts text, can it “see” a PNG directly?  
A: No. You need a multimodal model, or a separate step that converts the image into text/features first.

## Next

→ [Reasoning Models and SLMs](11-reasoning-models-and-slms.md)

[Back to roadmap](../00-roadmap.md)
