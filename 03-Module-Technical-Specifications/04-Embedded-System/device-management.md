# Device Management & OTA Firmware Updates

## What you do in this file

**Owner:** Khadeja · **Track:** Embedded · **Sprint 1**

**You do:**
- This track is deferred, and no pack file carries this folder.
- Keep the OTA and secure-boot material as reference only: no requirement asks for OTA in v1, and nothing in the SDD describes it.
- Write down the one open question that touches v1: how a retained node is reactivated (`OQ-10`, `02-System-Design-Document-SDD/00-overview/scope-and-drivers.md` line 62). The route is TBD, and it is a Backend decision as much as an embedded one.
- Keep the pairing fact: `POST /fields/{id}/sensor-nodes` takes the `hardware_id` from the QR code, and a duplicate returns `409 NODE_ALREADY_PAIRED` (D-14).

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/00-overview/scope-and-drivers.md` lines 62 and 90.
- `02-System-Design-Document-SDD/01-integration/contracts/I3-telemetry.md`.
- `02-System-Design-Document-SDD/03-api/openapi.yaml` lines 1136 to 1377.

**Done when:**
- OTA is marked out of v1.
- `OQ-10` is written down as the open node question.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Secure boot, A/B partition updates, and remote diagnostic telemetry.

## OTA Mechanism

Dual-partition OTA with automatic rollback on boot failure; cryptographic signature check before firmware flashing.
