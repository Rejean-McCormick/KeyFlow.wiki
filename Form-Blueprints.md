# Form Blueprints

[Home](Home) · [Block Library](Block-Library) · [Field Dictionary](Field-Dictionary)

A Form Blueprint is a declarative description of a form. It can be authored by a human or generated as a draft by an AI assistant. It is not executable code and does not publish a form merely by being imported.

## Example: reuse the scientific registry

```json
{
  "blueprint_version": "1.0",
  "blueprint_type": "form",
  "form": {
    "id": "SCI-001",
    "domain": "science",
    "title_key": "form.SCI-001.title",
    "description_key": "form.SCI-001.description",
    "status": "draft"
  },
  "languages": {
    "source": "fr",
    "targets": ["en"]
  },
  "blocks": [
    {"id": "science.measurement", "reuse_existing": true},
    {"id": "science.method", "reuse_existing": true}
  ],
  "workflow": {
    "id": "WF-SCI-001",
    "initial_status": "draft",
    "statuses": ["draft", "submitted", "in_review", "approved"]
  },
  "publishing": {"targets": ["web_form"]},
  "translations": [
    {
      "key": "form.SCI-001.title",
      "fr": "Fiche de mesure",
      "en": "Measurement record",
      "status": {"fr": "draft", "en": "draft"}
    },
    {
      "key": "form.SCI-001.description",
      "fr": "Documenter une mesure et son incertitude.",
      "en": "Record a measurement and its uncertainty.",
      "status": {"fr": "draft", "en": "draft"}
    }
  ]
}
```

This illustrative definition corresponds to the bundled sample. French entries are intentional multilingual data, not untranslated documentation.

## Root elements

| Key | 0.1.0 behavior |
| --- | --- |
| blueprint_version | Required; string 1.0 |
| blueprint_type | If supplied, must be form |
| form | ID, domain, title key and draft status required |
| languages | Source locale and target locale array |
| blocks | Ordered array, 1–100 entries |
| translations | Optional entries merged with registry translations; duplicate keys are rejected |
| workflow | Optional declaration; the initial status must belong to a unique status list |
| publishing | Optional targets array; non-Web targets warn and do not execute |
| metadata, ai | Draft provenance declarations; generated content may trigger a review warning |
| fields | Top-level non-empty field declarations are refused; declare them in blocks |

A successful compilation does not approve a blueprint or its translations.

## Inline blocks

A blueprint may instead declare a local block:

```json
{
  "id": "science.operator_note",
  "title_key": "block.science.operator_note.title",
  "fields": [
    {
      "id": "operator_note",
      "type": "textarea",
      "label_key": "field.operator_note.label",
      "required": false,
      "max_length": 500
    }
  ]
}
```

Insert the object in the blocks array and provide matching translation keys. It creates an inline definition, not a server-side reusable registry entry.

## Constraints and errors

- Form and block IDs accept stable letters, numbers, dot, underscore and hyphen, with a leading alphanumeric character.
- Field IDs are lowercase and machine-readable, starting with a letter; subsequent characters may be lowercase letters, digits or underscores.
- Block IDs and compiled field IDs must be unique within the form.
- Currently the compiler checks up to 100 blocks and at most 500 distinct fields; browser import is bounded at 1 MiB.
- Unknown root settings or unsupported field settings can cause errors.
- Conditional, pinned, overridden or review-required block declarations are not executable in this local preview.
- Sensitive fields or blocks are outside preview scope.
- The local compiler supports a subset of the historical specification. YAML, arbitrary scripts, official publishing and production workflow execution are not implemented.

Authoring rules and constraints should be reviewed against the authoritative repository documentation; the current runtime is not a complete schema conformance validator.

## Authoring lifecycle

Draft definition → compile → resolve known blocks and fields → inspect feedback → preview → validate fictional answers → export draft definition or test response.

Formal approval, version publication and submission processing belong to later, governed capabilities.
