# Microsoft IQ Complete Guide

![Microsoft IQ Complete Guide hero image](assets/images/readme/repository-home.svg)

[![Learning Resource](https://img.shields.io/badge/type-learning%20repository-blue)](#)
[![Microsoft IQ](https://img.shields.io/badge/topic-Microsoft%20IQ-5E5E5E)](#)
[![Mermaid](https://img.shields.io/badge/diagrams-Mermaid-orange)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A production-quality, GitHub-ready learning repository for Microsoft IQ: the emerging enterprise intelligence layer that grounds AI agents in workplace context, business semantics, enterprise knowledge, and fresh web information.

> This repository is a community learning resource based on public Microsoft documentation and Microsoft Build 2026 public materials available at publication time. Preview capabilities can evolve; validate production details against Microsoft Learn.

## Executive Summary

Microsoft IQ is best understood as an enterprise context fabric for agentic AI. It brings together four complementary intelligence pillars: Work IQ, Fabric IQ, Foundry IQ, and Web IQ. Together, they help agents move from generic language generation to enterprise-aware reasoning: answering with business context, respecting security boundaries, citing sources, using trusted semantic definitions, and integrating with real work systems.

## What is Microsoft IQ?

Microsoft IQ is the enterprise intelligence layer that makes organizational context available to AI systems through governed retrieval, semantic grounding, identity-aware access, and tool integration. It is not a single database or model. It is a layered architecture for connecting AI agents to the knowledge required to plan, reason, act, and explain.

## Why Microsoft created IQ

The first generation of enterprise AI assistants exposed a gap: models were powerful, but context was fragmented. Emails, meetings, business metrics, documents, operational systems, and fresh market signals lived in separate products with different security models and semantics. Microsoft IQ addresses that gap by creating structured context layers that agents can access safely and consistently.

## Evolution of AI Context Layers

```mermaid
timeline
    title Evolution from prompt-only AI to Microsoft IQ-style context
    2022 : Prompt-only copilots : Static instructions and user-provided context
    2023 : RAG systems : Vector search over files and web pages
    2024 : Tool-using agents : Function calling, connectors, and workflow automation
    2025 : Governed agent platforms : Identity, evaluation, tracing, and knowledge indexes
    2026 : Enterprise intelligence layers : Work, business, knowledge, and web context unified for agents
```

## Role in Agentic AI

Agentic AI requires trustworthy context, tools, memory, and governance. Microsoft IQ focuses on context and grounding while integrating with tools and governance services.

```mermaid
flowchart LR
    Goal[User goal] --> Plan[Agent plans]
    Plan --> Retrieve[Retrieve context through IQ]
    Retrieve --> Reason[Reason with policies and citations]
    Reason --> Act[Call tools or draft response]
    Act --> Observe[Observe result]
    Observe --> Plan
```

## Relationship with Microsoft platforms

| Platform | Relationship to Microsoft IQ |
| --- | --- |
| Microsoft Fabric | Supplies governed analytical data, OneLake, Power BI semantic models, data agents, and Fabric IQ business semantics. |
| Microsoft Foundry | Builds, evaluates, deploys, grounds, and governs agents; Foundry IQ represents the knowledge retrieval and orchestration layer. |
| Microsoft 365 | Supplies Work IQ context through Microsoft Graph-connected work artifacts and collaboration signals. |
| Copilot Studio | Provides low-code agent authoring that can use enterprise data, actions, connectors, and knowledge sources. |
| GitHub Copilot | Supports developer productivity and repository-aware engineering workflows. |
| Azure AI | Provides models, search, content safety, observability, identity, and AI infrastructure used by custom agents and retrieval systems. |

## Four intelligence pillars

| Pillar | Primary context | Core value |
| --- | --- | --- |
| Work IQ | Microsoft 365 collaboration context | People, meetings, email, Teams, documents, relationships, and organizational memory |
| Fabric IQ | Business semantic context | Governed business entities, relationships, metrics, rules, and semantic models |
| Foundry IQ | Enterprise knowledge context | Multi-source retrieval, knowledge orchestration, agent grounding, and retrieval planning |
| Web IQ | Public web context | Fresh external information, search grounding, news, market signals, and citations |

## Core architecture

```mermaid
flowchart TB
    User[Employee, Developer, Analyst, Executive] --> Agent[Copilot or Custom Agent]
    Agent --> Policy[Policy, Identity, Permissions]
    Policy --> IQ[Microsoft IQ Enterprise Intelligence Layer]
    IQ --> Work[Work IQ: M365 context]
    IQ --> Fabric[Fabric IQ: business semantics]
    IQ --> Foundry[Foundry IQ: enterprise retrieval]
    IQ --> Web[Web IQ: live web grounding]
    Work --> M365[Teams, Outlook, SharePoint, OneDrive, Graph]
    Fabric --> Data[OneLake, Power BI semantic models, data agents, ontologies]
    Foundry --> Knowledge[Indexes, files, SQL, SharePoint, MCP, knowledge bases]
    Web --> Internet[Search, news, web pages, images, video metadata]
    Agent --> Action[Draft, schedule, analyze, automate, decide]
```

## Repository map

- [Introduction](docs/introduction/README.md)
- [Architecture](docs/architecture/README.md)
- [Microsoft IQ overview](docs/microsoft-iq-overview/README.md)
- [Work IQ](docs/work-iq/README.md)
- [Fabric IQ](docs/fabric-iq/README.md)
- [Foundry IQ](docs/foundry-iq/README.md)
- [Web IQ](docs/web-iq/README.md)
- [Microsoft Scout](docs/microsoft-scout/README.md)
- [Agentic AI](docs/agentic-ai/README.md)
- [Governance](docs/governance/README.md)
- [Security](docs/security/README.md)
- [Comparison guides](docs/comparison-guides/README.md)
- [Learning paths](learning-paths/README.md)
- [Hands-on labs](labs/README.md)
- [Samples](samples/README.md)
- [Glossary](resources/glossary.md)
- [References](resources/references.md)

## Who this repository is for

| Audience | Recommended starting point |
| --- | --- |
| AI Engineers | Foundry IQ, Web IQ, implementation guides, enterprise RAG lab |
| Solution Architects | Architecture, enterprise patterns, comparison guides |
| Microsoft Fabric Engineers | Fabric IQ, semantic models, Power BI lab |
| Azure AI Engineers | Foundry IQ, security, governance, samples |
| Microsoft 365 Developers | Work IQ, Microsoft Graph scenarios, Copilot Studio samples |
| Enterprise Architects | Enterprise architect learning path, governance, security |
| Copilot Studio Developers | Agentic AI, Work IQ, Foundry IQ, samples |
| Business Decision Makers | Introduction, Microsoft IQ overview, comparison guides |
| Technical Trainers | Learning paths, labs, presentations |
| Students learning Agentic AI | Beginner path, glossary, FAQ |

## Production implementation principles

1. Ground every answer in approved sources.
2. Enforce identity, consent, and permissions before retrieval.
3. Prefer semantic models for business metrics over raw table access.
4. Preserve citations and provenance.
5. Evaluate groundedness, safety, latency, and business correctness.
6. Separate private work context from public web context.
7. Design agents as auditable systems, not prompt collections.

## Quick start

1. Read [Introduction](docs/introduction/README.md).
2. Study the [Microsoft IQ overview](docs/microsoft-iq-overview/README.md).
3. Pick a learning path in [learning-paths](learning-paths/README.md).
4. Complete the pillar labs in [labs](labs/README.md).
5. Use [resources/references.md](resources/references.md) to validate current Microsoft documentation.

