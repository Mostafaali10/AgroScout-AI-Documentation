# AgroScout AI / Growly AI: System Design Document (SDD)
Status: Draft    Owner: Backend lead (everyone reviews)    Version: 0.11    Date: 2026-12-08 (the seven ADR statuses accepted; local storage closed as sqflite)
PRD refs: the whole PRD (`01-Product-Requirements-Document-PRD`)

## What this is

This is the SDD for the graduation project, built on the playbook (arc42-lite + C4, Docs-as-code). It is not a long formal document; it is **the contract** that ties the four tracks together: Flutter, Backend, AI, Embedded. It focuses on three things: an Overview diagram with an Integration table, the ERD, and the API contracts.

Every file is **Draft**. Seven ADRs are **Accepted**: the owner accepted ADR-001, ADR-003, ADR-005, ADR-006, ADR-007, ADR-008 and ADR-009 on 2026-12-08. ADR-002 and ADR-004 stay **Superseded (partly)**: the drone-camera part of ADR-002 is still Proposed, and ADR-004 is covered by ADR-007.

## Rule one: the PRD is the source of truth

- Anything in the SDD has to trace back to a requirement or a TBD in the PRD.
- Any TBD in the PRD stays a TBD here. It does not become a decision without an ADR and the team's approval.
- **Recorded exception (2026-12-01):** Mostafa settled 6 of the 10 OQs (OQ-01, OQ-02 partly, OQ-03, OQ-05, OQ-06, OQ-07). They are recorded as Resolved in `scope-and-drivers.md` and in ADR-005..008 (accepted 2026-12-08).
  **OQ-04, OQ-08 and OQ-10 are still open**, and the drone path (I7) is still TBD.
  OQ-09 is partly confirmed.
- **Recorded exception (2026-12-02):** the SDD review turned up 5 problems plus small items, and the decisions taken on them are recorded in `scope-and-drivers.md` under the 2026-12-02 decisions (D-01..D-06). Later the same day, a round of alignment with the new PRD added D-07..D-10 (email verification, active farm, the no-farm-yet state, and the resend rule on farm creation). These are the only decisions that do not come from the PRD itself.
- No technology in the document unless the PRD names it or an ADR justifies it (FastAPI, PostgreSQL, JWT, SQLite, OpenStreetMap, Render/Railway come from ADR-001, ADR-004, ADR-005 and ADR-007 and are all Accepted (2026-12-08); the Agent's LLM and RAG now have ADR-009).

## This folder is the SDD in the repo (2026-12-02)

This document is now the content of the `02-System-Design-Document-SDD` folder in the repo. The folder before it was a generated placeholder: an `openapi.yaml` with only 3 operations, 12 `.drawio` diagrams with 8 cells each, and 400-1200 byte texts per section, all of them saying inference happens on the phone with TFLite and talking about a rover and mTLS. All of that contradicts the PRD. The old folder was removed, and everything in it has a place here:

| Was in the old folder | Is now here |
| :-- | :-- |
| `06-API-Architecture/openapi.yaml` (3 operations) | `03-api/openapi.yaml` (39 paths, 52 operations) |
| `06-API-Architecture/api-*.md` | `03-api/conventions.md` + `01-integration/contracts/I9-core-api.md` |
| `07-Security-Architecture/authentication-authorization.md` (the old playbook path, mTLS rover) | `06-cross-cutting/auth-and-roles.md` |
| `05-Data-Architecture/*` | `02-data/erd.md` + `02-data/data-dictionary.md` |
| `03-System-Integration-Architecture/*` | `01-integration/integration-table.md` + the contracts |
| `08-Deployment-Architecture/*` | `06-cross-cutting/deployment.md` |
| `09-UML-Technical-Diagrams/*.drawio` | Mermaid diagrams inside the files themselves (D1..D13), indexed in `00-overview/diagram-gallery.md` |
| `10-Architecture-Decisions/*` | `07-adr/ADR-001..009` |
| `01-System-Overview/*`, `02-System-Architecture/*`, `04-Software-Architecture/*` | `00-overview/*` |

Anyone holding an old link to a file in the old folder finds its place in this table. git history keeps the old version if anyone needs it.

## The team and track ownership (6 students)

| Track | Count | What it owns in the SDD | Colour in the diagrams | Owner name |
| :-- | :-: | :-- | :-- | :-- |
| Flutter | 2 | App, Local DB, Sync Queue, D5, D8, I1, I6, I8, ADR-004, ADR-007 | blue | TBD |
| Backend | 1 (beginner) | Backend, Database, Object Store, D2, D3, API, I2, I6, I9, I10, deployment, ADR-001, ADR-005, ADR-006 | green | TBD |
| AI | 2 | AI Service, AI Agent, D7, I4, I5, ADR-003, ADR-009 | orange | TBD |
| Embedded | 1 | ESP32 Node, D6, I3, ADR-002, ADR-006 | purple | TBD |

Member names are not written because they are not in the PRD. They get filled in at the first review.

## Status of each file

| File | Stage | Owner | Status |
| :-- | :-- | :-- | :-- |
| `README.md` | 8 | Backend lead | Draft |
| `00-overview/scope-and-drivers.md` | 0 | Everyone | Draft |
| `00-overview/context.md` (D1) | 1 | Backend lead | Draft |
| `00-overview/overview.md` (D2 + the I1-I10 table) | 2 | Backend lead + every track | Draft |
| `00-overview/diagram-gallery.md` | 0 | Backend lead | Draft |
| `01-integration/integration-table.md` | 2 | Backend lead | Draft |
| `01-integration/contracts/I1, I2, I3, I4, I5, I6, I9, I10, I11` | 4 | the owner of each contract | Draft (Confirmed or Resolved; I11 is TBD on provider and event list) |
| `06-cross-cutting/ui-behaviour.md` | 4 | Flutter | Draft (the states, the error map, 35 screen decisions) |
| `02-data/erd.md` (D3) | 3 | Backend + Flutter | Draft |
| `02-data/data-dictionary.md` | 3 | Backend + Flutter | Draft |
| `03-api/conventions.md` | 4 | Backend | Draft |
| `03-api/openapi.yaml` | 4 | Backend | Draft (OpenAPI 3.0.3 valid, checked automatically 2026-12-02) |
| `04-flows/D4-image-to-result.md` | 5 | Flutter + Backend + AI | Draft |
| `04-flows/D5-offline-sync.md` | 5 | Flutter | Draft |
| `04-flows/D6-telemetry.md` | 5 | Embedded | Draft |
| `04-flows/D7-ai-agent.md` | 5 | AI | Draft |
| `04-flows/D8-sync-state-machine.md` | 5 | Flutter | Draft |
| `06-cross-cutting/auth-and-roles.md` | 7 | Backend | Draft |
| `06-cross-cutting/errors.md` | 7 | Backend | Draft |
| `06-cross-cutting/deployment.md` (D13) | 7 | Backend | Draft |
| `07-adr/ADR-001..009` | 8 | per ADR | Accepted (seven, 2026-12-08); ADR-002 and ADR-004: partly Superseded |
| `08-traceability/matrix.md` | 8 | Everyone | Draft (2026-12-02) |

## Changelog

| Version | Date | What changed |
| :-- | :-- | :-- |
| 0.1 | 2026-12-01 | The first version, built from the PRD (stages 0..8). |
| 0.2 | 2026-12-01 | OQ-1/2/3/5/6/7 decisions: the sensors are independent, the risk ratio became TBD-RISK-01, and the composite `recorded_at` in `sensor_readings` was corrected. |
| 0.3 | 2026-12-02 | A full review: (1) `POST /farms` became a transaction that checks identity only, so there is no 403 for a first-time user, and `x-roles` got a dictionary; (2) the `Uploading → Completed` shortcut was removed from D8; (3) the full traceability matrix was written in `08-traceability/matrix.md`, and the checkboxes in the README were made to match reality; (4) password reset, the chat conversations list, `PATCH`/`DELETE` for the sensor nodes, and `409`/`401` for register and login were added; (5) the disclaimer became a field on `detections`; and small items: `x-status` was removed, `DetectionSource` was fixed, Superseded banners on ADR-002/004, ADR-009 for the AI Agent. |
| 0.4 | 2026-12-02 | Alignment with the new PRD: (1) `POST /auth/email-verification/resend` + `users.email_verified_at` (FR-AUTH-05); (2) `GET/PUT /farms/active` + `users.active_farm_id` and the `404 NO_ACTIVE_FARM` state (FR-FRM-04, FR-FRM-05); (3) the rule of no automatic retry on `POST /farms` and reading `GET /farms` first (FR-FRM-06); (4) the session lifecycle section and the four points of FR-AUTH-08 in `auth-and-roles.md`; (5) the matrix gained FR-AUTH-01..08 and FR-FRM-05/06 and lost FR-SETT-02; (6) this folder became the SDD in the repo instead of the placeholder. |
| 0.5 | 2026-12-03 | (1) A round of clearing blockers: `PUT /detections/{id}/review` and `detection_reviews` were removed (D-13), detection details return `nearby_readings` (D-12), the QR became a pairing operation with `hardware_id` + `409 NODE_ALREADY_PAIRED` (D-14), `AssignmentRole` without owner (D-15), and the dashboard without priority/severity (D-11). (2) The email verification round: `POST /auth/email-verification/confirm` + `400 VERIFICATION_TOKEN_INVALID`, so the FR-AUTH-05 loop closed (D-16). |
| 0.6 | 2026-12-03 | The diagrams: fixed colours across all nine (D3 and D4-D8 had none), `00-overview/diagram-gallery.md` as an index of every diagram and its colours, and the StarUML files removed because they were an old copy of D1, D2 and D3. |
| 0.7 | 2026-12-03 | (1) The camera moved inside the App box in D1 and D2 in Flutter blue instead of being an external box in Embedded purple, and I6 now goes to the App and then I1 like the contract (reason: `context.md` itself says it is part of the App, and the integration table says "through the App"); (2) the diagram element limit became 12 instead of 10 in `deployment.md`, because D2 draws 12 elements without dropping an interface; (3) `UC-05` now has a specification file in the PRD. |

| 0.9 | 2026-12-03 | The app-journey decisions. **Ask Agro** (`FR-AGT-02`): the detection and its image travel into the conversation, so I5 gained the attachment block (1024 px long edge, the stored image reused, no second copy) and D7 was redrawn with it. **No live stream** (`FR-MON-03`, ADR-008): monitoring shows captured stills. **Bilingual** (`NFR-USE-01`): the notice is one Backend constant in `ar` and `en`, so `detections.disclaimer` and `chat_messages.disclaimer` stopped being columns. The App-facing response still carries one `disclaimer` field, supplied by the Backend from `DISCLAIMER_TEXT` in the request language. **Notifications** (`FR-SETT-05`): new contract I11, the capability is decided and the event list stays TBD. **UI behaviour**: new `06-cross-cutting/ui-behaviour.md` with the four states, the error map and 35 screen decisions. |
| 0.10 | 2026-12-07 | Phase 3 reference corrections: API requirement tags, no-farm decision trace, feature-catalog IDs, current API and UI counts, and the auth TBD list. Added OQ-10 for the unresolved retained-node reactivation route and synchronized the open-question and notification summaries. |
| 0.11 | 2026-12-08 | The ADR statuses: the owner accepted ADR-001, ADR-003, ADR-005, ADR-006, ADR-007, ADR-008 and ADR-009 on 2026-12-08, and ADR-007 closed the local storage choice as `sqflite`. ADR-002 and ADR-004 stay partly Superseded. Every status reference in this file, `scope-and-drivers.md`, `overview.md`, `context.md`, `deployment.md`, `auth-and-roles.md`, `D6`, `D7`, `I3`, `I6`, `integration-table.md` and the root `README.md` was corrected to match. |
| 0.8 | 2026-12-03 | The dark-mode pass on all nine diagrams: each diagram now carries an init directive that forces the light palette (base theme, white canvas where the renderer allows it, dark text, dark edges, light edge labels), so it reads the same on GitHub in light and dark mode instead of inheriting the page background. In the four sequence diagrams the actor moved inside the first track box so no label sits on the page background, and the sequence variables gained labelTextColor, noteTextColor, edgeLabelBackground and sequenceNumberColor. No element, edge, ID or count changed. |

**Versioning rule:** the `Version` number at the top of each file is **that file's own** version (it goes up when the file changes). The version number in the README is the **set's** version. Whatever did not change in 0.3 is still on 0.1, and that is on purpose, not an oversight.

## Not written yet (on purpose)

| File / diagram | Owner | Why not yet |
| :-- | :-- | :-- |
| `05-tracks/flutter` + **D9** Flutter layers (C4-L3) | Flutter | The track owner draws the internals after the contracts (stage 6) |
| `05-tracks/ai` + **D10** AI pipeline | AI | Same reason. Depends on OQ-4 |
| `05-tracks/embedded` + **D11** Firmware cycle | Embedded | Same reason. Depends on OQ-6 |
| `05-tracks/backend` + **D12** Backend components | Backend | Same reason |
| A contract for I7 (the drone) | Backend / Flutter | Its status is still TBD, so there is no contract (rule 5 in the playbook). I8 was settled without a contract (ADR-007) |
| An ADR for the drone path (OQ-2) | Backend + Flutter | Still TBD |
| The sensor-derived risk ratio (**TBD-RISK-01**) | Mostafa (research) + Backend | The PRD asks for it, but the equation, the thresholds and the calibration per soil type are not known yet. Recorded in `00-overview/scope-and-drivers.md`, and there is no endpoint, no column and no field |

## Reading order

1. `00-overview/scope-and-drivers.md`, then `context.md`, then `overview.md`.
2. `01-integration/integration-table.md`, then the contract for your own track.
3. `02-data/erd.md`, then `03-api/conventions.md` and `openapi.yaml`.
4. `04-flows/`, then `06-cross-cutting/`, then `07-adr/` (ADR-005 to 009 are the 2026-12-01 and 2026-12-02 decisions).
5. `08-traceability/matrix.md` before any review: it tells you where your requirement lives.

## Fixed names

The same name for the same thing in every file and every diagram: **Backend** (not Server), **App**, **AI Service**, **AI Agent**, **ESP32 Node**, **Local DB**, **Database**, **Object Store**.

> **The StarUML files were removed (2026-12-03):** `agroscout-sdd.mdj` and `agroscout-sdd-model-only.mdj` were a StarUML copy of D1, D2 and D3. The diagrams are Mermaid in their own files now, and that copy still had `detection_reviews` and `users` without the new columns, meaning it said something different from what the document says. They were removed from the folder, and git history keeps them if anyone needs them.

## Diagram colours

Flutter blue (including the camera, because it is inside the App), Backend green, AI orange, Embedded purple, everything else grey. A solid arrow = Confirmed in the PRD or Resolved by a 2026-12-01 decision, a dashed arrow = TBD (I7 only). The diagrams are Mermaid, each one under 25 elements with at most 12 containers (the reason is in `06-cross-cutting/deployment.md`), and they render on GitHub or any viewer that supports Mermaid. The colour lives inside the diagram itself (`classDef` for the flowcharts, `box` for the sequence diagrams, `themeVariables` for the ERD), and the index of every diagram and its colours is in `00-overview/diagram-gallery.md`.

## Completion checklist (playbook §12) as it stands

- [x] Every FR and NFR is tied to an SDD element: `08-traceability/matrix.md` (2026-12-02).
- [x] Every arrow between two tracks has an I-number, a description in the table and an owner. (I7 is described in the table as TBD and has no contract, which is what rule 5 asks for.)
- [x] Every TBD in the PRD is either an ADR or explicitly written as TBD.
- [ ] Someone from outside the team read D2 and understood the system in 5 minutes (not yet).
- [ ] Flutter tried a mock from the OpenAPI (not yet).
- [x] No technology in the SDD that is not in the PRD, except with an ADR.
- [x] The diagrams and the tables use the same names and colours.
