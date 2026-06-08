# Fabric IQ

![Fabric IQ hero image](../../assets/images/readme/docs-fabric-iq.svg)

## Concept

Fabric IQ is a governed, self-service knowledge graph for business semantics. Microsoft Learn describes Fabric IQ preview as linking business entities, relationships, and business logic into a coherent framework for action across enterprise data.

## Why it matters

Agents cannot reason reliably about business performance if they do not share the organization's definitions. "Revenue," "active customer," "gross margin," and "churn" must mean the same thing across dashboards, data agents, copilots, and executive briefings.

## Architecture

```mermaid
flowchart TB
    Agent[Business agent] --> SemanticGateway[Semantic query and reasoning gateway]
    SemanticGateway --> FabricIQ[Fabric IQ knowledge graph]
    FabricIQ --> Entities[Business entities]
    FabricIQ --> Relationships[Business relationships]
    FabricIQ --> Logic[Business logic and rules]
    FabricIQ --> Metrics[KPIs and measures]
    FabricIQ --> Models[Power BI semantic models]
    Models --> OneLake[OneLake and Fabric data estate]
    FabricIQ --> Governance[Ownership, lineage, certification, permissions]
```

## Components

| Component | Description |
| --- | --- |
| Shared semantic layer | Common meaning across reports, agents, apps, and analytics. |
| Business ontology | Entities such as customer, product, region, account, subscription, incident, and employee. |
| Business relationships | Links such as customer owns subscription, product belongs to category, seller owns account. |
| Semantic models | Power BI and Fabric models with measures, dimensions, relationships, and calculations. |
| Governance | Certification, ownership, lineage, permissions, endorsements, and policy controls. |
| Data agents | AI interfaces that answer business data questions using governed semantics. |

## Semantic Foundation

Fabric IQ turns raw data into business-understandable context by modeling:

- Entities: nouns of the business.
- Attributes: descriptive properties.
- Relationships: how entities connect.
- Metrics: measures and KPIs.
- Rules: definitions, eligibility, calculations, thresholds.
- Lineage: where facts originate and how they are transformed.

## How agents reason over business context

| Business object | Example agent behavior |
| --- | --- |
| KPI | Explain trend, compare to target, detect anomaly, identify drivers. |
| Metric | Use certified measure rather than recalculating from raw data. |
| Dimension | Slice by geography, product, customer segment, or time. |
| Business rule | Apply eligibility, fiscal calendar, policy, or compliance constraints. |
| Relationship | Traverse from account to seller to opportunity to revenue. |

## Power BI Semantic Models

Power BI semantic models are a critical bridge from BI to AI. Agents should use certified models for measure definitions, relationships, and row-level security. This avoids inconsistent answers between dashboards and copilots.

## Use cases

- CFO asks why revenue changed by region.
- Operations leader asks which suppliers are delaying orders.
- Sales manager asks which accounts have high renewal risk.
- Support leader asks how incidents correlate with product releases.
- Data analyst asks an agent to generate a validated DAX explanation.

## Best practices

- Curate a small set of certified semantic models before broad agent rollout.
- Define business entities and relationships explicitly.
- Reuse existing Power BI measures.
- Apply row-level and object-level security.
- Track lineage from answer to measure to source table.
- Evaluate business correctness, not only textual groundedness.

## Labs

- [Build semantic models](../../labs/lab02-fabric-iq/README.md)
- Create ontology-driven agents.
- Fabric IQ with Power BI.

## References

- Microsoft Fabric documentation.
- Fabric IQ preview documentation.
- Power BI semantic model documentation.

## Summary

Fabric IQ gives agents the business meaning needed to reason over enterprise data consistently and safely.

## Knowledge check

1. Why should an agent prefer a certified semantic model over raw SQL?
2. What is the difference between an entity and a metric?
3. How does lineage improve trust in AI-generated business analysis?

