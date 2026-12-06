# Changelog

All notable changes to the ME007YS ESPHome component.

## v1.2.1 — 2026-12-06

### Changed
- The component lives in `components/me007ys/`, the folder ESPHome looks in by default, so `source: github://jcamm3/esphome-me007ys-sensor@main` works without a `path`.
- README follows the shared layout for jcamm3 ESPHome projects and documents every option; the install snippet no longer has a `YOUR_GITHUB_USERNAME` placeholder.
- The example uses the GitHub source.

## v1.2.0 — 2025-08-11

### Added
- `raw_mm` diagnostic sensor to expose raw millimeter frames after checksum verification.
- `raw_mm_policy` option:
  - `all` — publish every valid-checksum frame (default)
  - `valid_only` — publish only when in-range; NaN on too_close/too_far
- Robustness controls:
  - `guard_cm` — ignore band above `min_valid_cm`
  - `max_step_cm` — drop unrealistic single-frame jumps
  - `require_consecutive` — require N similar frames before publish

### Changed
- Upper bound handling simplified: distance ≥ `max_valid_cm` → publish NaN + `too_far` (no `too_far_behavior`).
- README updated with synced inches example (Option A).
