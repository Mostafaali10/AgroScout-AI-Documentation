# Embedded System & Scouting Rover Hardware Overview

## What you do in this file

**Owner:** Khadeja · **Track:** Embedded · **Sprint 1**

**You do:**
- This track is deferred, and no pack file carries this folder. The two archetypes below are not what v1 describes.
- Mark the rover out: the v1 image source is the phone (`02-System-Design-Document-SDD/01-integration/contracts/I6-field-camera.md`, `ADR-008`), and the drone path is TBD (`OQ-02`).
- Keep the fixed station as the node shape: the ESP32 node sends its readings over HTTP REST every 5 to 15 minutes (`I3`, `02-System-Design-Document-SDD/07-adr/ADR-006-telemetry-http-rest.md`).
- Keep the cost reality in view: the project has zero budget, so any hardware line here is something the team already bought or can buy cheaply (SCRUM-8).

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/01-integration/contracts/I3-telemetry.md`.
- `02-System-Design-Document-SDD/01-integration/contracts/I6-field-camera.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-006-telemetry-http-rest.md`.

**Done when:**
- The file describes the node only.
- The rover is marked out, with the reason.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Autonomous scouting rover, edge camera pod, and field environmental station.

## Hardware Archetypes

1. **Scouting Rover**: All-terrain 4WD robotic platform with Raspberry Pi CM4 and Sony IMX477 camera.
2. **Fixed Solar Station**: ESP32-S3 sensor hub monitoring soil moisture, leaf wetness, and solar radiation.
