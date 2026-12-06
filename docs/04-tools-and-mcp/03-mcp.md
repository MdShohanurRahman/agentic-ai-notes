# MCP (Model Context Protocol)

**One-line definition:** MCP is a standard way for AI apps to connect to external tools and data sources through a shared client/server protocol.

## Why it matters for agents

Without a standard, every tool integration is custom glue. MCP aims to make “connect my agent to GitHub / files / tickets” more reusable and consistent.

## Analogy

USB for AI tools.

- Before USB: every device had a weird cable
- With USB: one pattern, many devices
- MCP: one pattern, many tool servers

## Diagram

```mermaid
flowchart LR
  host[AI_Host_App] --> client[MCP_Client]
  client --> server1[MCP_Server_GitHub]
  client --> server2[MCP_Server_Filesystem]
  client --> server3[MCP_Server_Jira]
```

## Roles (plain English)

| Piece | Job |
| --- | --- |
| Host | The AI application the user talks to |
| Client | Speaks MCP on behalf of the host |
| Server | Exposes tools/resources (files, APIs, apps) |

## Concrete example

An engineering agent uses MCP servers to:

- read repo files
- create a GitHub PR
- update a Jira ticket
- notify Slack

The LLM still decides *when* to call tools. MCP standardizes *how* those tools are exposed.

## MCP vs plain tool calling

- **Tool calling:** the general capability (“call a function”)
- **MCP:** a protocol/ecosystem for packaging and connecting many tools consistently

## Common mistakes

- Thinking MCP replaces the need for permissions and guardrails
- Assuming any MCP server is safe to expose to a powerful agent
- Confusing MCP with RAG (related goal of giving context, different mechanism)

## Quick check

Q: Is MCP itself the agent brain?  
A: No. The LLM is still the brain. MCP helps the brain reach tools and resources.

## Next

→ [Why Tools Matter](04-why-tools-matter.md)

[Back to roadmap](../00-roadmap.md)
