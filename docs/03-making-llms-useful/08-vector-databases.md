# Vector Databases

**One-line definition:** A vector database stores embeddings and finds items whose meaning is closest to a query embedding.

## Why it matters for agents

It is the memory shelf for RAG. Agents use it to pull the right knowledge chunks quickly.

## Keyword search vs vector search

| | Keyword search | Vector search |
| --- | --- | --- |
| Matches | Exact/related words | Semantic meaning |
| Query `forgot credentials` | May miss docs titled “password reset” | Likely finds them |
| Strength | Precise terms, IDs, codes | Natural language questions |

Many systems combine both (hybrid search).

## Diagram

```mermaid
flowchart LR
  q[Query_text] --> qv[Query_vector]
  qv --> vdb[Vector_DB_ANN_search]
  vdb --> chunks[Nearest_chunks]
```

ANN means Approximate Nearest Neighbor: fast “close enough” search in high dimensions.

## What is stored

For each chunk, typically:

- embedding vector
- original text
- metadata (source file, section, date, access tags)

Metadata matters for filtering (“only HR docs”, “only 2026 policies”).

## Concrete example

Index 5,000 support articles.  
User asks about invoice VAT.  
Vector DB returns the 5 closest article chunks.  
LLM answers from those chunks.

## Common mistakes

- Rebuilding indexes with a different embedding model without re-embedding everything
- Ignoring metadata filters for multi-tenant apps
- Treating vector DB as a replacement for transactional databases (orders, balances)

## Quick check

Q: Is a vector DB where the LLM “thinks”?  
A: No. It is storage/search for embeddings. The LLM still generates language.

## Next

→ [Structured Output](09-structured-output.md)

[Back to roadmap](../00-roadmap.md)
