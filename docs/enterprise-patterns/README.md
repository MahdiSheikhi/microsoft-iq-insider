# Enterprise Patterns

![Enterprise Patterns hero image](../../assets/images/readme/docs-enterprise-patterns.svg)

## Concept

Enterprise patterns are reusable Microsoft IQ solution designs that combine sources, agents, governance, and business outcomes.

## Why it matters

Patterns accelerate solution design, reduce prototype risk, and help teams reuse proven approaches for common enterprise scenarios.

## Architecture

```mermaid
flowchart TB
    Scenario[Business scenario] --> Pattern[Reusable pattern]
    Pattern --> Sources[Approved sources]
    Pattern --> Agent[Agent runtime]
    Pattern --> Controls[Security and governance]
    Pattern --> Outcome[Measurable outcome]
```

## Components

| Pattern | Description |
| --- | --- |
| Executive briefing agent | Combines Work IQ, Fabric IQ, Foundry IQ, and Web IQ for daily leadership context. |
| Policy-grounded assistant | Uses Foundry IQ to answer questions from controlled policy sources. |
| KPI reasoning agent | Uses Fabric IQ semantic models and ontology to explain performance. |
| Meeting copilot workflow | Uses Work IQ to prepare, summarize, and follow up. |
| Market intelligence agent | Uses Web IQ with enterprise account context. |
| Incident response agent | Combines runbooks, telemetry, Teams context, and status reporting. |

## Use cases

- Executive decision support.
- Field seller preparation.
- IT operations and incident response.
- Policy and compliance assistance.
- Product support and customer success.

## Best practices

- Standardize source inventories and retrieval plans.
- Include approval points for outbound or high-impact actions.
- Reuse evaluation datasets across similar agents.
- Keep diagrams current as sources and tools evolve.

## Labs

Apply these patterns in the [capstone project](../../labs/capstone-project/README.md).

## References

See [references](../../resources/references.md).

## Summary

Enterprise patterns translate Microsoft IQ concepts into repeatable designs that architects and implementation teams can adapt.

## Knowledge check

1. Which IQ pillars are needed for an executive briefing pattern?
2. Why should patterns include approval points?
3. How can one pattern be reused across business units?

## Reference design checklist

- Scenario and success metrics.
- Source inventory.
- Permission model.
- Retrieval plan.
- Evaluation dataset.
- Human approval points.
- Monitoring and operations.

