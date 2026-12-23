# Implementation Status

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** KeyFlow continues to own shared declarative form infrastructure and its validation workflow, not the consumer’s business approval or identity authority. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


[Home](Home) · [Roadmap](Roadmap) · [Testing and Diagnostics](Testing-and-Diagnostics)

## Version 0.1.0 — local candidate

The original repository snapshot of 15 December 2026 contained a detailed architecture specification but did not attest an executable publishing engine. The rebuilt repository implements a first small local slice without replacing the intended institutional architecture.

| Area | Implemented | Not established |
| --- | --- | --- |
| Blueprint import | JSON 1.0 subset, basic structural checks | YAML and complete historical schema coverage |
| Block and field library | Local JSON registry, reuse and inline blocks | Shared persistent management, pinned version resolution, general overrides |
| Lexicon | Draft French/English example, label lookup and fallback | Reviewed translations and live diK |
| Web renderer | Local structured fields, composition and test export | Complete browser and accessibility qualification, official Facet adapter |
| Validation | Supported field types, unique fields, options and simple bounds | Advanced conditions, computed expressions, complex objects, domain-specific rules |
| Workflow | Basic status declaration check | Persistent transitions, review and execution |
| Responses | Local validation and explicit test download | Official submissions, Response Hub, PostgreSQL, durable audit |
| Publication | Local preview and JSON download | Official Web, PDF, Google Forms |
| Security | Scope-limited loopback preview; no dynamic script execution | Authentication, institutional authorization, production security and privacy controls |
| Scientific fields | Numeric measurement, stable unit choices and non-negative uncertainty | Unit conversion, matrices, tables and authorized reference selectors |
| Ecosystem | Documented integration direction | Actual Katalyse, Facet, diK, Spek or IK adoption |

The current runtime accepts a supported subset of the historic documents. Target specifications remain authoritative for future design and must not be presented as proof that their features are deployed.

## Verified scope

Engine and diagnostic tests passed in the delivery environment and the ephemeral local HTTP smoke test passed. The repository was tested as an extracted directory and the lack of Git caused one diagnostic warning.

The browser scenario could not be completed because the test environment did not have its Chromium binary. Windows behavior, accessibility conformance, security certification, translation quality and live consumer integration were not qualified.

## Source of truth for this status

- docs/IMPLEMENTATION_STATUS.md — implementation scope.
- docs/VALIDATION_LOCAL.md — recorded delivery verification.
- README.md — current local operating instructions.
- docs/historical/ — preserved historical material.
- docs/00-overview/, docs/01-architecture/, docs/02-domain/, docs/05-ai-integration/ and docs/10-adr/ — product and target design specifications.

Reconcile this Wiki after changes to code, tests or owner decisions. No release or institutional approval is implied by this documentation.
