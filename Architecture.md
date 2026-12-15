# Architecture

[Home](Home) · [Engine API](Engine-API) · [Implementation Status](Implementation-Status)

KeyFlow is designed around a domain core independent of delivery channels. The target architecture is a modular monolith with explicit application and adapter boundaries. The 0.1.0 candidate implements a smaller dependency-free vertical slice.

## Current architecture (0.1.0)

```mermaid
flowchart TD
    A[Local JSON blueprint] --> C[Engine compiler]
    B[Local field, block and translation registry] --> C
    C -->|Accepted compiled model| D[Web preview]
    C -->|Errors and warnings| E[Author feedback]
    D --> F[Typed answer values]
    F --> G[Engine validation]
    G -->|Errors| D
    G -->|Valid test data| H[Explicit JSON download]
```

The Python launcher serves static assets. It is not an application API, authorization provider, workflow service or persistence layer.

| Path | Responsibility |
| --- | --- |
| launcher.py / KeyFlow.bat | Local-only Web preview launch |
| web/engine.mjs | Blueprint compilation, translation lookup and validation |
| web/app.mjs | Browser interaction, composition, input projection and export |
| web/index.html, web/style.css | Local preview shell and provisional visual style |
| web/registry.json | Sample field dictionary, blocks and translation catalog |
| web/sample.json | SCI-001 example blueprint |
| tests/engine.test.mjs | Engine behavior tests |
| tests/browser_smoke.py | Optional browser scenario |
| docs/ | Historical target specifications and current implementation evidence |

## Target architecture

```mermaid
flowchart TD
    U[Author and respondent interfaces] --> S[Application services]
    S --> K[KeyFlow domain core]
    K --> R[Registry and version model]
    K --> W[Workflow and submission model]
    K --> L[Lexicon and review policy]
    S --> P[(Authoritative persistence)]
    S --> O[Transactional outbox and audit]
    S --> A[Publishing adapters]
    A --> WEB[Web]
    A --> PDF[PDF]
    A --> GF[Google Forms]
```

This is a **design direction**, not a description of deployed modules. Persistent storage, durable workflows, institutional security, outbox processing and official publication are not implemented in 0.1.0.

## Authority boundaries

- KeyFlow owns form structures, field identity and form-specific presentation/validation declarations.
- A consumer retains authority over its native domain contracts, permissions and business rules.
- A renderer projects a definition; it is not a source of institutional approval.
- An exported response is data, not authorization to commit it elsewhere.
- External formats should remain projections of the canonical structure rather than independently edited originals.

## Design rationale

Stable IDs separate values from wording. Reusable definitions reduce divergence among forms. Declarative interpretation avoids arbitrary script execution. Keeping renderer code separate enables future Facet styling and other adapters without changing form semantics.

The historical architecture documents under docs/01-architecture/ and docs/02-domain/ describe broader targets; docs/IMPLEMENTATION_STATUS.md describes the implemented subset.
