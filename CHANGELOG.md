# Changelog

All notable changes to **Passable Appliance Card** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.9.0] - 2026-12-31

### Added
- **Grid Outage & SPAN Breaker Shed Alert Chips**: Automatically watches `binary_sensor.power_grid_status` (configurable via `grid_status_entity`) and derives sibling `switch.span_panel_<slug>_breaker` switches from matched power/current sensors, showing `Outage · Breaker Shed` (`danger`) when shed during an outage or `Outage · Auto-Start Paused` (`warning`) for laundry remote-start states.

## [2.8.3] - 2026-12-21

### Changed
- **Single-Line Footer Strip**: Updated `.app-footer-strip` to stay on a single horizontal row with horizontally scrollable chips and a compact `Controls ›` link so the Command Center link no longer wraps onto a second line.

## [2.8.2] - 2026-12-09

### Changed
- **Refrigerator Hot Water Dispenser Labels**: Removed Keurig / K-Cup branding and coffee icons from the refrigerator card view, summary chips, and Command Center popup in favor of standard Hot Water Dispenser labels and icons (`mdi:water-thermometer-outline`), while preserving GE SmartHQ switch auto-discovery.

## [2.8.1] - 2026-12-07

### Fixed
- **UTF-8 Character Encoding**: Restored clean UTF-8 symbols (degree signs, bullets, dashes, arrows, and icons) after a double-encoding regression in the previous release.

## [2.8.0] - 2026-12-07

### Changed
- **detail_mode-Aware Alert Chips (`alert_layout`)**: Added `alert_layout` (`auto` | `strip` | `compact` | `badge`) to individual appliance unit tiles and hero summary header, preventing mid-column chip wrapping and locking height in `popup` mode.

## [2.5.0] - 2026-12-01

### Changed
- **Material 3 Expressive (M3E) Design Overhaul**:
  - Added full `--m3-*` Material 3 Expressive surface, accent, shape, spring motion, state-layer, and focus-ring token system in `:host` while preserving all graphical SVG appliance chassis and Café copper cuff details.
  - Upgraded `ha-card`, summary strip, unit tiles, inline drawer rows, telemetry cards, and modal sections to M3 surface container hierarchy (`--m3-surface-low` / `--m3-surface` / `--m3-surface-high` / `--m3-surface-highest`) and `color-mix()` semantic accents, replacing `#fff` fallbacks.
  - Moved the Command Center modal `.close-button` (`40×40px` circle) to the leading left side of `.popup-header`, unified the dialog/sheet surface (`--m3-surface-high`, `28px` radius, `--md-sys-elevation-level3`, no border), replaced hardcoded `backdrop-filter: blur(3px)` with `--ha-dialog-scrim-backdrop-filter`, and added missing `@keyframes ha-popup-*` and `.closing` rules so `_closeModal()` animates cleanly on desktop and mobile (`28px 28px 0 0` bottom sheet with `32×4px` drag handle).
  - Added expressive `:active` corner-radius morphing and spring transitions across buttons, pills, chips, tabs, steppers, and selects, upgraded `28–30px` icon buttons to `34–36px`, added `getGridOptions()`, `:focus-visible` focus rings, `@media (prefers-reduced-motion: reduce)`, and M3 token styling in the Visual Editor.

## [2.3.1] - 2026-11-26

### Fixed
- **Freezer, Oven & K-Cup Setpoint Accuracy**: Fixed `_getTargetTemp()` rejecting `0°F` and negative freezer setpoints (`-6°F` to `0°F`), added dedicated `_getFridgeSetpoints()` (falling back cleanly to `sensor.*_temperature_setting_freezer`/`fridge`), and fixed `"Off"` ovens (`attributes.temperature = 0`) and idle Keurig K-Cup dispensers showing phantom `170°` / `90°` setpoints.
- **Additional Parameter Consistency Fixes**: Fixed missing burner labels (`Element undefined`) when dashboard YAML omits `label`, displayed active oven setpoints alongside cavity temps on the main range doors & LCD, fixed summary `rings` mode oven selection, surfaced active Navien `RECIRCULATING` chip + `timer.water_heater_recirc_cooldown` + `sensor.water_heater_power`, initialized Smart Hose manual runtime from `manual_preset_runtime`, and removed fake `"35° / 0°"` unavailable fallback.
- **Induction Cooktop Geometry & SyncBridge**: Rebuilt the Café `CHS950P2M1S1` stovetop as a proportional `<svg viewBox="0 0 360 224">` eliminating overlapping burners and aligning symmetric `SyncBurners` bridge lines cleanly tangent to the left elements, plus upgraded the 6-knob oven control bezel with live status readout.

### Changed
- **Passable Dropdown Controls**: Replaced cluttered pill rows with unified Passable dropdown selectors (`.passable-select-row`) for Oven Modes, Smart Hose Modes, Sound/Tone settings, and Multi-Appliance Hub switching, alongside 3-column quick temp presets and icon transport buttons for LG ThinQ Laundry.

## [2.3.0] - 2026-11-26

### Added
- **Summary & Multi-Appliance Hub Mode**: Added `display_mode: "summary"` supporting both single appliances and consolidated `appliances: [...]` hubs with summary strip, model-accurate SVG thumbnails, `hero`/`rings` layouts, expandable telemetry trays, quick footer chips, and a swipeable 3-tab Command Center popup with unit switching.
- **SPAN Panel Power Auto-Discovery**: Automatically discovers SPAN Panel power (`W`), current (`A`), and net energy (`kWh`) sensors for the Refrigerator, Induction Range, and Dryer.
- **LG ThinQ Laundry Command Center**: Added an interactive 3-tab Laundry popup (`Washer`, `Dryer`, `Care & Power`) with `select.*_operation` cycle controls, Remote Start readiness guard, `number.washer_delayed_start` stepper, finish ETA countdown, and `sensor.washer_cycles` Tub Clean reminder (`>= 30` cycles).
- **Missing Hardware Telemetry**: Exposed Refrigerator ice bucket status & bidirectional K-Cup toggle, Oven remote-enabled/timers/cooktop syncs, Navien burner modulation % + cumulative gas + live `input_number.water_heater_recirc_interval` + error codes, and Orbit B-hyve device mode + fault detection.

### Fixed
- **Oven Light Toggle Bug**: Fixed `select.*_light` toggling using `select.select_option` (`Off` / `High`) instead of `homeassistant.toggle`.
- **Smart Hose Valve Services & History**: Fixed valve service calls to `valve.open_valve` / `valve.close_valve`, fixed `STOP WATERING` active button label, and parsed `pool_zone_history` `run_time` / `consumption_gallons` attributes instead of hardcoded fallbacks.
- **Navien Fake Timeline Removal**: Replaced placeholder barcodes and static timestamps with real HA 24-hour history for `switch.water_heater_hot_button`.
- **Performance & Scroll Lock**: Added `shouldUpdate` entity filtering, local `ha-panel-lovelace` Lit extraction, and popup scroll-lock.

## [2.2.2] - 2026-10-02

### Changed
- **Popup & Tab Harmonization**: Aligned active tabs and theme-adaptive steppers with `passable-vehicle-card` and `passable-hvac-card`.
