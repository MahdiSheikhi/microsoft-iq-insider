# Architecture Patterns

![Architecture Patterns hero image](../../assets/images/readme/docs-architecture-patterns.svg)

## Concept

Architecture patterns describe repeatable ways to combine IQ pillars, source systems, agent runtimes, and governance controls.

## Why it matters

Patterns help teams move from isolated demos to reliable systems with consistent security, evaluation, and operational practices.

## Architecture

```mermaid
flowchart LR
    UserIntent --> PatternSelection --> ContextRouter --> IQPillars --> AgentRuntime --> GovernedOutcome
```

## Components

1. Single-pillar assistant: start with one context pillar for a focused use case.
2. Multi-pillar briefing: combine work, business, knowledge, and web context.
3. Semantic-first analytics agent: route metric questions to Fabric semantic models.
4. Agentic retrieval: let the retrieval planner iterate across sources.
5. Human-approved action agent: require confirmation for external or irreversible actions.

## Use cases

- Agent architecture reviews.
- Solution accelerators.
- Platform standards.
- Training workshops.

## Best practices

- Prefer source-specific retrieval over one giant context index.
- Route business metrics to semantic models.
- Treat web grounding as a separate trust boundary.
- Design approval gates before building actions.

## Labs

Use these patterns in the [capstone project](../../labs/capstone-project/README.md).

## References

See [references](../../resources/references.md).

## Summary

Architecture patterns give Microsoft IQ teams reusable blueprints for common agent designs.

## Knowledge check

1. When is a single-pillar assistant enough?
2. Why does semantic-first analytics improve correctness?
3. What makes human-approved action agents safer?

## Example: multi-pillar briefing

```mermaid
flowchart LR
    Prompt --> Router
    Router --> WorkIQ
    Router --> FabricIQ
    Router --> FoundryIQ
    Router --> WebIQ
    WorkIQ --> Brief
    FabricIQ --> Brief
    FoundryIQ --> Brief
    WebIQ --> Brief
```

