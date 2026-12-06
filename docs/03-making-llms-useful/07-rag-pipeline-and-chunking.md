# RAG Pipeline and Chunking

**One-line definition:** RAG (Retrieval-Augmented Generation) finds relevant document pieces first, then asks the LLM to answer using those pieces. Chunking splits documents into searchable pieces.

## Why it matters for agents

Agents often need private knowledge (policies, manuals, tickets). RAG gives that without retraining the model.

## Pipeline overview

```mermaid
flowchart TD
  docs[Source_documents] --> chunk[Chunking]
  chunk --> embed[Create_embeddings]
  embed --> store[Vector_store]
  question[User_question] --> qEmbed[Embed_question]
  qEmbed --> retrieve[Retrieve_top_chunks]
  store --> retrieve
  retrieve --> prompt[Build_prompt_with_chunks]
  prompt --> llm[LLM_generates_answer]
```

Two phases:

1. **Ingestion (offline):** documents → chunks → embeddings → vector store
2. **Query (online):** question → retrieve chunks → generate answer

## Why chunking matters

If each chunk is too big, search is vague.  
If each chunk is too small, meaning breaks.

| Chunking idea | Plain meaning |
| --- | --- |
| Size | Rough token/character target per chunk |
| Overlap | Repeat a little text between chunks so sentences are not cut awkwardly |
| Structure-aware splits | Prefer headings/paragraphs over blind cuts |

## Concrete example

Company handbook has a “Returns” chapter.

User asks: `Can I return shoes after 40 days?`

RAG retrieves the returns section chunks (not the shipping chapter), then the LLM answers from that evidence.

## Good answer behavior

- Use retrieved context
- Cite or quote key lines when possible
- Say “not found in docs” when retrieval is empty/weak

## Common mistakes

- One embedding for an entire 100-page PDF
- No overlap, so answers split across chunk boundaries
- Retrieving top-1 only when top-3/5 are needed
- Stuffing irrelevant chunks into the prompt

## Quick check

Q: Does RAG train the LLM on your PDFs?  
A: No. It retrieves text at query time and places it into context.

## Next

→ [Vector Databases](08-vector-databases.md)

[Back to roadmap](../00-roadmap.md)
