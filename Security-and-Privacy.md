# Security and Privacy

[Home](Home) · [Validation and Governance](Validation-and-Governance) · [Testing and Diagnostics](Testing-and-Diagnostics)

## Current trust boundary

KeyFlow 0.1.0 is a single-user development preview bound to 127.0.0.1 by its Python launcher. It is not a network-facing institutional service.

The local preview:

- Serves static Web resources from the Web directory.
- Disables directory listing and sends a restrictive content security policy.
- Uses explicit JSON imports and exports.
- Does not execute declarative code or send external publication requests.
- Refuses fields or blocks marked with unsupported non-normal sensitivity in the known preview declarations.

These controls reduce the prototype's scope. They do not establish a comprehensive security model, sandbox, production isolation or privacy compliance.

## Safe operating rules

- Use fictional, non-confidential information only.
- Do not expose the launcher to public networks or deploy it behind a public reverse proxy.
- Import only trusted, bounded draft definitions and registries.
- Do not treat a hidden field or UI validation as authorization.
- Review JSON downloads before sharing; downloaded files are ordinary files and are not encrypted by KeyFlow.
- Do not put secrets or institutional records into test fixtures, registry files or diagnostic outputs.
- Keep proprietary documentation within authorized repository access.

No official response storage, authentication, access control, encrypted persistence, institutional audit system or data retention policy is implemented in this local release.

## Future security architecture

The target system must explicitly design and test actor identity, authorization, data classification, consent, retention, deletion, export permissions, isolation, audit, external credential handling and secure publication.

Consumer-owned domain operations must be protected by the consumer's own backend. A successful KeyFlow compilation or answer validation does not prove permission to act.

## Reporting problems

Record the tested version, environment, minimal fictional reproduction and relevant error path. Do not include confidential answers, tokens or real credentials. Use the repository owner's authorized reporting channel.
