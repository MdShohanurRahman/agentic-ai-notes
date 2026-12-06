# Training vs Inference

**One-line definition:** Training is when a model learns from data. Inference is when the trained model answers a new question.

## Why it matters for agents

Agents call models at **inference** time. Training is expensive and rare for most app builders. Knowing the difference stops you from thinking “I must retrain ChatGPT to use my PDF.”

## Analogy

- **Training** = studying for an exam for months
- **Inference** = sitting the exam and answering one question

## Diagram

```mermaid
flowchart LR
  data[Huge_dataset] --> train[Training]
  train --> model[Trained_model]
  model --> infer[Inference]
  query[New_user_query] --> infer
  infer --> answer[Prediction_or_text]
```

## Concrete example

1. A company trains a language model on books and websites for weeks on many GPUs. That is **training**.
2. You type: “Summarize this meeting note.” The model produces a summary in seconds. That is **inference**.

## What app builders usually do

| Need | Typical approach |
| --- | --- |
| Use a public model | Call API → inference |
| Add private company docs | RAG (retrieve docs, then inference) |
| Change model behavior deeply | Fine-tuning (a form of extra training) |

## Common mistakes

- Calling every API call “training”
- Retraining when prompting or RAG would be enough
- Forgetting that inference still costs money (tokens)

## Quick check

Q: When you chat with an LLM in a browser, are you training it?  
A: No. You are using inference. The model was already trained earlier.

## Next

→ [Neural Networks](03-neural-networks.md)

[Back to roadmap](../00-roadmap.md)
