# AgroScout AI Documentation

This repository contains product, system, project, testing, UX, research, and template documentation for AgroScout AI.

- `01-Product-Requirements-Document-PRD/` — Product requirements, functional and non-functional specifications, user stories, use cases, and acceptance criteria.
- `02-System-Design-Document-SDD/` — System overview, architecture, data and API contracts, flows, and ADRs.
- `03-Module-Technical-Specifications/` — Reference specifications for AI, Flutter, Backend, and embedded systems.
- `04-Project-Management-Plan/` — Team structure, roadmap, sprint and task planning, risk and change management, and meeting records.
- `05-Testing-Production-Documentation/` — Testing strategy, AI validation, security testing, CI/CD, deployment, operations, backup, and user guides.
- `06-UX-UI-Design-Documentation/` — Design system, wireframes, prototypes, user flows, and screen specifications.
- `07-Research-References/` — Research papers, competitor analysis, references, and research-to-feature mapping.
- `08-Shared-Templates/` — Reusable templates for requirements, features, stories, use cases, tests, tasks, meetings, interfaces, and ADRs.

## Revision history

### r7 (2026-12-03)

The round that closed the app-journey review: 63 gaps, 15 flows, 34 screens.

## What drove it

The review found 14 screens with no definition, 19 steps with no behaviour, 13 states with no treatment, 10 roles that cannot finish their own path, and 7 contradictions between the PRD and the SDD. Five were answered by the product owner on 2026-12-03 (no live stream, "Ask Agro", bilingual, notifications decided, the UX folder). The other 58 were decided with one rule: the simplest answer that removes an undefined requirement rather than inventing a feature.

The record of every one of them is `PRD/11-decisions/decisions-log-r7.md`, one row per gap.

## The five product-owner decisions, applied

| # | Decision | Where it landed |
| :-- | :-- | :-- |
| G57 | The camera takes a photo, the photo is processed, the result comes back. No live stream | `FR-MON-03` rewritten as "Captured Image Presentation, No Live Stream"; `ADR-008` gained decision item 6; `I6` lost its live-stream bullet; `ui-behaviour.md` section 1 (the four states, and what monitoring shows while it waits) |
| G58 | A button "Ask Agro": the detection and the image both go into the chat | `FR-AGT-02` rewritten; `I5` v0.2.0 with the attachment block (1024 px long edge, the stored image reused, no second copy, retention tied to the detection, EXIF stripped); `D7` redrawn; `ChatMessage.attachment` in the API |
| G59 | Bilingual English and Arabic | `NFR-USE-01` moved to Confirmed; the notice became one Backend constant `DISCLAIMER_TEXT` in `ar` and `en`, served in the request language; `detections.disclaimer` and `chat_messages.disclaimer` stopped being columns and the API stopped carrying them |
| G60 | Simple notifications, event list still open | New `FR-SETT-05`; new contract `I11-notifications.md` v0.1.0; `ADR-007` item 4; `OQ-09` opened for the event list |
| G63 | The UX folder conflict | Resolved by making the SDD the only source for behaviour. The folder is now labelled reference only and its self-declared "Approved Baseline" line is gone. See the note at the end |

## PRD changes

- **New requirements**: `FR-MON-07` (rename or remove a sensor node), `FR-FRM-07` (member role change and removal, with the last-owner rule), `NFR-USE-02` (the four states on every screen, and no hard-coded interface copy).
- **Rewritten**: `FR-MON-03` (no live stream), `FR-AGT-02` (Ask Agro), `FR-AGT-05` (the notice is the Backend constant), `FR-SETT-05` (notifications), `US-03.2`, `US-12.2`, `AC-03.2`, `AC-12.2`, `UC-04` steps 3 and 4.
- **Filled in**: `FR-MAP-01` (tap-to-draw polygon, who may draw, no farm polygon, no field deletion), `FR-MAP-03` (Ask Agro from a detection), `FR-CAM-01` (the field selector, and the no-field case), `FR-CAM-02` (a photo with no GPS), `FR-MSN-01` (mission sub-area), `FR-MSN-03` (any member may change status), `FR-ANL-03` (hotspots are circles, 50 to 300 m), `FR-REP-01` (7/30/90 days, no custom range), `FR-REP-05` (file name, location, retention), `FR-MON-02` (offline after 15 minutes), `FR-AUTH-04` (the queue survives logout), `FR-AUTH-05` (resend once per minute), `FR-AUTH-06` (one sentence in every case), `FR-AUTH-08` (read-only on stored data with an expired refresh token).
- **New**: `PRD/11-decisions/` with the decisions log, the cross-check script and its output.

## SDD changes

- **New files**: `06-cross-cutting/ui-behaviour.md` (the four states, the error-code map, 35 screen decisions) and `01-integration/contracts/I11-notifications.md`.
- **Version 0.9** of the set, with a changelog row.
- `I5` v0.2.0, `I2` v0.3.0, `I6`, `integration-table.md` (I1 to I11), `D7`, `D8` (a rejected item is not retried automatically), `D4`, `data-dictionary.md`, `erd.md`, `conventions.md`, `openapi.yaml`, `ADR-007`, `ADR-008`, `ADR-009`, `auth-and-roles.md` (five open role questions closed), `scope-and-drivers.md` (D-03 superseded by D-17), `08-traceability/matrix.md`.

## The cross-check

The cross-check runs twelve checks over both documents and exits non-zero on any failure. It was run on this delivery, and the script and its output are kept outside the document set (they are build evidence, not a requirement). Its result on the final files:

```
contradictions found: 0
undefined screens or steps: 0
total failures: 0
```

It found six real defects while this round was being assembled, all fixed before delivery: two stale `detections.disclaimer` rows in the traceability matrix, a stale `disclaimer` example in `conventions.md`, the superseded storage decision D-03 in `scope-and-drivers.md`, the driver row DRV-05, and ADR-009's line about the Agent supplying the notice.

## The UX folder

`06-UX-UI-Design-Documentation` was outside this round and is not part of the PRD or the SDD zip. It shipped as its own zip with one new file, `README.md`, and one change: the line `Status: Approved Baseline` is removed from the 17 files that carried it.

That label was the folder's own claim. No approval from the product owner or the team exists for it anywhere outside those files, so it was replaced with "Reference only, not approved". The README lists four conflicts a reviewer verified by reading the files (a rover camera feed, Mapbox with NDVI and satellite layers, BLE pairing, voice dictation in the chat), states that the SDD is the only source for behaviour, and says the folder is worth keeping for visual style.
