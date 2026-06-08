# Architecture

![Architecture hero image](../../assets/images/readme/docs-architecture.svg)

## Concept

Microsoft IQ architecture connects agent experiences to enterprise context sources through a governed control plane and a retrieval-aware data plane.

## Why it matters

Architecture determines whether agents are trustworthy, explainable, scalable, and compliant. Without architecture, agent projects become disconnected prototypes.

## Reference architecture

```mermaid
flowchart TB
    subgraph Channels
      C1[Microsoft 365 Copilot]
      C2[Copilot Studio]
      C3[Microsoft Scout]
      C4[Custom apps]
    end
    subgraph AgentRuntime
      A1[Planner]
      A2[Tool broker]
      A3[Context manager]
      A4[Safety filters]
      A5[Evaluation hooks]
    end
    subgraph MicrosoftIQ
      W[Work IQ]
      F[Fabric IQ]
      FD[Foundry IQ]
      WB[Web IQ]
    end
    subgraph Sources
      S1[Microsoft Graph]
      S2[OneLake and Power BI semantic models]
      S3[Knowledge bases, indexes, SQL, SharePoint, files, MCP]
      S4[Bing and public web grounding]
    end
    subgraph Governance
      G1[Entra ID]
      G2[Purview]
      G3[Defender]
      G4[Audit logs]
      G5[Responsible AI policy]
    end
    Channels --> AgentRuntime --> MicrosoftIQ --> Sources
    Governance --> Channels
    Governance --> AgentRuntime
    Governance --> MicrosoftIQ
```

## Components

| Layer | Responsibilities |
| --- | --- |
| Experience | Chat, embedded copilot, workflow, mobile, IDE, or automation UI. |
| Agent runtime | Planning, tool execution, memory, response generation, retry logic, and evaluation. |
| IQ layer | Context routing, retrieval planning, semantic grounding, and source federation. |
| Source layer | Microsoft 365, Fabric, Foundry knowledge, databases, files, MCP servers, and web grounding. |
| Governance | Identity, permissions, sensitivity, logging, approvals, and responsible AI controls. |

## Sequence: grounded agent answer

```mermaid
sequenceDiagram
    participant Channel
    participant Runtime
    participant IQ
    participant Work
    participant Fabric
    participant Foundry
    participant Web
    participant Audit
    Channel->>Runtime: User asks business question
    Runtime->>IQ: Need context plan
    IQ->>Work: Resolve people/project context
    IQ->>Fabric: Resolve metrics and entities
    IQ->>Foundry: Retrieve policy and documents
    IQ->>Web: Retrieve fresh external facts if needed
    Work-->>IQ: Scoped work evidence
    Fabric-->>IQ: Semantic definitions and measures
    Foundry-->>IQ: Ranked document chunks
    Web-->>IQ: Web citations
    IQ-->>Runtime: Evidence package
    Runtime->>Audit: Log sources, policies, and answer metadata
    Runtime-->>Channel: Grounded answer
```

## Use cases

- Enterprise copilot architecture.
- Scout-style autonomous work assistant.
- Executive briefing and market intelligence system.
- Semantic analytics agent.
- Policy-grounded knowledge assistant.

## Best practices

- Use a context router instead of hard-coding a single retrieval path.
- Treat permissions as a retrieval input, not a post-processing filter.
- Maintain source ownership metadata.
- Log enough information to reproduce an answer without leaking sensitive content.
- Design for multi-modal retrieval as images, video metadata, and meeting artifacts become relevant.

## Labs

Use the [capstone project](../../labs/capstone-project/README.md) to design a complete enterprise IQ deployment.

## References

See [references](../../resources/references.md).

## Summary

A production Microsoft IQ architecture is a governed, multi-source, multi-agent context system.

## Knowledge check

1. What belongs in the control plane?
2. Why should source permissions be checked before retrieval?
3. How does the architecture change when using Web IQ?

