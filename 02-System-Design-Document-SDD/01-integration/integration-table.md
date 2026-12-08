# Integration Table (I1-I11)
Status: Draft    Owner: Backend lead + one representative per track    Version: 0.1
PRD refs: `01-Product-Overview/system-flow.md`, FR-CAM-03, FR-MON-01..05, CAP-AI-01..05, FR-AGT-01..05, FR-REP-01..05

## Purpose

This is the table that fixes who talks to whom, and about what. Every arrow in D2 that crosses a track boundary has an ID here and one owner. Nothing becomes Confirmed unless the PRD confirms it.

## The table

| ID | From | To | Protocol | Payload | Owner | Status | PRD refs | Contract |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| I1 | App (sync queue) | Backend (Image Ingestion API) | REST/HTTPS | image + GPS + timestamp + client UUID | Flutter | Confirmed (phone). Drone: TBD (I7) | FR-CAM-01..03, FR-SYNC-04, NFR-REL-02 | [I1](contracts/I1-image-ingestion.md) |
| I2 | Backend | App | REST polling (decision 2026-12-01) | status + result + map markers + latest sensor readings | Backend | Confirmed (content) / Resolved (delivery: polling) | FR-MON-04, FR-MAP-02, CAP-AI-04, FR-SYNC-03 | [I2](contracts/I2-results-delivery.md) |
| I3 | ESP32 Node | Backend (Telemetry API) | HTTP REST POST every 5 to 15 minutes (decision 2026-12-01) | temperature, humidity, soil moisture (plus optional) | Embedded | Resolved (OQ-3, OQ-6) | CAP-IOT-01/02/05, FR-MON-01/05 | [I3](contracts/I3-telemetry.md) |
| I4 | Backend (worker) | AI Service | internal (TBD) | image to label + confidence + bbox | AI | Confirmed (model TBD) | CAP-AI-01..03, CAP-AI-05 | [I4](contracts/I4-ai-inference.md) |
| I5 | Backend | AI Agent | internal (TBD) | question + farm context + attached detection and image to reply | AI | Confirmed | FR-AGT-01..05, NFR-SAFE-01/02, NFR-USE-01 | [I5](contracts/I5-ai-agent.md) |
| I6 | Field Camera (phone camera, primary) | Backend (via the App, same as I1) | REST/HTTPS | images + location at the moment of capture | Flutter + Backend | Resolved (OQ-1) | OQ-1, FR-MON-03 | [I6](contracts/I6-field-camera.md) |
| I7 | Drone image files | App or Backend | TBD | images (plus the drone's own GPS from EXIF or a telemetry log, not the phone's GPS) | Backend / Flutter | TBD | OQ-2, FR-CAM-01 | None (TBD) |
| I8 | App | Map Provider | `flutter_map` + OpenStreetMap tiles (decision 2026-12-01) | map tiles | Flutter | Resolved (OQ-7) | OQ-7, FR-MAP-01 | ADR-007 (no contract: tiles come from outside the system) |
| I9 | App | Backend | REST/HTTPS | auth (including password reset), farms/fields, members, missions, history, analytics, chat, sensors (pairing, editing and removing nodes) | Backend | Confirmed | FR-FRM-*, FR-MSN-*, FR-HIST-*, FR-ANL-*, FR-SETT-*, FR-AGT-* | [I9](contracts/I9-core-api.md) |
| I10 | Backend | App (Reports) | REST (file) | PDF | Backend | Confirmed | FR-REP-01..05 | [I10](contracts/I10-reports.md) |
| I11 | Backend | App (Notifications) | TBD (candidate: FCM) | signal + deep link, in both languages, no farm data | Backend + Flutter | Capability decided, transport and event list TBD (OQ-09) | FR-SETT-05 | [I11](contracts/I11-notifications.md) |

## What was settled on 2026-12-01 and what is still proposed

| ID | Status | Which ADR |
| :-- | :-- | :-- |
| I3 | Settled: HTTP REST POST every 5 to 15 minutes, no MQTT | ADR-006 |
| I6 | Settled: the phone camera is primary, path App to Backend to App | ADR-008 |
| I7 | **Still TBD.** The drone needs its own GPS source. If the drone will send to the Backend directly, I7 splits off | ADR-008 |
| I8 | Settled: `flutter_map` with OpenStreetMap | ADR-007 |

## Contract rules (from the playbook)

1. Every contract has one owner.
2. There is a JSON example for success and for errors.
3. There is a version (currently 0.1.0 for all of them).
4. Any change goes past the consumer before it is merged.
5. The status does not become Confirmed unless the PRD confirmed it. What Mostafa settled on 2026-12-01 is written as Resolved, not Confirmed, and the ADRs were accepted by the owner on 2026-12-08 (ADR-002 and ADR-004 stay partly Superseded).

## Track sign-off (stage 2)

Exit condition: every track signs off on the I's that belong to it. Nobody has signed yet.

| Track | The I's it owns | Signature |
| :-- | :-- | :-- |
| Flutter | I1, I2, I7, I8, I9, I10, I11 | not yet |
| Backend | I1, I2, I3, I4, I5, I7, I9, I10, I11 | not yet |
| AI | I4, I5 | not yet |
| Embedded | I3, I6 | not yet |

## Open TBDs

I7 (the drone), the internal protocol for I4 and I5, and the whole notification decision set behind I11 (OQ-09). The polling period for the detection result.

## Related ADRs

ADR-001..009.
