# Agentic AI

![Agentic AI hero image](../../assets/images/readme/docs-agentic-ai.svg)

## Concept

Agentic AI systems plan, use tools, retrieve context, evaluate progress, and act over multiple steps. Microsoft IQ supplies the governed context such agents require.

## Why it matters

An agent without context is a fluent guesser. An agent with uncontrolled tools is a risk. Agentic AI needs both intelligence and boundaries.

## Architecture

```mermaid
flowchart LR
    Intent --> Plan --> Retrieve --> Reason --> ToolCall --> Observe --> Evaluate --> Respond
    Retrieve --> IQ[Microsoft IQ]
    Evaluate --> Guardrails[Safety and policy]
```

## Components

- Planner.
- Context retriever.
- Tool broker.
- Memory manager.
- Evaluator.
- Policy engine.
- Human approval workflow.

## Use cases

- Multi-step research.
- Workflow automation.
- Case management.
- Business analysis.
- Developer assistance.

## Best practices

- Give agents narrow missions and explicit tool contracts.
- Use retrieval plans rather than dumping all context into the prompt.
- Evaluate each high-impact action.
- Keep humans in the loop for irreversible decisions.

## Labs

Complete all pillar labs, then the [capstone project](../../labs/capstone-project/README.md).

## References

See [resources/references.md](../../resources/references.md).

## Summary

Microsoft IQ makes agentic AI enterprise-ready by supplying relevant context under governance.

## Knowledge check

1. What is the difference between a chatbot and an agent?
2. Why do tools need contracts?
3. What should be evaluated before an agent acts?

