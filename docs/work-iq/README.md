# Work IQ

![Work IQ hero image](../../assets/images/readme/docs-work-iq.svg)

## Concept

Work IQ is workplace intelligence: a model of people, communications, meetings, documents, teams, relationships, and organizational memory derived from Microsoft 365 context and Microsoft Graph-connected signals.

## Why it matters

Most enterprise work is collaborative. Agents that know only documents miss the human context: who owns a project, what was decided in a meeting, which email thread changed a deadline, and which Teams discussion contains the latest status.

## How Work IQ understands work

| Signal | Agent value |
| --- | --- |
| People | Identify stakeholders, roles, managers, collaborators, and experts. |
| Emails | Recover decisions, commitments, approvals, and customer communications. |
| Meetings | Summarize agendas, action items, decisions, and attendee context. |
| Teams | Capture fast-moving project conversations and informal knowledge. |
| Outlook | Understand schedule, availability, reminders, and meeting context. |
| Documents | Ground responses in files, SharePoint pages, OneDrive content, and attachments. |
| Organizational relationships | Resolve reporting lines, collaboration graphs, and expertise networks. |

## Architecture

```mermaid
flowchart TB
    Agent[Work-aware agent] --> Graph[Microsoft Graph boundary]
    Graph --> Mail[Outlook mail]
    Graph --> Calendar[Calendar and meetings]
    Graph --> Teams[Teams chats and channels]
    Graph --> Files[SharePoint and OneDrive]
    Graph --> People[People and org graph]
    Graph --> Tasks[Planner, To Do, Loop, approvals]
    Graph --> Policy[Permissions, consent, labels, audit]
    Policy --> Agent
```

## Components

- Workplace intelligence: extraction of commitments, topics, people, decisions, and project state.
- Organizational memory: durable knowledge across meetings, messages, and documents.
- User context: preferences, schedule, role, responsibilities, and recent work.
- Relationship graph: people, managers, teams, collaborators, and communication frequency.
- Collaboration graph: channels, threads, projects, files, meetings, and decisions.

## Work IQ APIs

Work IQ implementations typically rely on Microsoft Graph APIs and Microsoft 365 Copilot extensibility patterns:

- Users and people: profiles, manager, direct reports, relevant people.
- Mail: messages, threads, attachments, replies, drafts.
- Calendar: events, availability, meeting responses.
- Teams: chats, channels, messages, members.
- Files: SharePoint, OneDrive, drive items, search.
- Connectors and agents: Microsoft 365 Copilot extensibility, Graph connectors, Copilot Studio actions.

## Integration examples

| Scenario | Retrieval plan | Output |
| --- | --- | --- |
| Meeting preparation agent | Calendar event, attendee profiles, recent emails, shared documents, Teams threads | Briefing memo with agenda, risks, decisions, and suggested questions |
| Executive briefing agent | Relevant projects, unread executive threads, KPIs from Fabric, external news through Web IQ | Daily executive summary |
| Project status agent | Teams messages, Planner tasks, documents, meeting notes, risk register | Status report with blockers and owners |
| Customer success agent | Account documents, recent emails, CRM connector, meeting history | Customer health briefing |

## Copilot scenarios

- "Prepare me for my 10 AM meeting."
- "Summarize decisions from the project channel this week."
- "Draft a follow-up email using the meeting actions."
- "Which stakeholders should review this proposal?"
- "Find documents John shared about the migration plan."

## Microsoft 365 use cases

- Sales preparation.
- Engineering incident handoffs.
- HR policy support.
- Executive staff meeting preparation.
- Knowledge discovery across SharePoint and Teams.
- Personal productivity automation.

## Best practices

- Never expose private calendar or mail details in outbound messages without confirmation.
- Use least-privilege Graph permissions.
- Preserve source links and timestamps.
- Distinguish confirmed facts from inferred relationships.
- Treat tentative calendar events and sensitive labels carefully.
- Do not use Work IQ as a substitute for system-of-record data.

## Labs

- [Build a meeting preparation agent](../../labs/lab01-work-iq/README.md)
- Build an executive briefing agent.
- Build a project status agent.

## References

- Microsoft Graph documentation.
- Microsoft 365 Copilot extensibility documentation.
- Microsoft 365 data security and compliance documentation.

## Summary

Work IQ gives agents the human and collaboration context needed to support real work without forcing users to manually paste emails, meetings, and documents into prompts.

## Knowledge check

1. Why is Work IQ more than document retrieval?
2. Which signals would you use for a meeting preparation agent?
3. What privacy risk exists when replying to a meeting using calendar-derived reasons?

