# Tokens

**One-line definition:** Tokens are the small pieces of text an LLM reads and writes. A token is often a word chunk, not always a full word.

## Why it matters for agents

Pricing, context limits, and latency are measured in tokens. Long agent loops (many thoughts + tool results) burn tokens fast.

## Analogy

If a sentence is a Lego model, tokens are the bricks. The model builds answers brick by brick.

## Concrete example

Text: `I love agentic AI`

Possible tokenization (illustrative):

| Piece | Token-ish unit |
| --- | --- |
| `I` | 1 token |
| ` love` | 1 token |
| ` agent` | 1 token |
| `ic` | 1 token |
| ` AI` | 1 token |

Exact splits depend on the tokenizer. Rough rule of thumb in English: **1 token ≈ 0.75 words**.

## Why not always whole words?

- Handles typos and rare words better
- Shares pieces across related words (`play`, `playing`, `replay`)
- Works across many languages more efficiently

## What tokens affect

| Concern | Why tokens matter |
| --- | --- |
| Cost | APIs bill by input + output tokens |
| Speed | More tokens → usually slower |
| Context window | Window size is in tokens, not pages |
| Agent design | Tool outputs stuffed into context cost tokens |

## Common mistakes

- Counting characters and assuming that equals tokens
- Ignoring that tool results and history also consume tokens
- Sending huge dumps of text when a short summary would do

## Quick check

Q: Does “1000 tokens” mean “1000 words”?  
A: No. In English it is often fewer words than tokens, but it varies.

## Next

→ [Context Window](03-context-window.md)

[Back to roadmap](../00-roadmap.md)
