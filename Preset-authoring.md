# Preset authoring

The maintained implementation guide is [docs/preset-authoring.md](https://github.com/GanapathySubramaniam/Nimbus-UI-Studio-Lab/blob/main/docs/preset-authoring.md). The catalog contains original descriptive archetypes, not official company design systems.

## Contract

`TokenPreset` has a stable ID, descriptive name, family, rationale, density, preferred theme and complete light/dark token sets. Tokens cover color, font categories, typography, spacing, shape, elevation and motion durations/easing. The catalog and compiler are pure modules; the current renderer uses an explicit-style adapter.

## Contribution gates

1. Follow GOAL.md section 10's archetypes without copied company design files, logos or proprietary font assets.
2. Supply both themes and validate with `validateTokens` before serialization. Arbitrary CSS and general third-party token import are not supported.
3. Pass `auditTokens`: 4.5:1 normal text and 3:1 control/focus boundaries; Accessible Default and High Contrast Max have a 7:1 text gate. Inspect geometry, density and hierarchy as well as colors.
4. Run catalog, adapter and migration tests, then the full workspace check. Inspect desktop and narrow-screen Token Studio and forced-color/reduced-motion behavior.
5. Preserve existing project snapshots. Catalog seed changes require an explicit migration that leaves user libraries and projects intact.

## Exports and limits

CSS uses `--nimbus-<group>-<kebab-key>` variables in the fixed `.nimbus-theme` scope. JSON uses DTCG 2025.10 typed leaves where applicable and explicit Nimbus extensions for application metadata. DTCG supports duration and cubic-bezier types; triggers and animation bindings are a separate Nimbus schema.

Token downloads are theme foundations, not a complete widget stylesheet or application export. System fonts can vary by operating system. Passing token contrast checks is not whole-widget accessibility certification. Native components and canvas/export pixel comparison are the next milestone.
