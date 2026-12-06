# Hallucinations

**One-line definition:** A hallucination is when an LLM produces fluent text that is false, invented, or unsupported.

## Why it matters for agents

Agents that take actions (send email, create tickets, run commands) can turn a wrong guess into a real-world mistake. Hallucination risk is why we add RAG, tools, and guardrails.

## Analogy

A confident storyteller who fills gaps with invented details so the story still sounds complete.

## Diagram

```mermaid
flowchart LR
  q[User_question] --> llm[LLM]
  llm --> fluent[Fluent_answer]
  fluent --> maybeTrue[May_be_true]
  fluent --> maybeFalse[May_be_false_hallucination]
```

## Concrete example

User: `What is the refund window for Order #99881?`

LLM with no tools/docs: invents `30 days` because that is a common pattern.

Correct design: agent calls order API or retrieves policy docs, then answers from evidence.

## Why hallucinations happen

- Models predict likely text, not guaranteed truth
- Training data may be incomplete or outdated
- The prompt asks for specifics the context does not contain
- Pressure to always answer (instead of saying “I don’t know”)

## How teams reduce them

| Technique | How it helps |
| --- | --- |
| RAG | Ground answers in retrieved documents |
| Tools / APIs | Fetch live facts instead of guessing |
| Structured output | Force clear fields; easier to validate |
| Guardrails | Block unsupported claims or risky actions |
| Ask for citations | Make the model show sources from context |

## Common mistakes

- Trusting confident tone as accuracy
- Letting agents act without verifying tool results
- No fallback when retrieval finds nothing

## Quick check

Q: Does a bigger model completely remove hallucinations?  
A: No. Better models help, but grounding (RAG/tools) and checks still matter.

## Next

→ [Temperature and Prompting Basics](08-temperature-and-prompting-basics.md)

[Back to roadmap](../00-roadmap.md)
