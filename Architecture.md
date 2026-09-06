# Architecture

Nimbus v1 is a local design/export application, not an agent runtime. The original protocol/auth/cloud roadmap is a separate backlog.

## Current boundaries

| Area | Responsibility | Boundary |
| --- | --- | --- |
| `packages/application-shell/src/studio` | Editor, project schema, 75 styles, 17 page templates, current shared renderer/exporter | Browser state still uses IndexedDB until M3 |
| `tools/local/database.ts` and `migrations.ts` | Validated project repository, transactional schema and normalized child records | Parameterized SQL; stale revisions rejected; shared library rows survive project deletion |
| `tools/local/server.ts` | Loopback JSON health/project API | Host/Origin validation, body limits, generic errors; no arbitrary file or SQL endpoint |
| `tools/local/start.mjs` and `dev.ts` | Node/dependency preflight, Vite/API lifecycle | One process, canonical paths, cold-transform drain before watcher shutdown |
| Vite configuration | Same-origin API proxy and local file protection | Validate original Host before rewriting; deny `.nimbus` and SQLite files |
| `tokens.ts` and `token-catalog.ts` | Pure token validation, CSS/JSON serialization, contrast auditing and 75 two-theme archetypes | Complete resolved data; no arbitrary CSS execution or third-party token import |
| `token-studio.tsx` and `presets.ts` | Token inspection and bridge to explicit saved widget styles | Existing saved snapshots are not silently remapped; whole-widget fidelity remains M2 onward |
| `viewport.ts` and `viewport.css` | Visual-viewport bounds and responsive editor container | Resize/zoom changes editor chrome, not saved canvas geometry; narrow screens expose panel navigation |

SQLite stores a canonical validated project document and its normalized pages, nodes, overrides, motions, interactions and assets in one transaction. It uses foreign keys, WAL, full synchronous commits and optimistic revisions. Invalid replacements and failed migrations roll back.

Schema tables for shared presets, widget styles, logos and project templates are foundation work. Their complete editor/library flows arrive at later milestones; empty rows are not substitutes for implemented features.

Migration 2 transactionally replaces only built-in preset rows with the original token catalog and both theme sets. Existing projects, user presets, widget styles and logos survive. Reopening schema version 2 is idempotent. Browser project autosave remains IndexedDB until M3; the presence of SQLite does not yet imply browser-to-SQLite autosave integration.

## Export evolution

The current React ZIP includes its local runtime source and assets, but its prototype host uses an iframe. Native `nimbus-ui` React composition is required by the new product contract and remains upcoming. String equivalence and successful compilation are not proof of the required screenshot fidelity across all presets and both themes.

M2 introduces the native Button/Card/Stat foundation and pixel-diff harness. Widget breadth, motion, assets, multi-page interaction and final exports then build on that gate in order. See [Delivery status](Delivery-status).
