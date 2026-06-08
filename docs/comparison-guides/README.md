# Comparison Guides

![Comparison Guides hero image](../../assets/images/readme/docs-comparison-guides.svg)

## Concept

Comparison guides position Microsoft IQ against traditional RAG, OpenAI retrieval, Google agent stacks, AWS Bedrock Knowledge Bases, and enterprise search.

## Why it matters

Enterprise architects and decision makers need clear tradeoffs across context quality, security, semantics, freshness, workflow integration, and operating model.

## Architecture

```mermaid
flowchart TB
    Evaluation[Platform evaluation] --> Context[Context scope]
    Evaluation --> Security[Security and identity]
    Evaluation --> Semantics[Business semantics]
    Evaluation --> Retrieval[Retrieval depth]
    Evaluation --> Actions[Agent actions]
    Evaluation --> Governance[Governance and operations]
```

## Components

## Microsoft IQ vs Traditional RAG

| Dimension | Traditional RAG | Microsoft IQ |
| --- | --- | --- |
| Scope | Usually documents in one index | Work, semantic business data, enterprise knowledge, and web context |
| Security | Often app-level | Identity-aware, source-aware, policy-governed |
| Semantics | Chunk-level text | Business ontology, measures, relationships, and graph context |
| Freshness | Index refresh cadence | Mix of indexed knowledge and live web/work context |
| Actions | Usually answer-only | Agent actions, workflows, and autonomous assistance |
| Evaluation | Retrieval relevance | Groundedness, business correctness, safety, permissions, action quality |

## Microsoft IQ vs OpenAI Retrieval

OpenAI retrieval patterns provide file and vector retrieval capabilities. Microsoft IQ extends the enterprise pattern with Microsoft 365 context, Fabric business semantics, Azure and Foundry governance, Microsoft Graph permissions, and integration with enterprise compliance controls.

## Microsoft IQ vs Google Agent Stack

Google agent stacks often center on Gemini, Vertex AI, Google Search grounding, and Workspace integrations. Microsoft IQ differentiates through Microsoft 365 work context, Fabric semantic models, Azure AI Foundry, Copilot Studio, Microsoft Graph, Purview, and enterprise Windows/Office workflows.

## Microsoft IQ vs AWS Bedrock Knowledge Bases

AWS Bedrock Knowledge Bases provide managed retrieval over enterprise data sources. Microsoft IQ is broader as a conceptual architecture: it includes workplace context, business semantics in Fabric, knowledge retrieval in Foundry, and web grounding integrated with Microsoft productivity and security platforms.

## Microsoft IQ vs Enterprise Search

Enterprise search helps users find information. Microsoft IQ helps agents use information to reason, explain, decide, and act under governance.

## Use cases

- Platform selection.
- Architecture review boards.
- Procurement conversations.
- Migration planning from search or RAG prototypes.
- Executive briefings.

## Best practices for vendor comparisons

- Compare architectures, not marketing names.
- Validate current features in public docs.
- Include governance, identity, citations, and workflow integration.
- Evaluate total operating model, not only retrieval quality.

## Labs

Use the comparison dimensions in the [capstone project](../../labs/capstone-project/README.md) to justify platform and architecture choices.

## References

See [references](../../resources/references.md).

## Summary

Microsoft IQ differs from traditional retrieval approaches by combining work context, business semantics, enterprise knowledge orchestration, web freshness, and Microsoft governance surfaces.

## Knowledge check

1. What does Microsoft IQ add beyond traditional RAG?
2. Which comparison dimensions matter most for regulated enterprises?
3. Why is enterprise search not the same as agent grounding?

