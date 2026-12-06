# NLP Evolution → Why LLMs Won

**One-line definition:** Natural Language Processing (NLP) is how computers work with human language. It evolved from hand-built rules to statistical models to transformers / LLMs.

## Why it matters for agents

Agents talk and act in natural language. Understanding this short history explains why today’s agent stack starts with LLMs, not old rule engines.

## Short timeline

```mermaid
flowchart LR
  rules[Rules_and_dictionaries] --> stats[Statistical_NLP]
  stats --> rnn[RNNs_and_seq_models]
  rnn --> transformers[Transformers]
  transformers --> llms[Large_Language_Models]
```

| Era | Idea | Limitation |
| --- | --- | --- |
| Rules | If word = X then do Y | Brittle, hard to scale |
| Statistical NLP | Count word patterns | Weak at long context / nuance |
| RNNs | Read text in sequence | Slow, forgets long-range info |
| Transformers | Attention over many tokens at once | Needs lots of compute |
| LLMs | Huge transformers + self-supervised training | Cost, hallucination, needs tools for actions |

## Concrete example

Old chatbot:

- If user says “refund”, reply with a fixed script

LLM-era assistant:

- Reads a messy support email
- Understands intent even with typos
- Can draft a reply, and (with tools) look up the order status

## Why transformers / LLMs won for language agents

1. They handle long context better than older sequence models
2. One model can do many tasks (summarize, translate, extract, plan)
3. They connect cleanly to tools, RAG, and multi-step agent loops

## Common mistakes

- Thinking NLP started with ChatGPT
- Assuming older methods are useless (rules still help for strict validation)
- Believing an LLM alone is a full product (agents usually need tools + data + guardrails)

## Quick check

Q: What was the big jump after RNNs?  
A: Transformers with attention, which scale better and capture relationships across longer text.

## Next module

→ [What is an LLM](../02-llm-internals/01-what-is-an-llm.md)

[Back to roadmap](../00-roadmap.md)
