# Chat Memory

**One-line definition:** Chat memory stores previous messages so the model can continue a conversation instead of treating every request as brand new.

## Why it matters for agents

Agents need continuity: what the user asked, what tools already returned, what decisions were made. Memory is how that continuity enters the context window.

## Analogy

Talking to someone who remembers the last few minutes of conversation — not necessarily your whole life story.

## Diagram

```mermaid
flowchart LR
  u1[User_msg_1] --> m[Memory_store]
  a1[Assistant_msg_1] --> m
  u2[User_msg_2] --> m
  m --> ctx[Messages_sent_to_LLM]
```

## Common memory window pattern

Keep only the last *N* messages (message window):

- Prevents infinite context growth
- Older details may fall out unless summarized

## Concrete example

Without memory:

- User: “My order is A100.”
- User later: “Cancel it.”
- Model: “Cancel what?”

With memory:

- Model still knows order `A100` from earlier turns.

## Memory vs long-term storage

| Type | Lives where? | Typical use |
| --- | --- | --- |
| Chat / short-term memory | Recent message list | Current conversation |
| Long-term memory | DB / vector store / files | Preferences, past tickets, knowledge |

## Common mistakes

- Saving everything forever with no summarization strategy
- Putting secrets into memory logs carelessly
- Assuming memory equals infinite perfect recall

## Quick check

Q: If memory is full, what usually happens?  
A: Older messages are dropped or summarized so new ones can fit.

## Next

→ [Tool Calling](02-tool-calling.md)

[Back to roadmap](../00-roadmap.md)
