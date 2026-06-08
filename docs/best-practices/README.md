# Best Practices

![Best Practices hero image](../../assets/images/readme/docs-best-practices.svg)

## Concept

Best practices codify safe retrieval, semantic grounding, agent design, governance, and learning design.

## Why it matters

They improve reliability, explainability, compliance, and adoption by giving teams consistent engineering standards.

## Architecture

```mermaid
flowchart TB
    BestPractices --> Retrieval
    BestPractices --> AgentDesign
    BestPractices --> Governance
    BestPractices --> Security
    BestPractices --> Learning
```

## Components

### Retrieval

- Use the most authoritative source for each fact type.
- Use semantic models for metrics.
- Keep citations and provenance.
- Retrieve less but better context.

### Agent design

- Design task-specific agents.
- Separate planning, retrieval, synthesis, and action.
- Use tool schemas and clear failure modes.
- Avoid silent fallbacks that hide missing evidence.

### Governance

- Maintain agent and source inventories.
- Use least privilege.
- Evaluate before production.
- Monitor after deployment.

### Learning design

- Teach concepts before implementation.
- Use labs that reflect real enterprise constraints.
- Include security and governance in every exercise.

## Use cases

- Architecture standards.
- Code and design reviews.
- Training rubrics.
- Production readiness gates.

## Best practices

Use this chapter as the best-practice baseline for every new agent, source connector, semantic model, and retrieval workflow.

## Labs

Use the checklists in all labs, especially the [capstone project](../../labs/capstone-project/README.md).

## References

See [references](../../resources/references.md).

## Summary

Microsoft IQ best practices keep agent systems grounded, secure, explainable, and maintainable.

## Knowledge check

1. Why should metrics come from semantic models?
2. Why are silent fallbacks risky?
3. Which practices belong in production readiness gates?

