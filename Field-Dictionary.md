# Field Dictionary

[Home](Home) · [Block Library](Block-Library) · [Validation and Governance](Validation-and-Governance)

The field dictionary separates stable semantics from local wording. A field identifier represents a data concept; a translation key represents how that concept is displayed.

## Example

```json
{
  "field_id": "standard_uncertainty",
  "type": "number",
  "label_key": "field.standard_uncertainty.label",
  "description": "Standard uncertainty",
  "sensitivity": "normal",
  "owner": "science",
  "status": "draft",
  "version": 1,
  "required_by_default": true,
  "min_value": 0
}
```

This is a registry field definition. Inline blueprint fields use an id and can declare required directly. Metadata such as owner, status and version does not grant authority in the current local runtime.

## Supported field types

| Type | Value shape and preview behavior |
| --- | --- |
| text | Non-empty string if supplied; short text input |
| textarea | Non-empty string if supplied; multiline input |
| email | String with basic email format checking |
| phone | Text; no full telephone validation |
| date | Calendar date string, YYYY-MM-DD |
| datetime | Local date/time string; no timezone authority or complete temporal semantics |
| number | Finite JSON number |
| integer | Finite integer |
| boolean, checkbox | Boolean |
| consent | Boolean; required consent must be true |
| select, radio | One declared option key |
| multi_select, checkbox_group | Unique array of declared option keys |
| display | Presentational only; excluded from answers |
| hidden | Literal string default; supplied value must match |

## Constraints

- required / required_by_default: boolean.
- min_length / max_length: non-negative integer bounds on string length.
- min_value / max_value: finite numeric bounds.
- options: stable unique option keys, e.g. unit.celsius.
- label_key: required for rendered field semantics; help_key may refer to supporting text.
- default_value: literal value; hidden fields specifically require a string default.

Only supported constraints should be relied upon. The 0.1.0 engine is not an exhaustive JSON Schema implementation, and some accepted metadata such as placeholder_key is not fully rendered by the preview.

## Validation and security semantics

Unknown response fields are rejected. Display fields cannot carry responses. Optional empty values are omitted. Numeric strings are not silently coerced into numbers. Required boolean false is distinct from unaccepted required consent.

The prototype implements basic date/email validation and does not establish domain correctness, identity, clinical quality, safety, or authorization. Hidden values are not security controls; consumer-side checks remain necessary.

## Not yet implemented

File and signature types, computed formulas, complex repeating object groups, nested tables, matrix editing, semantic reference resolvers, advanced conditional rules and domain-specific validation adapters require new implementation and tests. They must not be advertised as existing runtime features.

## Governance

Do not repurpose stable IDs silently. Version or deprecate definitions when semantics change. Preserve response meaning across localization and rendering targets. Review sensitivity, ownership and validation in the authoritative field catalog before enabling institutional collection.
