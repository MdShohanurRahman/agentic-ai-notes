# Prompting and Few-Shot

**One-line definition:** Prompting is how you instruct an LLM. Few-shot prompting means you include a few examples in the prompt so the model copies the pattern.

## Why it matters for agents

Before fine-tuning or complex architecture, better prompts often fix quality. Agents especially need clear examples of desired tool use and answer style.

## Zero-shot vs few-shot

| Style | Meaning | Example |
| --- | --- | --- |
| Zero-shot | Only instructions, no examples | “Classify sentiment as positive/negative.” |
| Few-shot | Instructions + sample input/output pairs | Show 2–5 labeled examples, then the real input |

## Analogy

Teaching a junior:

- Zero-shot: “Write tickets like our team does.”
- Few-shot: show three good tickets, then ask for the fourth.

## Concrete example

```text
Classify the ticket priority as Low, Medium, or High.

Examples:
Input: "Button color looks slightly off"
Output: Low

Input: "Checkout fails for all users"
Output: High

Input: "Export is slow for large reports"
Output: Medium

Now classify:
Input: "Login is broken on mobile for paying customers"
Output:
```

## Tips that usually help

1. Be specific about format
2. Give boundaries (“if unknown, say unknown”)
3. Use realistic examples, not toy ones
4. Keep examples consistent with each other
5. Prefer fewer excellent examples over many messy ones

## Common mistakes

- Contradictory examples
- Examples that don’t match the final schema
- Hiding the real task under too much prose

## Quick check

Q: Is few-shot the same as fine-tuning?  
A: No. Few-shot only lives in the prompt for that request. Fine-tuning changes model weights.

## Next

→ [System Prompts and Roles](02-system-prompts-and-roles.md)

[Back to roadmap](../00-roadmap.md)
