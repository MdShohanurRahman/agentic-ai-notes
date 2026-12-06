# Tool Calling (Function Calling)

**One-line definition:** Tool calling lets an LLM request that your application run a specific function (with arguments), then continue using the function result.

## Why it matters for agents

This is the jump from “talks well” to “can do work.” Looking up orders, creating tickets, querying databases — all start here.

## Analogy

A manager (LLM) does not personally check inventory. They ask a staff member (your function) and then decide based on the report.

## Diagram

```mermaid
flowchart TD
  user[User_goal] --> llm[LLM]
  llm -->|tool_request| app[Your_app_runs_function]
  app -->|tool_result| llm
  llm --> answer[Final_answer_or_next_tool]
```

## Concrete example

User: `Where is order A100?`

1. LLM decides to call `getOrderStatus("A100")`
2. Your code hits the orders API → `Shipped, arrives Friday`
3. LLM replies: “Order A100 has shipped and should arrive Friday.”

## What the model chooses

- Whether a tool is needed
- Which tool
- What arguments to pass

Your code must still:

- Validate arguments
- Enforce permissions
- Execute safely
- Return concise results

## Common mistakes

- Letting the model invent tool names that do not exist
- Returning giant raw payloads that flood the context
- No auth checks around dangerous tools

## Quick check

Q: Does the LLM execute the database query itself?  
A: Usually no. It requests a tool call; your runtime executes it.

## Next

→ [MCP](03-mcp.md)

[Back to roadmap](../00-roadmap.md)
