# Localization and template variables

## Locale overlays

Use `i18n[locale]` as a generic overlay keyed by stable ID. It is not a copy of the canonical structure: arrays are never mirrored as arrays. Do not introduce language-specific field names.

World copy lives in `config.i18n.<locale>`:

```json
{
  "title": "…", "tagline": "…", "introMd": "…", "softRulesPrompt": "…",
  "characters": { "<characterId>": { "name": "…", "title": "…", "description": "…", "role": "…", "intro": "…", "opening": "…" } },
  "initFields": { "<fieldKey>": { "label": "…", "placeholder": "…", "default": "…", "options": ["…", "…"] } }
}
```

`options` follows the canonical option order. World characters have no per-character `i18n` field; write their translations under `config.i18n.<locale>.characters.<characterId>`.

Each installed App translates in its own `config.i18n.<locale>`, where every array of localizable items becomes an object keyed by item `id`. Examples: inventory `lists.<listId>.label` and `lists.<listId>.items.<itemId>.name`; quests `name` and `quests.<questId>.title`; region map `regions.<regionId>.label`; main input `openingSuggestions.<suggestionId>.text`; character stats `template.<statId>.label`.

`validate_world` warns with `incomplete_locale_overlay`, listing the exact paths a locale still lacks, and with `i18n_overlay_shape` when an overlay mirrors an array or sits on a character.

The canonical content can be written in any language. English is not a privileged read path: when an English overlay exists, it must be eligible just like any other locale.

For arrays of localizable objects:

- give every item a stable `id`;
- align overlay entries by `id`, not by translated label;
- preserve identifiers, enum values, URLs, colors, and numeric data;
- localize player-visible names, descriptions, messages, labels, prompts, and suggestions;
- write natural product copy for the locale rather than literal sentence-by-sentence translation.

Treat legacy fields ending in language suffixes as migration debt, never as examples for new content.

Do not treat `config.localization.readyLocales` as proof that translation exists, and do not edit it: WorldOS recomputes it on every write from the overlays actually present, listing a locale only when every world and App slot is written. The owned-world response exposes a read-only `localizationStatus` computed from actual world and installed-App overlays. If it reports missing fields or inconsistent readiness mirrors, how to respond depends on the translation threshold.

Automatic translation into the other supported site languages is earned: WorldOS translates a world once its total play turns reach the site's translation threshold, a site setting that can change at any time; do not assume a fixed number. Below the threshold a world stays single-language, and missing overlays are expected rather than a defect.

- **At or above the threshold, or an official world:** call `request_world_localization` with the exact world version and re-fetch until the repair completes. The request does not publish the world or change its visibility.
- **Below the threshold:** `request_world_localization` is refused. If the creator needs other languages before then, write the overlays yourself in the world's `config.i18n[locale]` and in each installed App's `config.i18n[locale]`, following the rules above. Write them once the canonical copy is final. A later write below the threshold that changes canonical copy keeps a locale only when, in that same write, its overlays are complete and every changed field carries a re-written translation; any other locale is dropped as a whole, world and Apps alike. The write result's `availableLocales` shows which locales remain. Writes that leave canonical copy unchanged keep the overlays.

## Player variables

Use the standard semantic setup fields when appropriate:

- `player_name` for the player’s name;
- `player_persona` for background, identity, or play style.

Reference their values with the template syntax supported by the current WorldOS contract. Give required fields useful defaults and a few clickable options so the Simulation can start without typing.

## Character variables

Give customizable characters a stable ID and, when supported, a readable variable key. Reference the character through its template variable everywhere the character appears:

- world prompt;
- character descriptions and relationships;
- story opening;
- chat names and messages;
- posts and comments;
- action suggestions;
- widget initial data;
- map factions or markers.

Keep the character’s canonical `name` as the default value. Replace references to that name with the variable, not the name field itself.

## Reference integrity

Localization must not change identifiers. After composing every locale, verify that:

- character IDs remain identical;
- author and sender IDs resolve;
- faction `charId` values resolve;
- region and owner IDs resolve;
- localized arrays retain the same stable item IDs;
- template variables are not translated or partially rewritten.
