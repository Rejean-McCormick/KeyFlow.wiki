# Workflow and Publication

[Home](Home) · [Validation and Governance](Validation-and-Governance) · [Implementation Status](Implementation-Status)

A form is intended to lead into a process. KeyFlow's target architecture separates draft authoring, institutional submission, human review, authorization, execution and publication.

## Workflow declaration

A blueprint can declare an illustrative lifecycle:

```json
{
  "workflow": {
    "id": "WF-SCI-001",
    "initial_status": "draft",
    "statuses": ["draft", "submitted", "in_review", "approved"]
  }
}
```

In 0.1.0, the compiler checks that the initial state belongs to a unique status list when a workflow declaration is supplied. It does **not** execute these transitions, persist status changes, assign reviewers or approve records.

## Target lifecycle

```mermaid
flowchart LR
    A[Draft] --> B[Submitted]
    B --> C[Received / In review]
    C --> D[Approved]
    C --> E[Changes requested / Refused]
    D --> F[Authorized execution]
    F --> G[Closed / Archived]
```

This diagram describes possible future workflow concepts, not a universal enforced state machine. Actual transitions must be defined and authorized for each institutional process.

Approval and execution are separate. Form acceptance must not imply that an external action has already occurred.

## Publication targets

| Target | Status |
| --- | --- |
| Web | Local draft preview implemented; official publication not implemented |
| JSON | Explicit local blueprint and test-response downloads |
| PDF | Planned projection adapter |
| Google Forms | Planned projection adapter |
| Response Hub | Planned authoritative response storage and lifecycle management |

An external target in a declaration can generate a warning; it never launches a publication in this release.

## Future reliability requirements

- Explicit authorized commands and revision control.
- Consistent status definitions and state-transition rules.
- Independent authorization and review.
- Durable response storage and auditable provenance.
- Idempotent publication and transactional outbox processing.
- Traceable external receipts, retries and failure reconciliation.

These are design requirements rather than evidence of delivered services.
