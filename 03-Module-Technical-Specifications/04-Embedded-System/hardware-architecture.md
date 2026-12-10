# Hardware Architecture & Schematic Blueprint

## What you do in this file

**Owner:** Khadeja · **Track:** Embedded · **Sprint 1**

**You do:**
- This track is deferred, and no pack file carries this folder.
- Keep the bus and pinout material as reference for the node, and drop the camera CSI and rover parts: there is no edge camera and no rover in v1 (`02-System-Design-Document-SDD/01-integration/contracts/I6-field-camera.md`, `ADR-008`).
- Check the sensor buses against the `I3` field list, so the node can produce the three core readings.
- Do not present this as an approved design. Nothing here is reviewed, and the pack README defers the whole track.

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/01-integration/contracts/I3-telemetry.md`.
- `02-System-Design-Document-SDD/00-overview/scope-and-drivers.md` lines 34 and 39.
- `02-System-Design-Document-SDD/07-adr/ADR-002-telemetry-camera-drone.md`: the part that still stands.

**Done when:**
- Every bus is tied to a sensor `I3` lists.
- Nothing rover-related is presented as in scope.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

System buses, pinouts, voltage regulators, and peripheral interconnects.

## Bus Architecture

I2C for environmental sensors; SPI for LoRa transceiver; CSI for high-speed camera feed; UART for GPS module.
