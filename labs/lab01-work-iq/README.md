# Lab 01: Work IQ Agents

![Lab 01 Work IQ hero image](../../assets/images/readme/labs-lab01-work-iq.svg)

## Concept

Build Work IQ-style agent designs that use Microsoft 365 context for meetings, briefings, and project status.

## Prerequisites

- Microsoft 365 tenant or developer tenant.
- Microsoft Graph permissions appropriate for mail, calendar, files, and Teams scenarios.
- Clear privacy and consent policy.

## Exercise A: Meeting preparation agent

1. Select a meeting scenario.
2. Identify required context: event, attendees, recent messages, shared files, prior meetings.
3. Define allowed Microsoft Graph scopes.
4. Design a retrieval plan.
5. Create an output template: objective, attendees, history, risks, decisions, suggested questions.
6. Add safety rule: do not send any message without user confirmation.

## Exercise B: Executive briefing agent

1. Identify executive information needs.
2. Combine calendar, unread critical mail, Teams mentions, project files, and Fabric KPIs.
3. Rank items by urgency, impact, and source authority.
4. Produce a briefing with citations.

## Exercise C: Project status agent

1. Select a project.
2. Retrieve Teams updates, task lists, meeting decisions, and documents.
3. Extract blockers, owners, dates, and decisions.
4. Generate a status report.

## Validation

- Every fact has a source.
- Private details are not included in outbound content.
- Permissions are least-privilege.

## Knowledge check

1. Which Microsoft 365 signals are needed for meeting prep?
2. Why should executive briefings include source links?
3. What action requires explicit confirmation?

