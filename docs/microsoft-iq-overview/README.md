# Microsoft IQ Overview

![Microsoft IQ Overview hero image](../../assets/images/readme/docs-microsoft-iq-overview.svg)

## Concept

Microsoft IQ is the enterprise intelligence layer that grounds agents in trusted context from work, data, knowledge, and the public web. It is a pattern and product direction spanning Microsoft 365, Fabric, Foundry, Copilot, and Azure AI.

## Definition

Microsoft IQ is a governed context and retrieval layer that combines:

- Work IQ: people, communications, meetings, documents, and relationships.
- Fabric IQ: business entities, metrics, relationships, ontologies, and semantic models.
- Foundry IQ: enterprise knowledge retrieval, knowledge bases, agentic retrieval, and source federation.
- Web IQ: live external context from search and web grounding.

## Microsoft IQ as the Enterprise Intelligence Layer

```mermaid
flowchart TB
    Agent[Agent runtime] --> Intent[Intent and task]
    Intent --> Router[Context router]
    Router --> WorkIQ[Work IQ]
    Router --> FabricIQ[Fabric IQ]
    Router --> FoundryIQ[Foundry IQ]
    Router --> WebIQ[Web IQ]
    WorkIQ --> Evidence[Evidence package]
    FabricIQ --> Evidence
    FoundryIQ --> Evidence
    WebIQ --> Evidence
    Evidence --> Answer[Grounded response or action]
    Answer --> Audit[Trace, citations, evaluation]
```

## Purpose

| Purpose | Explanation |
| --- | --- |
| Ground AI agents | Supply facts, sources, semantics, and permissions to reduce hallucination. |
| Enterprise context | Connect AI to tenant-specific people, teams, documents, metrics, and systems. |
| Business knowledge | Provide a shared language for customers, products, revenue, risk, operations, and KPIs. |
| Organizational memory | Reuse decisions, conversations, project artifacts, and institutional knowledge. |
| Real-time information | Add freshness for news, events, external companies, market signals, and changing facts. |

## Architecture

```mermaid
flowchart TB
    subgraph Input
      U[User question]
      T[Task automation trigger]
    end
    subgraph ControlPlane[Control plane]
      ID[Identity]
      Consent[Consent]
      Policy[Policy]
      Audit[Audit]
    end
    subgraph DataPlane[Context plane]
      W[Work IQ]
      F[Fabric IQ]
      K[Foundry IQ]
      B[Web IQ]
    end
    subgraph AgentPlane[Agent plane]
      P[Planner]
      R[Retriever]
      S[Synthesizer]
      A[Action tools]
    end
    Input --> AgentPlane
    ControlPlane --> AgentPlane
    ControlPlane --> DataPlane
    AgentPlane --> DataPlane
    AgentPlane --> Result[Response, workflow, or decision]
```

## Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant Policy
    participant IQRouter
    participant Sources
    participant Evaluator
    User->>Agent: Ask enterprise question
    Agent->>Policy: Check identity, scope, and allowed tools
    Policy-->>Agent: Allowed context envelope
    Agent->>IQRouter: Plan retrieval across IQ pillars
    IQRouter->>Sources: Query Work, Fabric, Foundry, Web sources
    Sources-->>IQRouter: Evidence, citations, metadata
    IQRouter-->>Agent: Ranked context package
    Agent->>Evaluator: Check groundedness and policy constraints
    Evaluator-->>Agent: Pass, warn, or block
    Agent-->>User: Answer with citations and next actions
```

## Security Model

- Identity-first access using Microsoft Entra ID and Microsoft Graph permissions.
- Least privilege source connectors.
- Tenant and workspace boundaries.
- Sensitivity labels and data loss prevention.
- Audit trails for retrieval, reasoning, and actions.
- Separation of private enterprise context from public web context.

## Governance Model

- Source registration and ownership.
- Data classification and retention policies.
- Knowledge freshness service-level objectives.
- Evaluation gates before agent promotion.
- Human approval for high-impact actions.
- Continuous monitoring of groundedness, toxicity, leakage, and tool misuse.

## Agent Integration Model

Agents integrate with Microsoft IQ through context routing, tool calls, knowledge sources, semantic models, and policy checks. A mature implementation separates retrieval planning from response generation so each source can be queried with the right permissions and evaluation criteria.

## Retrieval Model

| Step | Description |
| --- | --- |
| Intent classification | Determine whether the task needs work context, business semantics, enterprise knowledge, web freshness, or a combination. |
| Source selection | Route to Microsoft Graph, Fabric semantic models, Foundry knowledge, SQL, SharePoint, MCP tools, or web grounding. |
| Query transformation | Convert user intent into source-specific queries, filters, semantic lookups, or search prompts. |
| Ranking | Combine relevance, authority, recency, sensitivity, and user permissions. |
| Context packaging | Return compact evidence with citations, provenance, and constraints. |
| Synthesis | Generate answer or action plan from evidence rather than unsupported prior knowledge. |

## Context Engineering

Context engineering is the discipline of designing what information an agent can see, when it sees it, and how it uses it. For Microsoft IQ systems, context engineering includes source selection, semantic normalization, citation policy, memory boundaries, prompt contracts, and evaluation.

## Use cases

- An executive asks: "What changed in the enterprise AI strategy since last week?"
- A finance analyst asks: "Why did gross margin decline in Europe?"
- A support leader asks: "Which incidents relate to the new policy?"
- A seller asks: "Prepare me for tomorrow's customer meeting."

## Best practices

- Do not treat Microsoft IQ as a single vector index.
- Use Fabric IQ for metric meaning and Foundry IQ for document evidence.
- Use Work IQ only with user-consented, identity-scoped access.
- Use Web IQ only when freshness or external context is required.
- Store evaluations and retrieval traces for auditability.

## Labs

- [Work IQ meeting preparation agent](../../labs/lab01-work-iq/README.md)
- [Fabric IQ semantic model lab](../../labs/lab02-fabric-iq/README.md)
- [Foundry IQ enterprise RAG lab](../../labs/lab03-foundry-iq/README.md)
- [Web IQ market intelligence lab](../../labs/lab04-web-iq/README.md)

## References

See [references](../../resources/references.md).

## Summary

Microsoft IQ unifies context, semantics, retrieval, and governance so agents can reason and act with enterprise awareness.

## Knowledge check

1. What distinguishes Microsoft IQ from traditional RAG?
2. Why should business metrics come from semantic models rather than arbitrary SQL snippets?
3. What governance artifacts should be captured for each agent response?

