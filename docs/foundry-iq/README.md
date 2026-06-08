# Foundry IQ

![Foundry IQ hero image](../../assets/images/readme/docs-foundry-iq.svg)

## Concept

Foundry IQ is the enterprise knowledge retrieval and orchestration layer for agents built with Microsoft Foundry and Azure AI Foundry. It focuses on grounding, knowledge bases, agentic retrieval, multi-source retrieval, source federation, and retrieval planning.

## Why it matters

Traditional RAG is often a single vector index over documents. Enterprise agents need more: identity-aware sources, structured and unstructured retrieval, tool selection, indexes, knowledge bases, SQL, SharePoint, Work IQ, Fabric IQ, MCP sources, citations, evaluations, and governance.

## Purpose

- Enterprise knowledge retrieval.
- Knowledge orchestration.
- Agent grounding.
- Multi-source retrieval.
- Retrieval planning.
- Knowledge federation.
- Serverless retrieval patterns.

## Architecture

```mermaid
flowchart TB
    Agent[Foundry agent] --> Planner[Retrieval planner]
    Planner --> KB[Knowledge bases]
    Planner --> Search[Search and indexes]
    Planner --> Files[File search]
    Planner --> SQL[Azure SQL]
    Planner --> SharePoint[SharePoint documents]
    Planner --> MCP[MCP sources]
    Planner --> WorkIQ[Work IQ]
    Planner --> FabricIQ[Fabric IQ]
    KB --> Ranker[Hybrid ranking]
    Search --> Ranker
    Files --> Ranker
    SQL --> Ranker
    SharePoint --> Ranker
    MCP --> Ranker
    WorkIQ --> Ranker
    FabricIQ --> Ranker
    Ranker --> Evidence[Evidence pack]
    Evidence --> Grounding[Grounded generation]
    Grounding --> Eval[Evaluation, traces, citations]
```

## Retrieval Pipeline

```mermaid
flowchart LR
    Ingest[Ingest sources] --> Normalize[Normalize metadata]
    Normalize --> Chunk[Chunk and enrich]
    Chunk --> Embed[Embed and index]
    Embed --> Plan[Plan retrieval]
    Plan --> Retrieve[Retrieve candidates]
    Retrieve --> Rerank[Rerank and filter]
    Rerank --> Package[Package evidence]
    Package --> Generate[Generate grounded answer]
    Generate --> Evaluate[Evaluate and audit]
```

## Indexing Architecture

| Layer | Responsibilities |
| --- | --- |
| Connectors | Bring content from files, SharePoint, SQL, Fabric, Graph, APIs, and MCP servers. |
| Normalization | Extract text, metadata, ACLs, labels, timestamps, authors, and source links. |
| Chunking | Split content by structure, headings, tables, and semantic boundaries. |
| Enrichment | Add summaries, entity tags, document type, business domain, and sensitivity. |
| Indexing | Store lexical, vector, semantic, and metadata indexes. |
| Retrieval | Query indexes with filters, hybrid search, reranking, and source constraints. |
| Evaluation | Measure groundedness, relevance, completeness, latency, and policy compliance. |

## Knowledge Graph Concepts

Foundry IQ-style systems often benefit from knowledge graph patterns even when implemented with search indexes:

- Entities: people, products, services, systems, incidents, policies.
- Relationships: owns, depends on, supersedes, authored by, mentioned in, applies to.
- Provenance: source, time, author, version, confidence.
- Traversal: retrieve related entities before retrieving supporting documents.
- Constraints: permission, label, region, data residency, and freshness.

## Data Sources

| Source | Best used for |
| --- | --- |
| Work IQ | Meeting, email, people, collaboration, and project context. |
| Fabric IQ | Business semantics, KPIs, entities, and data-agent reasoning. |
| Azure SQL | Operational facts and transactional records. |
| File Search | PDFs, manuals, Word documents, markdown, policy docs. |
| MCP Sources | Tool-native external or internal systems. |
| SharePoint | Authoritative enterprise documents and intranet pages. |
| Documents | Manuals, contracts, standards, runbooks, training material. |

## Agentic Retrieval

Agentic retrieval allows the model or orchestration layer to plan multiple retrieval steps, inspect partial evidence, reformulate queries, and combine results. This is useful when the answer requires several sources or when the initial query is underspecified.

```mermaid
stateDiagram-v2
    [*] --> ClassifyIntent
    ClassifyIntent --> SelectSources
    SelectSources --> QuerySource
    QuerySource --> InspectEvidence
    InspectEvidence --> Reformulate: evidence incomplete
    Reformulate --> QuerySource
    InspectEvidence --> Synthesize: enough evidence
    Synthesize --> Evaluate
    Evaluate --> [*]
```

## Knowledge Bases

A knowledge base is an enterprise-approved retrieval surface with source ownership, indexing configuration, freshness policy, permissions, and evaluation criteria. Treat knowledge bases as production assets, not temporary demo indexes.

## Retrieval Planning

A retrieval plan should specify the task, source categories, permission and sensitivity constraints, query transformations, freshness requirements, ranking criteria, citation requirements, and fallback behavior when evidence is insufficient.

## Multi-source Context

Multi-source grounding is required when a business answer needs policy plus current data plus work context. For example: "Can we approve this customer discount?" may require policy documents, account data, margin metrics, approval workflows, and recent executive emails.

## Serverless Retrieval

Serverless retrieval patterns reduce infrastructure burden by using managed knowledge tools, managed indexing, hosted agents, and managed search capabilities. Even with serverless components, teams still own source quality, access policy, evaluation, and lifecycle management.

## Use cases

- Enterprise RAG over policy libraries.
- IT support agent over runbooks and incident history.
- Legal assistant over contracts and playbooks.
- Product support copilot over manuals, release notes, and tickets.
- Multi-source executive intelligence agent.

## Best practices

- Start with source inventory and ownership.
- Encode ACLs and sensitivity metadata at ingestion.
- Use hybrid retrieval for enterprise documents.
- Use structured retrieval for facts and metrics.
- Keep citation links and document versions.
- Run regression evaluations against golden questions.
- Monitor retrieval miss rates and unsupported answer rates.

## Labs

- [Build enterprise RAG](../../labs/lab03-foundry-iq/README.md)
- Create a knowledge base.
- Multi-source grounding.
- Agentic retrieval.

## References

- Azure AI Foundry documentation.
- Azure AI Agents grounding and tools documentation.
- Azure AI Search documentation.
- Microsoft Learn guidance for agent evaluation and responsible AI.

## Summary

Foundry IQ is the largest and most technical pillar because it operationalizes enterprise knowledge retrieval for production agents.

## Knowledge check

1. Why is single-index RAG insufficient for enterprise agents?
2. What metadata should be stored with indexed content?
3. When should retrieval be agentic rather than a single search call?

