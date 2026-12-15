# Contributing and Maintenance

[Home](Home) · [Testing and Diagnostics](Testing-and-Diagnostics) · [Roadmap](Roadmap)

KeyFlow is a proprietary project. Contributions and use must be authorized by the repository owner.

## Development workflow

1. Read AGENTS.md and the repository's architecture and domain specifications.
2. Identify the contract and owner affected by a proposed change.
3. Keep local preview behavior distinct from the institutional target architecture.
4. Add or update automated tests when changing compilation, validation or rendering behavior.
5. Run the engine and diagnostic checks.
6. Update implementation status and document outstanding limitations.
7. Obtain the required review before merging or activating external effects.

Use fictional test fixtures. Do not include secrets, personally identifying responses, external credentials or confidential datasets in source or diagnostic reports.

## Definition changes

- Reuse stable field IDs when semantics stay identical.
- Introduce a new version or definition when field meaning changes.
- Do not localize identifiers or option keys.
- Separate form-level requirements from consumer-owned business constraints.
- Do not loosen validation silently to make a failing draft pass.
- Preserve historical specifications and distinguish proposed changes from approved contracts.

## Architecture decisions

Keep the domain core independent from visual adapters and publication providers. Avoid executable script payloads in blueprints. Treat AI-generated material as a draft. Keep external integration and deployment effects explicit.

## Documentation maintenance

Update the Wiki with source-backed behavior, version status and reproducible commands. Keep README.md as the starting point for repository operation and docs/IMPLEMENTATION_STATUS.md as the source for implemented scope. Retain historical design documents for context rather than presenting their planned features as current.

## License

All rights reserved. The repository's LICENSE.md governs access, modification, distribution and deployment. Contact the owner through an approved channel for permission.
