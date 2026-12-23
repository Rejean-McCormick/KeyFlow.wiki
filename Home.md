# KeyFlow

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The 21 December form-workshop HTML adds an accessible local Wormhole navigation entry while remaining a local draft.
>
> **Version/scope: ** 0.1.0 (local declarative form/workflow workshop). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

**Forms that lead somewhere.**

KeyFlow is a multilingual, declarative form and workflow engine designed to provide shared form infrastructure across the kOA Digital Ecosystem.

Instead of maintaining different forms for every language, application and publication channel, KeyFlow separates form identity, structure, language, rendering, validation and lifecycle. A form becomes an entry point to a meaningful process rather than an isolated collection of questions.

> **Implementation status:** KeyFlow 0.1.0 is a local Web preview and engine candidate. It is not a production-ready institutional form, submission or publication system. See [Implementation Status](Implementation-Status).

## Key capabilities

| Capability | Purpose | 0.1.0 status |
| --- | --- | --- |
| Form Blueprints | Declarative form structure | JSON subset implemented |
| Block Library | Compose reusable field groups | Local registry implemented |
| Field Dictionary | Stable field identities and constraints | Local registry implemented |
| Lexicon | Language-specific labels and instructions | Draft French/English examples implemented |
| Form Engine | Compile definitions and validate answers | Implemented for supported types |
| Web Adapter | Interactive preview and local test export | Implemented, browser acceptance pending |
| Workflow Engine | Govern formal state transitions | Designed; not implemented |
| Response Hub | Persist institutional submissions | Designed; not implemented |
| Publishing Engine | Generate official Web/PDF/Google Forms outputs | Designed; not implemented |

## Start here

- [Quick Start](Quick-Start): run the application and explore the measurement example.
- [User Guide](User-Guide): compose and test a form.
- [Form Blueprints](Form-Blueprints): author a declarative definition.
- [Block Library](Block-Library) and [Field Dictionary](Field-Dictionary): reuse and validate fields.
- [Engine API](Engine-API): integrate the reusable JavaScript module.
- [Testing and Diagnostics](Testing-and-Diagnostics): verify the implementation.
- [Roadmap](Roadmap): understand the next stages.

## Design principles

1. **One canonical structure, multiple representations.** Language and output format do not define a form's identity.
2. **Reuse before duplication.** Fields and blocks have stable machine-readable identifiers.
3. **Declarative definitions, not executable scripts.** A blueprint describes what to render and validate.
4. **Progressive disclosure.** Ordinary users work with structured fields; technical definitions remain available to authors.
5. **Explicit authority.** Human approval, authorization, publication and execution must be distinguishable from preview and draft validation.
6. **Evidence before maturity claims.** Local tests do not establish institutional, security, accessibility or production qualification.

## License

KeyFlow is proprietary software. All rights reserved. Consult the repository's LICENSE.md for the governing terms.
