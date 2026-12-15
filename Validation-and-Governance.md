# Validation and Governance

[Home](Home) · [Security and Privacy](Security-and-Privacy) · [Workflow and Publication](Workflow-and-Publication)

KeyFlow distinguishes the structure of a form from the validity of an answer and the authority to perform an operation.

## Validation layers

| Layer | Responsibility | 0.1.0 status |
| --- | --- | --- |
| Blueprint structure | Version, required metadata and accepted declarations | Supported subset |
| Registry resolution | Known blocks and fields, unique compiled identities | Implemented locally |
| Response validation | Accepted value types, required values, options and bounds | Supported subset |
| Translation review | Language accuracy and sensitive terminology | Not implemented |
| Domain/business rules | Consumer-specific admissibility and meaning | Consumer responsibility |
| Authorization | Actor, roles, permissions and context | Not implemented |
| Institutional approval | Human review and official transition | Not implemented |

A structurally valid blueprint can still be inappropriate for its intended use. A valid local response can still be rejected by an authorized business system.

## Error and warning handling

Compilation errors block creation of a new accepted preview. Warnings identify limitations or review requirements, such as generated content and unsupported external publication targets. The Web preview displays field-specific response messages when available.

Warnings are not approvals. An unsupported declaration that affects data correctness must not be treated as implemented. The local runtime is a limited reference candidate, not full conformance to the historic specification.

## AI-assisted authoring

AI may propose draft form definitions, label keys, reusable blocks and translation candidates. The proposal must be inspected and compiled. AI output does not acquire approval by being syntactically valid; it cannot execute arbitrary scripts or publish directly.

## Governance target

Future governance must establish explicit owners, revision histories, review roles, approval gates, sensitivity policy, provenance and traceable transitions. A form version should retain its full contract so that historical responses remain interpretable. Publication should be an explicit authorized act.

Until those capabilities exist, use only local synthetic data and treat every export as a working test artifact.
