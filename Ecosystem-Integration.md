# Ecosystem Integration

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The header link opens the local Wormhole launcher separately with noopener/noreferrer. It does not execute a workflow, select an account or publish form data. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


[Home](Home) · [Engine API](Engine-API) · [Multilingual Architecture](Multilingual-Architecture)

KeyFlow is intended to provide reusable form infrastructure across the kOA Digital Ecosystem. Integration must preserve explicit ownership and avoid replacing application-specific contracts with a general form renderer.

| System | Proposed relationship | Current status |
| --- | --- | --- |
| KeyFlow | Canonical form definition, composition and form-level validation | Local engine subset |
| kOA Facet | Visual design and common UI components | Adapter planned; current preview has provisional local styles |
| diK | Semantic terminology and multilingual references | Logical relationship; no live adapter |
| Katalyse | Scientific workbench consuming structured forms | Proposed consumer; not integrated |
| Spek | Editorial/export realization where required | Proposed integration |
| Interaction Kernel (IK) | Contract-governed exchanges where explicitly adopted | No adopted runtime link in this candidate |
| LevelUpDiag-KeyFlow | Independent evidence-based local diagnostics | Implemented separately |

## Katalyse integration direction

Katalyse's native schemas, security, business validations, execution, revisions and storage must remain authoritative for Katalyse operations. KeyFlow should not become a second scientific database or a replacement for the Katalyse backend.

A future adapter should:

1. Read the authoritative native contract and identify allowed commands.
2. Map supported form fields and blocks to the native data shape without silently dropping required constraints.
3. Obtain authorized references through the consumer, not by asking users to edit raw identifiers.
4. Render typed fields using a qualified Facet adapter.
5. Validate and translate entered values into the exact native payload.
6. Submit the payload through the existing authenticated consumer API only when the user explicitly acts.
7. Display the real response, state, errors and next available action.

The same form identity should remain stable across languages. Unit conversion, matrix structures, repeatable records and semantic selectors require explicit contracts.

## Adoption gates

- Pin the KeyFlow candidate and consumer revisions.
- Define each field mapping, value unit, scope and ownership.
- Preserve consumer-side authorization and validation.
- Test successful, invalid, denied and unavailable operations.
- Test language switching and existing data preservation.
- Verify UI rendering and accessibility without claiming conformance prematurely.
- Obtain owner acceptance before activating external integrations.

The current release does not change Katalyse or any other ecosystem repository. Integration remains a design and qualification activity.
