# Microsoft Scout

![Microsoft Scout hero image](../../assets/images/readme/docs-microsoft-scout.svg)

## Concept

Microsoft Scout is an autonomous work assistant pattern: an agentic assistant that helps with scheduling, meeting preparation, task automation, Outlook integration, Teams integration, and proactive work support by combining Microsoft IQ pillars.

## Why it matters

The most valuable enterprise agents do not simply answer questions. They prepare, coordinate, summarize, remind, draft, and automate across the systems where work happens.

## Architecture

```mermaid
flowchart TB
    Scout[Microsoft Scout] --> IQ[Microsoft IQ]
    IQ --> Work[Work IQ]
    IQ --> Fabric[Fabric IQ]
    IQ --> Foundry[Foundry IQ]
    IQ --> Web[Web IQ]
    Work --> Outlook[Outlook]
    Work --> Teams[Teams]
    Work --> Graph[Microsoft Graph]
    Fabric --> Business[Business metrics and ontology]
    Foundry --> Knowledge[Enterprise knowledge bases]
    Web --> External[Fresh public context]
```

## Components

| Capability | IQ pillars used |
| --- | --- |
| Scheduling | Work IQ for calendar, people, availability; governance for privacy. |
| Meeting preparation | Work IQ for meetings and documents; Foundry IQ for briefs; Web IQ for public account news; Fabric IQ for business KPIs. |
| Task automation | Work IQ for tasks and communications; Foundry IQ for policies and procedures. |
| Executive briefing | Work IQ for recent collaboration; Fabric IQ for KPIs; Foundry IQ for documents; Web IQ for news. |
| Outlook integration | Work IQ through mail and calendar context. |
| Teams integration | Work IQ through chats, channels, meetings, and collaboration graph. |

## Sequence: meeting preparation

```mermaid
sequenceDiagram
    participant User
    participant Scout
    participant WorkIQ
    participant FoundryIQ
    participant FabricIQ
    participant WebIQ
    User->>Scout: Prepare me for customer meeting
    Scout->>WorkIQ: Retrieve event, attendees, emails, Teams threads, shared docs
    Scout->>FoundryIQ: Retrieve account playbooks and prior proposals
    Scout->>FabricIQ: Retrieve customer KPIs and renewal metrics
    Scout->>WebIQ: Retrieve public company news if needed
    Scout-->>User: Briefing with agenda, context, risks, questions, and citations
```

## Use cases

- Account executive receives a pre-meeting brief with open opportunities, support risks, and recent customer news.
- Engineering manager receives a weekly project summary with blockers from Teams, decisions from meetings, and delivery metrics.
- HR business partner receives policy-grounded answers and drafts employee communications for review.
- CIO receives a morning executive briefing with service health, critical meetings, unread escalations, and external market context.

## Best practices

- Require confirmation before Scout sends external messages or meeting responses.
- Keep private calendar reasons out of RSVP comments.
- Use sensitivity-aware document handling.
- Log autonomous actions and provide user-visible undo where possible.
- Separate proactive suggestions from automatic execution.

## Labs

- [Build a Scout-style assistant](../../labs/lab05-scout/README.md)

## References

- Microsoft 365 Copilot extensibility.
- Microsoft Graph APIs.
- Azure AI Foundry agents.
- Microsoft Fabric and Fabric IQ.

## Summary

Scout demonstrates how Microsoft IQ pillars combine into an autonomous work assistant that understands people, work, knowledge, business data, and fresh external context.

## Knowledge check

1. Which IQ pillars are used in a customer meeting preparation workflow?
2. Why should Scout ask before sending outbound content?
3. How can Scout distinguish proactive assistance from unauthorized automation?

