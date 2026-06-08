# Lab 02: Fabric IQ and Semantic Models

![Lab 02 Fabric IQ hero image](../../assets/images/readme/labs-lab02-fabric-iq.svg)

## Concept

Design a semantic foundation that agents can use to reason over KPIs, metrics, dimensions, and business relationships.

## Prerequisites

- Microsoft Fabric workspace.
- Sample dataset or existing Power BI semantic model.
- Business definitions for at least five KPIs.

## Steps

1. Define business entities: customer, product, region, subscription, order.
2. Define relationships between entities.
3. Identify certified metrics and dimensions.
4. Map metrics to Power BI semantic model measures.
5. Write agent prompts that require semantic model retrieval rather than raw data access.
6. Test five business questions and compare answers to dashboard values.

## Design challenge

Create an ontology-driven agent that answers: "Why did monthly recurring revenue change for enterprise customers in Europe?"

## Validation

- Answers match semantic model definitions.
- Row-level security is preserved.
- Lineage from KPI to source is documented.

## Knowledge check

1. What is a business ontology?
2. Why is a certified measure important?
3. How does a Fabric IQ-style graph improve agent reasoning?

