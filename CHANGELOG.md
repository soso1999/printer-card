# Changelog

## 1.0.8 — 2026-12-03

- Add an optional waste ink tank sensor to the maintenance section and visual editor.
- Display the sensor reading with its original unit.

## 1.0.7 — 2026-10-25

- Replace external license/version badge images with text links in the HACS documentation.
- Document installation directly from the official HACS catalog.
- Publish the corrected README with a new release because HACS reads documentation from the installed/latest release ref.
- No changes to card behavior or configuration.


## 1.0.6 — 2026-10-20

- Added official HACS validation for the dashboard catalog submission.
- No changes to card behavior or configuration; existing setups remain compatible.

## 1.0.5 — 2026-10-15

- Repository cleanup: editable `src/` sources now match the current 13-entity distribution.
- Maintenance supplies are consistently represented as belt, fuser, drum and laser throughout source, editor, demo and documentation.
- Updated tests for all 13 entity fields and unit handling.
- Restored GitHub Actions checks and tag-based release publishing.
- Updated README, HACS instructions and validation notes to match the published repository.
- No configuration migration is required.

## 1.0.2 — 2026-10-05

- Added optional remaining-life displays for belt unit, fuser unit and laser alongside the existing drum display.
- Added a dedicated maintenance-supplies section to the visual editor.
- Maintenance values retain their sensor units, such as percentages or remaining pages.
- Page-counter values are displayed without redundant units.

## 1.0.1 — 2026-10-05

- Erkannte Statusmeldungen werden nur einmal angezeigt; die zusätzliche Rohtextzeile entfällt.
- Englische Sensoreinheiten `page`/`pages` erscheinen auf Deutsch als „Seiten“.

## 1.0.0 — 2026-10-05

- Generic printer card with ten optional entity assignments and a visual editor.
- Vertical CMYK cartridges, configurable toner warning and print animations.
- Configurable status and tray patterns with German/English defaults.
- Theme-aware layout, entity detail events and reduced-motion support.
- HACS-ready distribution, build, tests, demo and GitHub workflows.

> Note: GitHub releases v1.0.3 and v1.0.4 exist in the release history. This changelog records the user-facing changes that are documented in the repository and release notes.
