# Bill of Materials (BOM)

## What you do in this file

**Owner:** Khadeja · **Track:** Embedded · **Sprint 1**

**You do:**
- This track is deferred: `growly-module-specs-v1/README.md`, "Deferred out of this round" puts the embedded track and the ESP32 node out of this round by the product owner's decision on 2026-12-10. No pack file carries this folder.
- Keep the table current with what was actually bought, not with a proposal. The prices you collected are SCRUM-8, and a wrong price here is quoted in a plan.
- Mark the rover rows out of scope (Raspberry Pi CM4, Sony IMX477): the v1 image source is the phone camera (`I6`, `ADR-008`), and the drone path is TBD (`OQ-02`).
- Keep the ESP32-S3 rows and the sensor rows: they are the node that `I3` describes.

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/01-integration/contracts/I3-telemetry.md`: the whole file.
- `02-System-Design-Document-SDD/01-integration/contracts/I6-field-camera.md` and `01-Product-Requirements-Document-PRD/02-Scope/open-questions.md`: `OQ-02`.
- `02-System-Design-Document-SDD/07-adr/ADR-002-telemetry-camera-drone.md`: the part that still stands (the payload schema and the node key).

**Done when:**
- Every line is marked in scope (node) or out (rover, drone).
- Every price carries the source you collected it from.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Component lists, manufacturer part numbers, suppliers, and cost estimates.

## Core Components

| Item | Component | Model / MPN | Cost (USD) |
| :--- | :--- | :--- | :--- |
| 1 | Compute Module | Raspberry Pi CM4 4GB/32GB | $65 |
| 2 | Microcontroller | ESP32-S3-WROOM-1 | $4.50 |
| 3 | Camera Sensor | Sony IMX477 12MP HQ Cam | $50 |
| 4 | GPS Module | u-blox NEO-M8N | $18 |
| 5 | Environmental Sensor | SHT35 Temp/Humidity | $9 |
| 6 | Soil Moisture | Capacitive Soil V2.0 | $3 |
