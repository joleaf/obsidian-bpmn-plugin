# Changelog

All changes to this plugin are listed here.

## 8.0.1 (2026-12-14)

### Updated

- Bump bpmn-js to 18.33.1

## 8.0.0 (2026-08-29)

### Breaking Change

- Support only Obsidian >= 1.15.0

### Fixed

- Fixed ESLint issues in eslint-plugin-obsidianmd.
- Fixed the BPMN popup positioning so it now appears beside the BPMN element.

### New

- Autocomplete for the code block parameters (`url`, `height`, `opendiagram`, `showzoom`, `enablepanzoom`, `zoom`, `x`, `y`, `forcewhitebackground`) while typing inside ```bpmn blocks
- New command "Insert / Edit BPMN code block": create or edit a code block from a popup, with a `*.bpmn` file selector
- New command "Create BPMN": creates a new `*.bpmn` file in the vault and opens it in the modeler (same as the "New BPMN" ribbon icon)
- Show a readable error message when importing a `*.bpmn` file fails

## 7.5.0 (2026-08-28)

### Updated

- Bump bpmn-js to 18.25.1

### Fixed

- Fix CSS url import #208

## 7.4.0 (2026-06-12)

### Fixed

- Keyboard shortcuts (e.g. `e` edit, `r` replace) now work inside Obsidian: the diagram canvas is focused when the mouse enters it, so bpmn-js receives key events

### New

- Added the bpmn-js "create/append anything" feature: press `a` to append a new node to the selected element, `n` to create a new node (both open a searchable popup menu)

### Updated

- Bump bpmn-js-token-simulation to 0.39.3: 0.38.x imports the removed default export of ids v3, which breaks the esbuild bundling on a fresh install
- Bump bpmn-js to 18.18.0

## 7.3.3 (2025-10-06)

### Updated

- Bump bpmn-js to 18.7.0

## 7.3.2 (2025-02-27)

### Updated

- Bump bpmn-js to 18.3.2

## 7.3.1 (2024-12-24)

### Updated

- Bump bpmn-js to 18.1.2

## 7.3.0 (2024-11-16)

### Updated

- Bump bpmn-js to 18.0.0

## 7.2.0 (2024-07-10)

### New

- Sketch visualization

### Updated

- Bump bpmn-js to 17.9.0

## 7.1.1 (2024-03-29)

### Fixed

- Fixed #75: Clearing of the BPMN modeler view

## 7.1.2 (2024-04-29)

### Updated

- Bump bpmn-js to 17.5.0

## 7.1.0 (2024-02-25)

### New

- Heatmap for token simulation

### Updated

- Bump bpmn-js to 17.0.2

## 7.0.0 (2024-02-05)

### New

- Grid for the BPMN modeler
- Minimap for the BPMN modeler
- Settings are sorted now

## 1.2.0 (2024-01-30)

### New

- Color picker for BPMN elements

### Fixes

- Fixes the scroll problem in the modeler

## 1.1.0 (2024-01-26)

### New

- Token Simulation

## 1.0.0 (2024-01-26)

### Updated

- Bump bpmn-js to 16.3.2

## 0.9.3 (2024-01-01)

### Updated

- Bump bpmn-js to 16.3.0

## 0.9.2 (2023-11-01)

### Updated

- Bump bpmn-js to 15.0.0

## 0.9.1 (2023-10-21)

### Updated

- Bump bpmn-js to 14.2.0

## 0.9.0 (2023-10-21)

### Updated

- Bump new versions
- New icons
- Optional add the Zeebe property panel

## 0.8.0 (2023-09-26)

### Updated

- Update bpmn-js to 14.0.0
- New icons

### Fixed

- #6 - Plugin changed CSS of the new obsidian properties feature

## 0.7.1 (2023-08-22)

### Updated

- Load css from node module

## 0.7.0 (2023-08-17)

### New

- Add "Export to SVG" (#5)

### Updated

- Update bpmn-js to 13.2.2
- Update colors in dark mode

## 0.6.1 (2023-05-21)

### Updated

- Update bpmn-js to 13.1.0

## 0.6.0 (2023-02-21)

### New

- Update bpmn-js to 11.4.2
- #3 Autosave on exit editor
- #4 Add an option to disable pan and zoom when embedding a diagram

## 0.5.0 (2023-01-01)

### New

- Modeler: Add Undo & Redo button
- New file: Instant open the new created file in the modeler
- Properties panel for BPMN modeler

### Changed

- Optimize logging

## 0.4.0 (2022-12-31)

### New

- Ribbon actions for creating a new empty BPMN file

### Changed

- Use obsidian parseYaml

## 0.3.2 (2022-12-25)

### Changed

- Update bpmn-js version 11.0.5 -> 11.1.0

## 0.3.1 (2022-12-09)

### Added

- Adapt the background to the current theme (#2)

## 0.3.0 (2022-12-09)

### Added

- Basic functionality for editing BPMNs inside Obsidian (#1)

## 0.2.0 (2022-12-03)

### Added

- Zoom buttons
- Option to enable/disable the zoom buttons

### Changed

- Use YAML instead of JSON to configure the bpmn viewer

### Fixed

- el.win, instead of "window"

## 0.1.2 (2022-11-14)

### Added

- Base functionality to view BPMN
- Config with JSON
