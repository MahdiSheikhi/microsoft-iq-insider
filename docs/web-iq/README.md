# Web IQ

![Web IQ hero image](../../assets/images/readme/docs-web-iq.svg)

## Concept

Web IQ provides fresh external context to agents through live web grounding, search, news retrieval, image and video metadata, and citations. In Azure AI Foundry, Grounding with Bing Search enables agents to incorporate real-time public web data when generating responses.

## Why it matters

Enterprise knowledge can be authoritative but stale for external events. Agents that answer questions about news, markets, competitors, regulations, vulnerabilities, and public announcements need fresh web context.

## Architecture

```mermaid
flowchart TB
    Agent[Agent] --> NeedFresh{Needs fresh external info?}
    NeedFresh -- No --> Enterprise[Use Work/Fabric/Foundry IQ]
    NeedFresh -- Yes --> WebIQ[Web IQ]
    WebIQ --> Query[Search query planning]
    Query --> Bing[Grounding with Bing Search or web retrieval]
    Bing --> Results[Relevant chunks, links, citations]
    Results --> Synthesis[Answer with citations]
    Synthesis --> Display[Display required references]
```

## Search Architecture

- Query generation from user intent.
- Market, freshness, language, and result-count parameters where supported.
- Retrieval of public web snippets or grounded chunks.
- Ranking and source validation.
- Citation preservation and display.
- Policy checks for regulated or sensitive domains.

## News, Video, and Image Retrieval

Web IQ can enrich agent reasoning with:

- News: current events, market movements, executive announcements, regulatory changes.
- Video metadata: public product demos, conference sessions, training content.
- Image retrieval: visual evidence where permitted, product images, diagrams, media context.
- Web pages: public documentation, release notes, standards, and announcements.

## Traditional Search vs Web IQ

| Capability | Traditional search | Web IQ |
| --- | --- | --- |
| User interaction | User reads links manually | Agent retrieves, reasons, cites, and acts |
| Context | Query string only | User intent plus enterprise context and policies |
| Freshness | Search result freshness | Freshness as part of agent plan |
| Output | Ranked links | Grounded response with citations |
| Governance | Browser-level controls | Agent policy, audit, citation requirements |
| Integration | Standalone | Combined with Work, Fabric, and Foundry IQ |

## MCP Native Design

A model-context-protocol design lets agents access web tools through a standard tool interface. Production requirements include explicit tool permissions, logging, response schemas, rate limiting, and citation preservation.

## Model Agnostic Retrieval

Web IQ should be model-agnostic: retrieval, citation, and policy logic should not depend on a single model provider. Agents can change models while preserving the same web-grounding contract.

## Context Refresh

| Scenario | Freshness target |
| --- | --- |
| Breaking news | Minutes to hours |
| Market intelligence | Same day |
| Security advisories | Same day or faster |
| Public documentation | Days to weeks |
| Historical research | Stable archives acceptable |

## Use cases

- News-aware executive agent.
- Market intelligence agent.
- Competitive analysis assistant.
- Regulatory monitoring agent.
- Developer documentation update assistant.

## Best practices

- Display citations exactly as required by the grounding provider.
- Do not mix private enterprise data into public search queries unless explicitly safe and approved.
- Use freshness filters for time-sensitive questions.
- Prefer official sources for product and regulatory facts.
- Mark uncertainty when web evidence conflicts.

## Labs

- [Agent with Web IQ](../../labs/lab04-web-iq/README.md)
- News-aware agent.
- Market intelligence agent.

## References

- Azure AI Foundry Grounding with Bing Search documentation.
- Bing grounding use and display requirements.

## Summary

Web IQ gives agents awareness of the changing outside world while preserving citation and governance requirements.

## Knowledge check

1. When should an agent use Web IQ instead of Foundry IQ?
2. Why must citations be preserved?
3. What privacy risk exists when forming web search queries from enterprise context?

