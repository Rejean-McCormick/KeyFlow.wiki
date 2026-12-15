# Multilingual Architecture

[Home](Home) · [Field Dictionary](Field-Dictionary) · [Ecosystem Integration](Ecosystem-Integration)

Language is a representation, not an identity. KeyFlow separates form structure, field identifiers, stored values and translations.

## Translation entries

```json
{
  "key": "field.standard_uncertainty.label",
  "fr": "Incertitude standard",
  "en": "Standard uncertainty",
  "status": {
    "fr": "draft",
    "en": "draft"
  }
}
```

The example is genuinely bilingual. Translation status remains a draft label; the values are not human-certified.

Recommended key families:

- `form.<form_id>.title` and `form.<form_id>.description`
- `block.<block_id>.title`
- `field.<field_id>.label` and `field.<field_id>.help`
- option keys or explicit option-label translation keys
- workflow status and message keys (target architecture)

## Locale resolution in 0.1.0

The current translate function checks the requested language, then English for a non-English request, then returns the key as an explicit missing label. It returns the resolved text, effective language and status.

The Web preview visually marks English fallback and marks missing labels. It does not create a new translation from a fallback. Translation keys must not be duplicated between registry and imported blueprint.

## Languages and values

Changing the locale changes labels and explanations, not IDs or answers. For example, unit.celsius remains the stored option key in both French and English.

The candidate sample includes French and English draft strings. The shell itself is not fully localized; full locale qualification and broader translation coverage remain follow-up work.

## Ecosystem target

The wider kOA language architecture distinguishes:

1. Application interface locale and local messages.
2. Semantic concepts and terminology, with diK as a prospective authority.
3. Original source and response language.
4. Editorial or grammatical realization.

The documented ecosystem profiles of 6, 14 and 80 languages and configurable broader coverage are design targets, not evidence that KeyFlow 0.1.0 implements or certifies those languages.

A future diK adapter should preserve concept identity, provenance, revision, requested/effective language, policy and status. No live diK integration is supplied in this candidate.

## Human review

Machine-generated translations and AI-authored forms are drafts. Sensitive or institutional language requires appropriate human review. Missing translations should remain identifiable instead of being silently fabricated. Never treat translation quality or a passing engine test as permission to publish.
