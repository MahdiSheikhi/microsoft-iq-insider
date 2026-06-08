# Security

![Security hero image](../../assets/images/readme/docs-security.svg)

## Concept

Security for Microsoft IQ systems combines identity, permissions, source isolation, data protection, prompt/tool safety, monitoring, and incident response.

## Why it matters

Agents can retrieve sensitive context and perform actions. Security must be built into the context pipeline, not added after generation.

## Architecture

```mermaid
flowchart TB
    User[User] --> Entra[Microsoft Entra ID]
    Entra --> Agent[Agent]
    Agent --> Policy[Policy decision]
    Policy --> Retrieval[Scoped retrieval]
    Retrieval --> Sources[Sources]
    Sources --> Labels[Sensitivity labels and ACLs]
    Agent --> Audit[Audit and telemetry]
```

## Components

- Authentication and authorization.
- Delegated permissions and application permissions.
- ACL-preserving indexing.
- Sensitivity labels.
- Data loss prevention.
- Prompt injection defenses.
- Tool allow lists.
- Monitoring and alerting.

## Use cases

- Preventing cross-user data leakage.
- Blocking unapproved outbound messages.
- Preserving row-level security in semantic models.
- Separating public web retrieval from private data.

## Best practices

- Use least privilege.
- Filter by permissions before retrieval.
- Treat external content as untrusted.
- Do not send private data to public web tools.
- Use human confirmation for outbound communications.
- Log source IDs, not full sensitive content, when possible.

## Labs

Add a security threat model to the capstone project.

## References

- Microsoft Entra ID.
- Microsoft Purview.
- Microsoft Defender.
- Azure AI content safety and responsible AI guidance.

## Summary

Secure Microsoft IQ systems enforce permissions before context reaches the model and before tools perform actions.

## Knowledge check

1. Why is post-generation filtering insufficient?
2. What is ACL-preserving indexing?
3. How can prompt injection enter a retrieval system?

