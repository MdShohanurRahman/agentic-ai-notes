# Embeddings and Vectors

**One-line definition:** An embedding is a list of numbers (a vector) that represents the meaning of text so similar ideas sit close together in space.

## Why it matters for agents

RAG and semantic search depend on embeddings. Agents use them to find the right document chunks before answering or acting.

## Analogy

Place books on a giant shelf by topic, not by title alphabet.

- “Refund policy” sits near “return window”
- “Shipping delay” sits near “courier ETA”
- Distance ≈ how related the meanings are

## Diagram

```mermaid
flowchart LR
  text[Text_chunk] --> embModel[Embedding_model]
  embModel --> vector[Vector_of_numbers]
  vector --> store[Vector_database]
```

## Concrete example

Sentences:

1. `How do I reset my password?`
2. `I forgot my login credentials`
3. `What is the weather in Dhaka?`

1 and 2 should have embeddings close to each other. 3 should be far away.

That is why semantic search can match “credentials” to “password” docs even without the exact keyword.

## Key ideas without heavy math

- **Vector:** ordered list of numbers, e.g. `[0.12, -0.44, ...]`
- **Dimension:** how many numbers (e.g. 384, 768, 1536)
- **Similarity:** often cosine similarity — higher means more related

## Where embeddings show up

| Feature | Role of embeddings |
| --- | --- |
| RAG | Find relevant chunks for a question |
| Duplicate detection | Near-duplicate text clustering |
| Recommendations | Similar items / articles |
| Memory search | Retrieve past notes by meaning |

## Common mistakes

- Using keyword search only and expecting semantic matches
- Embedding huge documents as one vector (too coarse) — chunk first
- Mixing embedding models in one index (different spaces)

## Quick check

Q: Do embeddings generate full chat answers?  
A: No. They represent meaning for search/comparison. A chat model still generates the answer.

## Next

→ [Attention and Transformers](05-attention-and-transformers.md)

[Back to roadmap](../00-roadmap.md)
