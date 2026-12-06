# Context Window

**One-line definition:** The context window is the maximum amount of tokens an LLM can consider at once — its working memory for this request.

## Why it matters for agents

Agents keep prompts, history, retrieved docs, and tool outputs in the same window. If you fill it carelessly, quality drops and costs rise.

## Analogy

A desk of limited size.

- You can only keep so many papers visible
- Add too many, and important ones fall on the floor
- The model only “sees” what is currently on the desk

## Diagram

```mermaid
flowchart TD
  system[System_prompt]
  history[Chat_history]
  rag[Retrieved_docs]
  tools[Tool_results]
  user[User_message]
  window[Context_window]
  system --> window
  history --> window
  rag --> window
  tools --> window
  user --> window
  window --> model[LLM]
```

## Concrete example

Model limit: 8,000 tokens.

You send:

- system instructions: 500
- chat history: 3,000
- a long PDF dump: 5,000

Total exceeds the window. The API errors, or older content is truncated. Either way, the agent may lose critical instructions.

## Practical habits

1. Prefer short, high-signal context
2. Summarize long histories
3. Retrieve only relevant RAG chunks (not whole files)
4. Put the most important instructions where your stack preserves them reliably
5. Split big goals into smaller tasks

## Common mistakes

- Pasting an entire codebase into every request
- Assuming “bigger window” means “infinite perfect memory”
- Forgetting tool JSON responses can be huge

## Quick check

Q: Is long-term memory the same as the context window?  
A: No. The context window is per-request working memory. Long-term memory needs storage outside the model (database, files, vector store).

## Next

→ [Embeddings and Vectors](04-embeddings-and-vectors.md)

[Back to roadmap](../00-roadmap.md)
