# Block Library

[Home](Home) · [Form Blueprints](Form-Blueprints) · [Field Dictionary](Field-Dictionary)

A block is an ordered group of related fields. It expresses a reusable unit of form composition, not an application module, workflow stage or new independent source of record.

## Local registry format

The current registry is web/registry.json. Its blocks array holds reusable definitions such as:

```json
{
  "block_id": "science.measurement",
  "title_key": "block.science.measurement.title",
  "fields": [
    {"field_id": "measurement_name"},
    {"field_id": "measurement_value"},
    {"field_id": "measurement_unit"},
    {"field_id": "standard_uncertainty"}
  ],
  "status": "draft",
  "version": "1.0"
}
```

A blueprint reuses the definition by adding:

```json
{"id": "science.measurement", "reuse_existing": true}
```

The compiler resolves fields from the local field dictionary. Reuse does not duplicate the definition or grant permission to change its meaning.

## Reuse rules

- Keep block IDs stable.
- Use reusable fields when their meaning is the same.
- Group fields that belong together in a task.
- Keep labels separate from field structure.
- Do not include the same field ID multiple times in one compiled form; the current engine rejects duplicates across blocks.
- A registry field reference supports a local required-value declaration. General block overrides, conditions and pinned version resolution are not implemented.
- Do not use a hidden or conditional field to evade essential consent or domain rules.

## Available blocks

| Block | Fields | Status |
| --- | --- | --- |
| science.measurement | measurement_name, measurement_value, measurement_unit, standard_uncertainty | Draft example |
| science.method | method_note | Draft example |

The registry is edited as source JSON. The Web preview can add or remove registered blocks from the current draft; it is not a persistent catalog management UI.

## Proposed scientific expansion

The following are **future design candidates**, not existing blocks:

- science.dataset — tabular measurements and metadata.
- science.matrix — numeric arrays.
- science.reference — authorized reference selection.
- science.evidence — evidence and provenance.
- science.instrument — instrument and calibration references.
- science.validation — criteria and results.
- engineering.bom — bill of materials.
- engineering.tolerance — dimensions and tolerances.

These extensions require explicit value schemas, constraints, renderer behavior and consumer-specific authority rules. A standardized unit key does not imply that units are interchangeable or converted automatically.

## Target lifecycle

Draft → review → validated → active → deprecated → archived.

The historical design describes this controlled lifecycle; version and status metadata in the local registry do not implement approval or enforcement of the complete lifecycle.
