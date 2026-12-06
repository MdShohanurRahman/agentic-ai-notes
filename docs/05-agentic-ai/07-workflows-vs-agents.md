# Workflows vs Pure Agents

**One-line definition:** In a workflow, your code mostly defines the path. In a pure agent, the LLM decides the next steps in a loop until the task is done.

## Why it matters

This is one of the most useful design distinctions in agentic systems (popularized in industry write-ups such as Anthropic’s “workflows vs agents” framing).

## Diagram

```mermaid
flowchart TD
  subgraph workflow [Workflow]
    w1[Step1] --> w2[Step2] --> w3[Step3]
  end
  subgraph agent [Pure_agent_loop]
    a1[LLM_decides] --> a2[Call_tool]
    a2 --> a3[Observe]
    a3 --> a1
  end
```

## Comparison

| | Workflow | Pure agent |
| --- | --- | --- |
| Control | Developer-defined path | Model-driven path |
| Predictability | Higher | Lower |
| Flexibility | Lower | Higher |
| Best for | Stable business processes | Open-ended goals |

## Concrete examples

**Workflow:** invoice intake always does:

1. extract fields
2. validate schema
3. match vendor
4. create draft payment
5. ask human approval

**Pure agent:** “Clean up this messy repo enough to open a useful PR” — steps depend on what it finds.

## Hybrid reality

Most production systems are hybrids:

- workflow around the outside (auth, logging, approvals)
- agent loop inside specific steps that need flexibility

## Common mistakes

- Using a free agent loop for a strict compliance process
- Hard-coding a brittle workflow where exploration is required
- No timeouts on pure agent loops

## Quick check

Q: Which is more predictable for auditors?  
A: Usually workflows (or workflow wrappers around agents).

## Next

→ [Supervisor Pattern](08-supervisor-pattern.md)

[Back to roadmap](../00-roadmap.md)
