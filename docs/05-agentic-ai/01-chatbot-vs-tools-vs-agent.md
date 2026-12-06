# Chatbot vs Tool-Using App vs Agent

**One-line definition:** A chatbot replies with text. A tool-using app can call functions when needed. An agent pursues a goal through a loop of reasoning and actions until done (or stopped).

## Why it matters

People call everything an “AI agent.” This ladder keeps the terms honest.

## Capability ladder

```mermaid
flowchart TD
  c[Chatbot]
  t[Tool_using_LLM_app]
  a[AI_Agent]
  c -->|can_call_tools| t
  t -->|goal_plus_loop_autonomy| a
```

| Level | Can generate text? | Can call tools? | Pursues multi-step goals autonomously? |
| --- | --- | --- | --- |
| Chatbot | Yes | No | No |
| Tool-using app | Yes | Yes | Limited / mostly one-shot |
| Agent | Yes | Yes | Yes, in a loop |

## Concrete examples

1. **Chatbot:** “Explain what a pull request is.”
2. **Tool-using app:** “What’s the weather in Dhaka?” → calls weather API once → answers.
3. **Agent:** “Prepare onboarding for a new hire” → creates accounts, drafts email, opens checklist tickets, verifies each step, retries on failure.

## Common mistakes

- Calling a single tool call an “agentic system”
- Assuming multi-agent is required to use the word agentic
- Skipping guardrails because “it’s just a demo chatbot” after adding write-tools

## Quick check

Q: Does using one API call make something an agent?  
A: Not by itself. Agents are about goal-directed looping autonomy, not a single tool call.

## Next

→ [What is an AI Agent](02-what-is-an-ai-agent.md)

[Back to roadmap](../00-roadmap.md)
