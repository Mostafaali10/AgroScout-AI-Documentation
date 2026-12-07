# UX/UI Design & Research: how this folder relates to the SDD

**Status**: reference material, not a specification. Written 2026-12-03.

This folder was produced before the SDD was settled, and every file in it carried the line `Status: Approved Baseline`. **That line is the folder's own claim.** No approval from the product owner, the team, or any review exists for it, and none was ever recorded. It is removed from every file, so nobody reads it as a decision.

## The rule

1. **The PRD and the SDD are the only sources for what the app does.** A screen, a state, a flow or a word in this folder carries no weight against either of them.
2. **This folder is useful for one thing: visual style.** Colour, spacing, type, component shape, and the general feel of a screen are what a designer should take from here. Behaviour is not.
3. **Where this folder and the SDD disagree, the SDD wins and this file is wrong.** No reconciliation was attempted screen by screen, because the folder was outside the review that produced the SDD and the PRD. `06-cross-cutting/ui-behaviour.md` in the SDD is the settled answer for the states, the words and the screens the PRD leaves open.

## Conflicts found in the 2026-12-03 review

These four are enough to show why the folder cannot be followed as written. They are not the only ones: they are the ones a reviewer verified by reading the file.

| File | What it says | What the project decided |
| :-- | :-- | :-- |
| `05-Screen-Specifications/live-monitoring.md` | "Low-latency rover camera feed" | There is no live stream and no rover. Monitoring shows captured stills and sensor readings (`FR-MON-03`, `ADR-008`) |
| `05-Screen-Specifications/farm-map.md` | Mapbox, with Satellite, NDVI and Disease Heatmap layers | The map is `flutter_map` on OpenStreetMap tiles, free, with no NDVI and no satellite layer (`ADR-007`, the free-only constraint). Field boundaries are polygons drawn in the app (`FR-MAP-01`) |
| `05-Screen-Specifications/settings-profile.md` | BLE device scanner for pairing, offline cache clear | A node is paired by scanning the QR code on its enclosure, over the Backend, not over BLE (`FR-MON-06`). The cache is not a user-facing control (`FR-SETT-03`) |
| `05-Screen-Specifications/ai-assistant.md` | Audio dictation input, tool execution chips | The chat takes text and one attached detection, with no voice input and no tool chips in v1 (`FR-AGT-02`, I5) |

## What to do with it

Keep the folder for style. Do not delete it: the wireframes and the design system still save work. If a designer wants to update it to match the SDD, that is a new task with the SDD open beside it, and the "Approved Baseline" line does not come back until the product owner actually approves it.
