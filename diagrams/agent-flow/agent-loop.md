# Agent Flow

```mermaid
stateDiagram-v2
    [*] --> Plan
    Plan --> Retrieve
    Retrieve --> Reason
    Reason --> Act
    Act --> Observe
    Observe --> Plan
    Reason --> Respond
    Respond --> [*]
```

