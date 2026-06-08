# Lab 03: Foundry IQ Enterprise RAG

![Lab 03 Foundry IQ hero image](../../assets/images/readme/labs-lab03-foundry-iq.svg)

## Concept

Build a production-style enterprise RAG design using knowledge bases, multi-source retrieval, and agentic retrieval.

## Prerequisites

- Azure AI Foundry project or equivalent design environment.
- Approved sample documents.
- Defined evaluation questions.

## Exercise A: Build enterprise RAG

1. Inventory sources and owners.
2. Classify documents by sensitivity and authority.
3. Define chunking and metadata rules.
4. Create an index or knowledge base design.
5. Write retrieval prompts and citation requirements.
6. Test against golden questions.

## Exercise B: Multi-source grounding

1. Add a structured source such as Azure SQL.
2. Add a document source such as SharePoint or files.
3. Add a semantic source such as Fabric IQ where applicable.
4. Define how the agent chooses sources.

## Exercise C: Agentic retrieval

1. Start with an ambiguous question.
2. Let the retrieval planner ask follow-up source queries.
3. Stop when evidence is sufficient.
4. Produce an answer with evidence trace.

## Validation

- Unsupported answers are blocked or marked insufficient evidence.
- Citations point to authoritative sources.
- Retrieval traces can be reviewed.

## Knowledge check

1. What is retrieval planning?
2. How does source federation differ from one vector index?
3. What metrics should be used for retrieval quality?

