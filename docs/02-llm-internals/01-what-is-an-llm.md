# What is an LLM?

**One-line definition:** A Large Language Model (LLM) is a deep neural network trained on huge amounts of text to predict the next token, which makes it useful for chat, writing, coding help, and planning.

## Why it matters for agents

In an agent, the LLM is usually the **brain**. It decides what to do next. Tools are the hands. Memory and RAG are the notes it can look at.

## Analogy

An LLM is like a very well-read intern:

- Has seen many examples of writing and problem-solving
- Can draft useful answers quickly
- Does not magically know your private company files
- Can sound confident even when wrong

## Diagram

```mermaid
flowchart LR
  prompt[Prompt_tokens] --> llm[LLM]
  llm --> next[Predicted_next_tokens]
  next --> text[Readable_answer]
```

## Concrete example

Prompt: `The capital of France is`

The model predicts tokens that likely continue as `Paris`.

Chat apps just keep predicting token after token until the answer is complete.

## What an LLM is good at

- Drafting and rewriting text
- Explaining concepts
- Extracting information from text you provide
- Planning steps in language

## What an LLM is *not* by itself

- A live database of your company
- A calculator that is always exact
- A system that can click buttons or call APIs (needs tools)
- A guarantee of truth

## Common mistakes

- Thinking the model “searches the web” by default
- Confusing the chat product UI with the model itself
- Expecting perfect memory of everything it was trained on

## Quick check

Q: What is the core job of an LLM during generation?  
A: Predict the next token (repeatedly) given the current context.

## Next

→ [Tokens](02-tokens.md)

[Back to roadmap](../00-roadmap.md)
