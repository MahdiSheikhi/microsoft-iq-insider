# Retrieval Data Flow

```mermaid
flowchart LR
    UserQuestion --> IntentClassification --> SourceSelection --> Retrieval --> Reranking --> EvidencePackage --> GroundedAnswer --> Audit
```

