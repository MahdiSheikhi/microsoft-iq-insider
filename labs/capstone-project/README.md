# Capstone Project: Enterprise Microsoft IQ Solution

![Capstone Project hero image](../../assets/images/readme/labs-capstone-project.svg)

## Mission

Design an end-to-end Microsoft IQ architecture for a global enterprise deploying agents for executives, sales, operations, and support.

## Deliverables

1. Business scenario portfolio.
2. Source inventory and ownership model.
3. Architecture diagram.
4. Retrieval plan for each scenario.
5. Security and governance model.
6. Evaluation plan.
7. Rollout roadmap.
8. Executive presentation outline.

## Required architecture

```mermaid
flowchart TB
    Personas[Personas] --> Experiences[Copilot, Scout, Studio, custom apps]
    Experiences --> Agents[Agent runtime]
    Agents --> IQ[Microsoft IQ]
    IQ --> Work[Work IQ]
    IQ --> Fabric[Fabric IQ]
    IQ --> Foundry[Foundry IQ]
    IQ --> Web[Web IQ]
    IQ --> Controls[Security, governance, evaluation]
```

## Evaluation rubric

| Area | Excellent |
| --- | --- |
| Business alignment | Scenarios map to measurable outcomes. |
| Architecture | Multi-pillar, secure, observable, and scalable. |
| Retrieval | Source-specific, permission-aware, cited, and evaluated. |
| Governance | Clear ownership, approvals, risk tiers, and monitoring. |
| Communication | Executives and engineers can both understand the design. |

