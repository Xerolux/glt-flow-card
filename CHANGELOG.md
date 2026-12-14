# Changelog

## 1.3.0 - 2026-12-14

- Support and verify against Home Assistant **2026.12.2** (minimum supported release **2026.11.0**, Python ≥ 3.14.2).
- Migrate the Companion test harness and immutable Docker HA artifact lanes from the retired `pytest-homeassistant-custom-component` package to the official `pytest-homeassistant` package (`2026.11.0` minimum / `2026.12.2` current).
- Add official Home Assistant Marketplace `categories` (`hubs_protocols.building_automation`, `climate`, `energy`) to `custom_components/glt_flow_card/manifest.json` and validate them during HACS/Marketplace staging.
- Modernize the Companion backend for Home Assistant 2026.11+: `async_setup_entry` and `async_unload_entry` follow the `-> None` convention, `GltFlowCardOptionsFlow` uses HA's native `self.config_entry` without legacy shims, and `diagnostics.py` reads the integration version dynamically from `manifest.json`.
- Use Home Assistant's `hass.formatEntityName` helper (with `friendly_name` and `entity_id` fallback) in `entityExportPayload` and `autoMapEquipment`, exposed as `GLTFlowCardSDK.formatEntityDisplayName`.
- Add `--ha-icon-size` alongside `--mdc-icon-size` on card icons for Home Assistant 2026.12+ frontend token compatibility, and fix broken placeholder/empty-table template strings in the designer, simulation dialog and maintenance dialog.
- Upgrade all internal build, documentation and test dependencies (`@playwright/test` 1.66.0, `@zip.js/zip.js` 2.27.0, `axe-core` 4.14.1, `esbuild` 0.28.2, `js-yaml` 5.6.0, `marked` 18.4.1, `pytest-homeassistant` 2026.12.2) with verified SHA-512/SHA-256 provenance records.
- Fix the Windows `fileURLToPath` path bug in `tools/apply-v100.mjs` and read the documentation site badge version dynamically from `package.json`.

## 1.2.0 - 2026-10-29

- Localize non-numeric entity states through Home Assistant's state formatter, including recorded states during replay. Preserve explicit attribute text, numeric formatting and unavailable-state fallbacks.
- Update the transitive build dependency `fast-uri` to 3.1.8 to remove the URI authority parsing vulnerability, and synchronize the lockfile package version.
- Render on demand: a published `hass` object that changes nothing the render reads — none of the configured entities, the locale, the user, or the theme mode — no longer triggers a full shadow-DOM rebuild. The fingerprint lives in a pure, unit-tested module (`src/v100/render-signature.mjs`) and is exposed as `GLTFlowCardSDK.renderSignature`.
- Status colours follow the Home Assistant theme's light/dark mode (`appearance.status_colours`, default `auto`), instead of answering only the operating system's `prefers-color-scheme` — a dark dashboard theme on a light machine no longer shows OS-tuned status colours. `system` restores the previous behaviour, and the standalone designer keeps the OS fallback.
- Status pills use the shared, contrast-measured status palette instead of separate hardcoded colours.
- Move the Python lane to 3.14 (Home Assistant 2026.10 requires Python ≥ 3.14.2): CI gates, the parity interpreter resolution (`python3.13` still accepted), and the test harness pin `pytest-homeassistant-custom-component` 0.13.375 against Home Assistant 2026.10.4. The Companion suite passes 735 tests against that release.

## 1.1.3 - 2026-09-27

- Resolve overlapping canvas overlays: pipe value labels and datapoint chips now relocate out of collisions with equipment boxes, slots and each other (measured live: 12 collisions → 0 on a production iDM dashboard).
- Stop cropped equipment content: boxes grow with header plus field rows, keeping the configured height as a minimum.
- Keep overlay text readable when the canvas is zoomed out with an optional counter-scale (`ui.label_scale`, default auto, capped 1.15x).
- Add `canvas.viewport_height: "fit"` so the viewport follows the plant content instead of the browser window (measured 0.59x → 0.85x zoom on a 1270px dashboard).
- New layout logic lives in a pure, unit-tested module (`src/v100/label-layout.mjs`); placement is render-only and never rewrites project configuration.

## 1.1.2 - 2026-09-13

- Prevent misleading heat-flow animation by supporting additional `flow.requires` gates such as compressor state or measured power.
- Present equipment without an authoritative state signal neutrally instead of marking it active.
- Fit schematic views to their visible engineering content for larger, more readable plant diagrams.
- Add browser regressions for combined flow gates, truthful unmeasured status and content-aware fitting.

## 1.1.1 - 2026-09-11

- Improve mobile layouts, readable dialogs, keyboard focus, touch targets and online designer toolbars.
- Deduplicate concurrent panel reads, bound loading time and clean up rendering when cards disconnect.
- Restore Recorder trend series with selectable entities, timestamps, units and explicit coverage gaps.
- Fix first shared project creation, revision tracking and lossless entity-format round trips in the HA designer.
- Fix Companion frontend resource registration and ship local GLT brand icons for Home Assistant 2026.3+.
- Clarify card versus Companion installation, resource setup, upgrades and the offline designer's scope in German and English documentation.
- Add behavioral regressions for panel loading, project saves, mobile YAML editing, Recorder data and release packaging.

## 1.0.0 - 2026-08-31

- Professional operational-state engine for Auto/Manual/Local/Remote/Fault/Warning/Lock/Interlock/Maintenance/communication/quality/command states.
- Rich equipment control panels with Companion-enforced roles and audited service execution.
- Alarm lifecycle 2.0 with conditions, hysteresis, delay, acknowledgement/comment, shelving, history and notifications.
- Server-side weekly schedules and report snapshots.
- Semantic site/building/floor/system model, automatic HA entity mapping and parametric component profiles.
- 250+ professional symbol variants, intelligent ports and obstacle-aware orthogonal routing.
- CAD layer tools, lasso, align/distribute, Z-order, Copy/Paste and minimap.
- Drill-down, historian aggregation/deadband, simulation and commissioning diagnostics.
- Energy, work orders, reports, remote Home Assistant sites and plugin SDK.
- Schema v1 migrations, .gltproject bundles, project diff, optimistic revisions and project locks.
- Companion Config Flow, i18n foundation, accessibility/kiosk/widescreen support and 2,000-object engineering tests.


## 0.4.0 - 2026-08-31

- YAML round-trip import/export with js-yaml and unknown-key preservation in the project object.
- Project library, autosave, version history and reusable component/sub-plant templates.
- Optional Home Assistant companion backend for cross-device project/template storage and server-side audit metadata.
- Multi-selection groups and group movement.
- Orthogonal automatic routing linked to equipment endpoints.
- Alarm/message panel with optional acknowledgement service.
- Viewer/operator/designer access roles and control confirmation.
- Audit log for project, YAML, control, alarm and report actions.
- Maintenance asset view with operating hours, service interval, due date, documents and parts metadata.
- Multi-site overview and site filtering.
- Trend+ multi-axis analytics, min/max/average, power-to-energy integration, previous-24h comparison and CSV export.
- CSV and printable/PDF reports.
- GitHub Pages site, hosted online editor, Wiki source pages and sponsorship metadata.
- New README screenshots for Neo 2030, HA Designer and Clean.


## 0.3.0 - 2026-08-31

- Added Neo 2030 visual system while keeping Clean and Classic SCADA modes.
- Added runtime style switch and designer appearance selector.
- Added 50+ component/symbol variants across heating, hydraulics, ventilation, cooling, energy and sensors.
- Added Home Assistant native entity pickers with domain filtering throughout the drag-and-drop designer.
- Added live card preview inside the designer.
- Added Lovelace YAML generation and one-click copy.
- Added symbol-aware rendering and a new Neo 2030 iDM example.


## 0.2.0 - 2026-08-31

- Replaced the basic form editor with a full professional drag-and-drop GLT designer.
- Component palette for heat pumps, tanks, pumps, fans, valves, heat exchangers, boilers, AHUs, zones, meters, custom images and data points.
- Drag, resize and keyboard positioning with optional grid snapping.
- Editable media paths with draggable routing points and animated medium colours.
- Per-view data-point placement for schematic ↔ plant-photo localization.
- Property inspector for entities, dimensions, labels, images, media properties and KPIs.
- Add image views from the editor; configure background image, fit and overlays.
- Undo/redo, duplicate/delete, zoom/fit and responsive editor layout.
- Editor keeps YAML compatibility and custom image/SVG support.

## 0.1.0 - 2026-08-31

Initial public alpha.

- Modern configurable GLT/BMS canvas for Home Assistant.
- Animated media paths with configurable plant equipment and live data points.
- Pan, zoom, mouse/touch drag and pinch zoom.
- Multiple schematic/image views.
- Per-view data-point positioning for switching between schematic and plant photo.
- Custom image equipment and positioned value slots.
- Home Assistant History-based replay mode with timeline and autoplay.
- Multi-select trend diagram.
- Customer-specific KPI strip.
- iDM-oriented example configuration.
- Basic visual editor for global card options.
- HACS metadata and validation workflow.
