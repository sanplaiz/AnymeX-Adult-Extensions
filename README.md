# AnymeX Adult Extensions

A personal, dual-language extension repository for AnymeX / Mangayomi-compatible
extension runtimes.

## Development layout

- `javascript/` — JavaScript source implementations.
- `dart/` — Dart source implementations.
- `model/` — shared metadata and repository-generation helpers.
- `catalog/` — generated catalogue outputs.
- `docs/` — development and compatibility notes.

## Important compatibility note

AnymeX community repositories commonly publish separate catalogues for anime
(`anime_index.json`) and manga (`index.json`). Some repository variants also
publish a compact `index.min.json`. Do not assume that `index.min.json` is a
universal import format: generate it using the schema and conventions expected
by the exact AnymeX APK version being used.

Before adding an extension, verify the current app's source type, metadata
fields, and runtime API against the upstream AnymeX extension guides.

## Source policy

Only add sources for lawful content that you are authorized to access and
index. Clearly mark adult-oriented sources with the runtime's NSFW metadata
flag. Do not include content involving minors, non-consensual material, or
unlawfully distributed material.

## Repository setup

1. Create a GitHub repository.
2. Upload this directory's contents.
3. Add source implementations under the appropriate language and media type.
4. Add catalogue entries only after validating each extension in AnymeX.
5. Enable GitHub Pages if you want a hosted catalogue URL.
6. Test the hosted catalogue URL in AnymeX before sharing it.

## Upstream references

- AnymeX extensions: https://github.com/MewtwoOP1/anymex-extensions
- JavaScript guide: https://github.com/MewtwoOP1/anymex-extensions/blob/main/CONTRIBUTING-JS.md
- Dart guide: https://github.com/MewtwoOP1/anymex-extensions/blob/main/CONTRIBUTING-DART.md
- Runtime bridge: https://github.com/RyanYuuki/AnymeXExtensionRuntimeBridge
