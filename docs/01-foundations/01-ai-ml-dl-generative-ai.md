# AI vs ML vs DL vs Generative AI

**One-line definition:** These four terms describe different layers of the same technology stack, from the big idea (AI) down to models that create new content (Generative AI).

## Why it matters for agents

Agentic AI sits on top of Generative AI. If you mix these words up, every later topic (LLM, RAG, agents) feels confusing.

## Simple picture

```mermaid
flowchart TB
  subgraph AI_circle [AI]
    subgraph ML_circle [ML]
      subgraph DL_circle [DL]
        GenAI[Generative_AI]
      end
    end
  end
```

Inner circle is also part of every outer circle.

- ChatGPT-style models sit in the innermost circle → they are GenAI, DL, ML, and AI
- A neural face-unlock model can be DL/ML/AI without being Generative AI
- Old rule-based chess can be AI without being ML

> Most modern Generative AI systems are built using Deep Learning, which is a subset of Machine Learning, itself a subset of AI. However, generative models do not necessarily have to use deep learning.

| Term | Plain meaning | Everyday example |
| --- | --- | --- |
| **AI** | Machines doing tasks that look intelligent | Spam filter, route planner, chess bot |
| **ML** | AI that learns patterns from data instead of only hand-written rules | “People who bought X also bought Y” |
| **DL** | ML using deep neural networks | Face unlock, speech-to-text |
| **Generative AI** | Models that create new text, images, code, audio | ChatGPT writing an email |

## Concrete example

- A calculator is not ML. It follows fixed rules.
- A spam filter that improves after seeing many emails is **ML**.
- If that filter uses a deep neural network, it is also **DL**.
- If a model writes a new email for you, that is **Generative AI**.

## Common mistakes

- Saying “AI” when you mean “LLM chat app”
- Thinking Generative AI replaced ML (it is one branch of ML/DL)
- Assuming every AI system can take actions (most only predict or generate)

## Quick check

Q: Is every AI system generative?  
A: No. Many systems only classify or predict (spam / not spam). Generative AI creates new content.

## Next

→ [Training vs Inference](02-training-vs-inference.md)

[Back to roadmap](../00-roadmap.md)
