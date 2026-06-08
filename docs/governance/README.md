# Governance

![Governance hero image](../../assets/images/readme/docs-governance.svg)

## Concept

Governance defines how sources, agents, actions, evaluations, and responsibilities are controlled across Microsoft IQ systems.

## Why it matters

Enterprise agents can influence decisions and workflows. Governance ensures they do so with accountability, security, and compliance.

## Architecture

```mermaid
flowchart TB
    Governance[Governance program] --> SourceGov[Source governance]
    Governance --> AgentGov[Agent lifecycle governance]
    Governance --> Risk[Risk management]
    Governance --> Eval[Evaluation]
    Governance --> Audit[Audit and reporting]
```

## Components

- Source registry.
- Owner and steward model.
- Data classification.
- Approval workflow.
- Evaluation gates.
- Monitoring dashboard.
- Incident response plan.

## Use cases

- Promoting an agent from pilot to production.
- Adding a new knowledge source.
- Handling sensitive answers.
- Reviewing autonomous actions.

## Best practices

- Maintain an inventory of agents and sources.
- Define risk tiers for agent actions.
- Use red-team prompts and regression tests.
- Track version changes for prompts, tools, indexes, and models.

## Labs

Create a governance plan in the capstone project.

## References

- Microsoft responsible AI guidance.
- Microsoft Purview documentation.
- Azure AI Foundry evaluation and tracing documentation.

## Summary

Governance turns agent prototypes into trustworthy enterprise systems.

## Knowledge check

1. What should be included in an agent inventory?
2. Why are evaluation gates required?
3. How should high-risk actions be controlled?

