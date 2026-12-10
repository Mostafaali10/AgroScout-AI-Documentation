# Sensor Integration & Calibration Protocols

## What you do in this file

**Owner:** Khadeja · **Track:** Embedded · **Sprint 1**

**You do:**
- This track is deferred, and no pack file carries this folder.
- Keep the calibration curves as reference for the three core readings in `I3` (temperature, humidity, soil moisture), and mark leaf wetness and soil temperature as optional, exactly as `I3` does.
- Do not build a risk score on these readings: the sensor-derived risk ratio is `TBD-RISK-01`, with no approved formula (`02-System-Design-Document-SDD/00-overview/scope-and-drivers.md` line 135).
- Keep the rule that sensors are independent of images: no reading is linked to a detection (`OQ-3`, `02-System-Design-Document-SDD/07-adr/ADR-006-telemetry-http-rest.md`).

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/01-integration/contracts/I3-telemetry.md`: the request table.
- `02-System-Design-Document-SDD/00-overview/scope-and-drivers.md` lines 55, 133 and 135.
- `02-System-Design-Document-SDD/07-adr/ADR-006-telemetry-http-rest.md`.

**Done when:**
- The reading list matches the `I3` table field by field.
- No risk formula is presented as decided.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Sensor drivers, calibration formulas, and analog filtering.

## Calibration Specs

Soil moisture calibration curve mapping ADC millivolts to volumetric water content percentage across sand, loam, and clay.
