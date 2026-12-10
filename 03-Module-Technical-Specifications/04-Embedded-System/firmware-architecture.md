# Firmware Architecture (FreeRTOS & Embedded Linux)

## What you do in this file

**Owner:** Khadeja · **Track:** Embedded · **Sprint 1**

**You do:**
- This track is deferred, and no pack file carries this folder.
- Keep the task list below as reference for the node firmware, and align it with `I3`: read the sensors, sleep, send over HTTP REST, retry on the next cycle.
- Mark the LoRa telemetry task out: there is no LoRa link in v1 (`02-System-Design-Document-SDD/07-adr/ADR-006-telemetry-http-rest.md`).
- Do not design the firmware in this round. The embedded round has not opened, and the node work waits on it.

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/01-integration/contracts/I3-telemetry.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-006-telemetry-http-rest.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-002-telemetry-camera-drone.md`: the payload schema.

**Done when:**
- The task list matches the `I3` cadence.
- No radio other than Wi-Fi is named as part of the design.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Dual-core task allocation, watchdogs, and state machine transitions.

## Firmware Design

ESP-IDF FreeRTOS tasks: Task_SensorRead (10Hz), Task_PowerManage (1Hz), Task_LoRaTelemetry (Event-driven).
