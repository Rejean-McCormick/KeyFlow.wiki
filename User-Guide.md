# User Guide

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The owner’s package identifies version 0.1.0 and the web header explicitly labels the workshop as Brouillon local. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


[Home](Home) · [Quick Start](Quick-Start) · [Form Blueprints](Form-Blueprints)

## The primary workspace

The local application brings composition and response preview together. It does not require an ordinary respondent to edit JSON.

The 0.1.0 workspace includes:

- A form header showing the current form identity and draft status.
- A language selector for the form's declared locales.
- A list of selected blocks, with a removal control.
- A selector for eligible unused blocks from the local registry.
- The rendered, structured form.
- Response validation and explicit local export.
- An advanced definition editor and JSON import/export for authors.

The application shell itself is currently primarily French; some messages or controls remain English. The form labels are localized through translation keys. An English form locale is not a complete English application localization.

## Import a form

1. Choose **Importer JSON** (Import JSON).
2. Select a supported JSON Form Blueprint (at most 1 MiB through the file picker).
3. KeyFlow compiles the definition and displays errors or warnings.
4. A successful import replaces the current draft and clears existing answers.

Unsupported fields, duplicate identifiers or unresolved blocks can prevent compilation. A failed import does not replace the previously accepted model.

## Compose the form

The bundled registry includes two example blocks:

| Block | Contents |
| --- | --- |
| science.measurement | Measurement name, value, unit and standard uncertainty |
| science.method | Optional method and observations |

Remove an existing block or add an unused registry block. At least one block must remain. Removing a block removes its associated answers; changing the form language retains values.

The registry is currently a local JSON file, not a multi-user catalog editor. New reusable block definitions are authored in that registry. Inline block definitions can be authored through the advanced blueprint editor.

## Validate and export

Enter fictional values and choose **Vérifier la saisie** (Validate response). Errors are shown next to the corresponding field when a matching field is rendered. The form remains a draft; duplicate clicks do not create official submissions.

A successful check makes **Exporter la saisie de test** (Export test response) available. The downloaded JSON contains the form ID, active locale, validated values and status local_test.

Example:

```json
{
  "form_id": "SCI-001",
  "locale": "en",
  "values": {
    "measurement_name": "Synthetic temperature",
    "measurement_value": 23.4,
    "measurement_unit": "unit.celsius",
    "standard_uncertainty": 0.2
  },
  "status": "local_test"
}
```

The response contains stable option keys, not translated option labels. Numeric responses remain numbers.

## Advanced definition

Open **Définition avancée** (Advanced definition) to inspect or edit the JSON, then choose **Vérifier et appliquer** (Check and apply). Export the blueprint separately if you want to retain the form definition.

Loading the sample, resetting responses, applying a new blueprint or closing/reloading the page can discard unsaved work. No persistent server-side registry or response store exists in this version. Export work before replacing the current draft. No official approval, publication or workflow transition is performed.

## Appropriate use

Use the preview for form design, validation experiments, demonstrations and integration development. Do not collect personal, confidential, sensitive or operational data in this prototype.
