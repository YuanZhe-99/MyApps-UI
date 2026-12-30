# Changelog

## 0.1.9 - 2026-12-29

Theme, navigation, profile and settings controls use Flutter's standalone
`material_ui` and `cupertino_ui` libraries. Consumers should use matching
theme types and localization delegates. Keep stored appearance choices and
layout thresholds unchanged. Normalize source paths in the Windows docs check.

## 0.1.8

Generic online API settings primitives: validated endpoint field, obscured secret
field with saved-value placeholder and clear action, connection test status row
and privacy notice banner. All wording, state and network work are caller-owned.

## 0.1.7

Keep compact settings choices horizontal using centered, two-line labels before
vertical fallback. Hide the selected check by default and retain selected semantics.

## 0.1.6

Full-width settings choices, text-scale-aware vertical fallback and shared
icon/title/description rows for appearance and navigation preferences.

## 0.1.5

P5: automatic/selected column resolution, arbitrary region layouts and designed
master/detail panes with separating display features and measured shell bounds.

## 0.1.4

Remove an accidentally tracked Python cache and ignore Python generated files.
Consumers use this corrected P4 release.

## 0.1.3

P4: shared settings sections, segmented and responsive choice controls; common
appearance/navigation ARB catalogs with validation and synchronization tooling.
All four extraction milestones are complete; current contracts live in concept docs.

## 0.1.2

P3: add myapps_profile with profile model/merge, adapter-backed queued repository,
avatar image processing, localized editor and shared avatar/header rendering.
Existing JSON, unique image names, field timestamps and app-independent profiles remain compatible.

## 0.1.1

P2: shared classic/floating navigation and scrollable rails, widget-icon destinations,
actual measured content width, text-scaled rails and stable content placement across
navigation direction, style and resize changes. Routes and preferences remain app-owned.

## 0.1.0

Initial extraction of Material 3 / Expressive theme construction, shared style and
navigation enums, split thresholds, column capacity and row-count algorithms.
Application brand colors, navigation widgets and business constraints stay app-owned.
