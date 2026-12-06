# Self-Supervised Learning

**One-line definition:** Self-supervised learning lets a model create its own training labels from raw data, so it can learn from huge unlabeled datasets.

## Why it matters for agents

Modern LLMs became powerful because they can train on the internet-scale text without humans labeling every sentence. That is why agents today can understand language so well.

## Analogy

A student covers one word in a sentence with a finger, then tries to guess the hidden word. The book itself provides the answer. No teacher graded every line in advance.

## Supervised vs self-supervised

| Style | Who makes labels? | Example |
| --- | --- | --- |
| Supervised | Humans | “This email is spam / not spam” |
| Self-supervised | The data itself | Hide a word, predict the missing word |

## Diagram

```mermaid
flowchart LR
  raw[Raw_text] --> hide[Hide_some_tokens]
  hide --> predict[Model_predicts_them]
  predict --> learn[Model_learns_patterns]
```

## Concrete example

Sentence: `The cat sat on the mat.`

Training task: hide `mat` → model sees `The cat sat on the ___` → tries to predict `mat`.

Do this billions of times across many texts, and the model learns grammar, facts, and style patterns.

## Why this unlocked LLMs

- Labeling the whole internet by hand is impossible
- Self-supervision turns unlabeled text into training fuel
- Same idea appears in images (mask patches) and other modalities

## Common mistakes

- Thinking “self-supervised” means “no training”
- Confusing it with reinforcement learning from human feedback (RLHF), which is a later alignment step
- Assuming the model “understands” like a human; it learns statistical patterns

## Quick check

Q: Why can LLMs train on Wikipedia-scale text?  
A: Because self-supervision creates targets from the text itself (predict missing or next tokens).

## Next

→ [NLP Evolution](05-nlp-evolution.md)

[Back to roadmap](../00-roadmap.md)
