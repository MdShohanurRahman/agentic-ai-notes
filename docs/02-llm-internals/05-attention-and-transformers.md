# Attention and Transformers

**One-line definition:** Attention lets a model decide which tokens matter most for understanding the current token. Transformers stack attention and feed-forward layers to build modern LLMs.

## Why it matters for agents

Transformers are the architecture behind almost every LLM an agent uses. Attention is why models can connect “it” to the right noun many words earlier.

## Analogy

Reading a paragraph with a highlighter.

When you see the word `bank`, attention helps you look back at nearby clues:

- river → river bank
- money → financial bank

## Diagram (high level)

```mermaid
flowchart TD
  tokens[Input_tokens] --> att[Attention_block]
  att --> ff[Feed_forward_block]
  ff --> next[Next_transformer_layer]
  next --> out[Richer_token_meanings]
```

A transformer layer roughly does:

1. **Attention:** “What else in this text should I look at?”
2. **Feed-forward:** “Update my understanding with that information.”

Stack many layers → deep contextual understanding.

## Concrete example

Sentence: `The trophy did not fit in the suitcase because it was too big.`

What is `it`? Attention patterns help the model link `it` to `trophy` (not suitcase), based on learned language patterns.

## Why transformers beat older sequence models for LLMs

- Can relate distant tokens more effectively
- Parallelize training better than classic RNNs
- Scale to very large models and datasets

## What you can skip for now

- Writing attention formulas by hand
- Multi-head math details
- Positional encoding proofs

Keep the intuition: **attention = learned focus**.

## Common mistakes

- Thinking transformers “browse the internet” during attention
- Confusing attention with human consciousness
- Assuming one layer is enough for complex reasoning (depth helps)

## Quick check

Q: What problem does attention mainly solve in language models?  
A: Helping each token gather the most relevant information from other tokens in the context.

## Next

→ [Open vs Closed Models](06-open-vs-closed-models.md)

[Back to roadmap](../00-roadmap.md)
