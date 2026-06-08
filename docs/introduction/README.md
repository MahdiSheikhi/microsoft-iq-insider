# Introduction

![Introduction hero image](../../assets/images/readme/docs-introduction.svg)

## Concept

Microsoft IQ is a practical way to describe the intelligence layer Microsoft is building around agents: workplace context, business semantics, enterprise knowledge, and fresh web grounding combined under enterprise governance.

## Why it matters

Enterprise agents fail when they do not understand the organization. They need to know who works with whom, what a metric means, which documents are authoritative, which data can be accessed, and whether an answer requires current public information.

## Architecture

```mermaid
flowchart LR
    Human[Human intent] --> Agent[Agent]
    Agent --> Context[Microsoft IQ context]
    Context --> Work[Work context]
    Context --> Business[Business semantics]
    Context --> Knowledge[Enterprise knowledge]
    Context --> Web[Live web]
    Agent --> Outcome[Actionable outcome]
```

## Components

- Work IQ for Microsoft 365 collaboration context.
- Fabric IQ for governed business semantics.
- Foundry IQ for enterprise retrieval and knowledge orchestration.
- Web IQ for fresh external context.

## Use cases

- Meeting preparation and executive briefings.
- KPI explanation and business performance diagnostics.
- Enterprise RAG over policies, manuals, and operational documents.
- Market intelligence and news-aware agents.
- Autonomous work assistants such as Microsoft Scout-style workflows.

## Best practices

- Start with a business scenario, not a model feature.
- Identify authoritative sources and permission boundaries.
- Design retrieval before designing prompts.
- Evaluate answer groundedness and business correctness.

## Labs

Start with [Lab 01: Work IQ](../../labs/lab01-work-iq/README.md), then complete the Fabric, Foundry, Web IQ, Scout, and capstone labs.

## References

See [resources/references.md](../../resources/references.md).

## Summary

Microsoft IQ provides the missing context layer between generic AI and enterprise-grade agentic systems.

## Knowledge check

1. Why is raw LLM reasoning insufficient for enterprise agents?
2. Which Microsoft IQ pillar represents business semantics?
3. When should an agent use live web grounding?

