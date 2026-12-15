# Roadmap

[Home](Home) · [Architecture](Architecture) · [Ecosystem Integration](Ecosystem-Integration)

This roadmap is a proposed sequence for advancing KeyFlow from a local form engine candidate to a qualified shared form infrastructure. It is not a committed release schedule.

## Phase 1 — Qualify the local foundation

- Run the engine and diagnostic suites on the actual Windows and supported development environments.
- Complete browser acceptance on a supported Chromium installation and test keyboard, mobile and accessibility behavior.
- Verify import errors, unsupported constraints, language switching, export and reset behavior.
- Harden registry and blueprint shape validation and add regression tests.
- Define the supported contract version, compatibility policy and review process.

Exit evidence: repeatable tests, documented scope and owner-approved local candidate.

## Phase 2 — Make the renderer reusable

- Formalize the engine interface and rendering adapter contract.
- Implement Facet visual mapping without duplicating canonical design tokens.
- Develop structured authoring and optional advanced definition access.
- Introduce reusable scientific field types only with explicit value schemas and validations.
- Separate display localization from semantic terminology and prepare the diK boundary.

Exit evidence: tested adapter behavior and no change to stable field identities.

## Phase 3 — Integrate the first consumer

- Map selected Katalyse operations to KeyFlow definitions.
- Support authorized object references and validated native payloads through the consumer.
- Exercise create/edit/review and scientific tool inputs across normal and error paths.
- Preserve native authorization, domain validation, revisions and data.

Exit evidence: bilateral consumer acceptance. No live integration is currently claimed.

## Phase 4 — Build the authoritative service

Implement the intended registry, versioning, persistent responses, review desks, access policy, workflow transitions, audit and transactional outbox in a governed backend. Design retention, data classification, migration and recovery before admitting institutional records.

Exit evidence: domain, security and persistence tests plus explicit owner qualification.

## Phase 5 — Expand controlled publications and interoperability

Qualify official Web, PDF and Google Forms adapters; define permissions, provenance, idempotency, receipts and human translation review. Add other ecosystem integrations only under explicit contracts.

Exit evidence: compatible and authorized publication targets, with proper operational and governance controls.

## Prioritization rule

Prefer a small, tested vertical slice over a broad inventory of nominal features. Missing evidence must remain visible. An unimplemented target is a roadmap item, not a completed capability.
