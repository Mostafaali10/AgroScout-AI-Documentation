# GPS & RTK Localization Integration

## What you do in this file

**Owner:** Khadeja · **Track:** Embedded · **Sprint 1**

**You do:**
- This track is deferred. The GPS question that matters in v1 is the phone's: the location is recorded at capture time and bound to the detection (`02-System-Design-Document-SDD/01-integration/contracts/I6-field-camera.md`). No GPS module is part of v1.
- Mark the RTK and sub-meter claims out: no requirement asks for them, and the drone path that would need them is TBD (`OQ-02`).
- Keep this file as material for the deferred drone path only, where the GPS source is still open: EXIF or a telemetry log.

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/01-integration/contracts/I6-field-camera.md`: the whole file, including the last section on the drone.
- `01-Product-Requirements-Document-PRD/02-Scope/open-questions.md`: `OQ-02`.
- `02-System-Design-Document-SDD/07-adr/ADR-008-camera-mobile-primary.md`.

**Done when:**
- The file states that v1 takes GPS from the phone.
- No RTK claim is presented as a decision.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

u-blox NEO-M8N NMEA sentence parsing and sub-meter RTK positioning.

## Positioning Performance

Standard GPS provides 1.5m accuracy; RTK rover mode achieves 2.5cm centimeter-level positioning for autonomous furrow navigation.
