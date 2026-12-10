# Sensor Fusion & Disease Risk Scoring

## What you do in this file

**Owner:** Omnia · **Track:** AI-Stack (Computer Vision) · **Sprint 1**

**You do:**
- Do not design this in this round. The pack README defers the sensor-derived risk ratio, and `TBD-RISK-01` records that no approved formula or threshold exists.
- Mark the Bayesian fusion and the 0 to 100 risk score as a proposal with no formula behind it.
- Write down what is settled: sensors are independent of images, and no reading is linked to a detection (`OQ-3`, `ADR-006`).
- If the score comes back, it enters as a change request with agronomic research behind it, and a PRD line first.

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/00-overview/scope-and-drivers.md` lines 55, 133, 135.
- `02-System-Design-Document-SDD/07-adr/ADR-006-telemetry-http-rest.md`.

**Done when:**
- The file says plainly that no risk score is calculated in v1, with `TBD-RISK-01` named.
- No formula, weight or threshold is invented here.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Combining microclimate IoT telemetry with visual foliar symptoms.

## Fusion Algorithm

Bayesian network combining ambient relative humidity, leaf wetness duration, and visual disease detection confidence to calculate a holistic 'Crop Infection Risk Score' (0-100).
