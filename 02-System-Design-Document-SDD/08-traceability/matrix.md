# Requirements Traceability Matrix

Status: Draft    Owner: Everyone (each track covers its own rows)    Version: 0.4
Date: 2026-12-03
PRD refs: `01-Product-Requirements-Document-PRD/10-Traceability/requirements-traceability-matrix.md`, `09-Acceptance-Criteria/acceptance-criteria.md`, `05-Functional-Requirements/FR-00-authentication.md` (FR-AUTH-01..08), FR-01..FR-12, CAP-AI-01..05, CAP-IOT-01..05, NFR-*

## Purpose

This is the file that answers one question: **every requirement in the PRD, where does it live in the SDD, and how do we confirm it was implemented?**

Stage 8 in the playbook, and the last item in the completion checklist. Before this file there was an approximate coverage table in `02-data/erd.md` that covered only the FRs that have a table in the database, and nothing covered the UI or the NFRs. This table is the full replacement.

## How to read the table

| Column | What it means |
| :-- | :-- |
| ID | The requirement number exactly as it is in the PRD |
| Requirement | One line summarising the requirement (the full wording is in the PRD file) |
| SDD element | The file, endpoint or table that implements the requirement. This is what the Backend and Flutter work from |
| Test | The AC number from the PRD plus the test type |
| Status | See below |

| Status | What it means |
| :-- | :-- |
| ✅ Covered | There is an SDD element covering it and an AC that confirms it |
| 📱 App only | The requirement belongs to the App track, `05-tracks/flutter` (D9), which is not written yet; the SDD defines the contracts only |
| ⏳ TBD | The requirement or design decision is undecided, is recorded as TBD in the PRD or SDD, and has no implementation before the decision is taken |
| ⛔ Out of scope | The PRD itself says it is proposed or conditional, and it is not in v1 |
| Measurement pending — no approved threshold | No actual measurement evidence exists in the repository, and no threshold is approved |

---

## 1. Functional Requirements

### F0: Authentication (FR-AUTH)

The PRD now has formal auth requirements (`FR-00-authentication.md`). This section was added on 2026-12-02 along with the operations that were missing.

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-AUTH-01 | Sign in with email and password | `POST /auth/login` ← `AuthTokens`; `401 INVALID_CREDENTIALS` with no refresh | AC-AUTH-01 | ✅ Covered |
| FR-AUTH-02 | Register an account that signs in straight away | `POST /auth/register` ← `201` + tokens; `409 EMAIL_ALREADY_REGISTERED` | AC-AUTH-02 | ✅ Covered |
| FR-AUTH-03 | Restore the session and renew the token | `POST /auth/refresh`; one refresh on `401 UNAUTHENTICATED` | AC-AUTH-03 | ✅ Covered |
| FR-AUTH-04 | Logout invalidates the tokens | `POST /auth/logout` + `users.token_version` | AC-AUTH-04 | ✅ Covered |
| FR-AUTH-05 | The email verification loop | `POST /auth/email-verification/resend` (added 2026-12-02) + `POST /auth/email-verification/confirm` (added 2026-12-03, `{token}` ← `UserProfile`, `400 VERIFICATION_TOKEN_INVALID`) + `UserProfile.email_verified` + `users.email_verified_at` | AC-AUTH-05 | ✅ Covered (was Blocked before the addition) |
| FR-AUTH-06 | Request a password reset | `POST /auth/password-reset/request` ← `202` always | AC-AUTH-06 | ✅ Covered |
| FR-AUTH-07 | Complete the reset | `POST /auth/password-reset/confirm` ← `204` / `400 RESET_TOKEN_INVALID` | AC-AUTH-07 | ✅ Covered |
| FR-AUTH-08 | Offline session behaviour | `04-flows/D5-offline-sync.md` + the offline and tokens section in `auth-and-roles.md` + `GET /farms/active` | AC-AUTH-08 | ✅ Covered |

### F1: Dashboard (FR-DASH)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-DASH-01 | The active farm's name and summary | `GET /farms/{farm_id}/dashboard` → `Dashboard.farm` | AC-01.1 (UI + integration) | ✅ Covered |
| FR-DASH-02 | Latest detections newest first, with no priority ordering and no severity score (2026-12-03) | `GET /farms/{farm_id}/dashboard` → `Dashboard.recent_detections`, `detections` table | AC-01.1 | ✅ Covered |
| FR-DASH-03 | Latest sensor readings, with a mark on those whose humidity is above 90% | `Dashboard.latest_readings` + `GET /fields/{field_id}/sensor-readings/latest`, `sensor_readings` table. The mark is a display rule in the App (`FUNGAL_RISK_HUMIDITY_PCT = 90`); there is no column and no severity score | AC-01.1 | ✅ Covered |
| FR-DASH-04 | The six navigation shortcuts | App only (D9) | AC-01.2 (UI) | 📱 App only |
| FR-DASH-05 | Counter of items not yet uploaded | App only (D9) + the five states in `D8` | AC-01.3 (offline test) | 📱 App only |
| FR-DASH-06 | Weather forecast panel | None. `scope-and-drivers.md`: outside the v1 baseline (proposed and conditional) | AC-01.4 | ⛔ Out of scope |

### F2: Farm Map (FR-MAP)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-MAP-01 | Farm View: a visual grouping of the active farm's fields, and each field's boundary | `fields.boundary` (jsonb GeoJSON) + `GET /farms/{farm_id}/fields` + `flutter_map`/OSM (ADR-007, I8). There is no polygon for the farm itself, and no field in the database has one (decision 2026-12-02) | AC-02.1 (geospatial) | ✅ Covered |
| FR-MAP-02 | Markers for detections that have GPS | `GET /farms/{farm_id}/map-markers` (I2) | AC-02.2 | ✅ Covered |
| FR-MAP-03 | Marker details (image, disease name, time, confidence) | `GET /detections/{detection_id}` + `GET /detections/{id}/image` | AC-02.3 | ✅ Covered |
| FR-MAP-04 | Zoom and pan inside Farm View, and moving between farms with the farm switcher | App only (D9) + `GET/PUT /farms/active` for switching (decision 2026-12-02: no pan from one farm to another) | AC-02.4 (gestural) | 📱 App only |

### F3: Live Monitoring (FR-MON)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-MON-01 | Show temperature, humidity and soil moisture | `GET /fields/{field_id}/sensor-readings/latest`, `sensor_readings` | AC-03.1 | ✅ Covered |
| FR-MON-02 | Node online/offline status | `SensorNode.online` from `sensor_nodes.last_seen_at`, offline when no reading has arrived for more than 15 minutes (`NODE_OFFLINE_AFTER_MINUTES = 15`) | AC-03.1 | ✅ Covered |
| FR-MON-03 | Show the captured photos with their diagnosis; no live stream (2026-12-03) | I6 (the phone camera, ADR-008) + `POST /fields/{field_id}/detections` + `GET /detections/{detection_id}` (I2) | AC-03.2 | ✅ Covered |
| FR-MON-04 | Analysis results appear in monitoring | `GET /detections/{detection_id}` (I2, polling) | AC-03.3 | ✅ Covered |
| FR-MON-05 | Polling every 10 to 15 seconds | ADR-006 + `latestSensorReadings` (the description in the openapi) | AC-03.4 | ✅ Covered |
| FR-MON-06 | Pair a node to a field by QR; reject a code assigned to an active node; allow an inactive retained row to be re-paired under FR-MON-07 | POST /fields/{field_id}/sensor-nodes; an active duplicate returns 409 NODE_ALREADY_PAIRED; re-pairing an inactive retained row uses POST /fields/{field_id}/sensor-nodes with the same hardware_id | AC-03.5 | ✅ Covered |
| FR-MON-07 | Rename or remove a sensor node; re-pairing reactivates its retained row | `PATCH /sensor-nodes/{node_id}` for rename and `DELETE /sensor-nodes/{node_id}` for removal (I9); re-pairing a retained row reactivates it through `POST /fields/{field_id}/sensor-nodes` with the same `hardware_id`, preserving each reading's original `field_id` | AC-03.6 | ✅ Covered |

### F4: History & Details (FR-HIST)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-HIST-01 | A full record: disease, image, time, GPS, confidence, and readings close to the same field | `GET /farms/{farm_id}/detections`, `detections`, `GET /detections/{id}/image`, and `GET /detections/{detection_id}` → `DetectionDetail.nearby_readings` (2026-12-03) | AC-04.1 (DB query) | ✅ Covered |
| FR-HIST-02 | Filter by farm, field, period and disease | query params on `GET /farms/{farm_id}/detections` (`field_id`, `status`, `disease_label`, `from`, `to`, `min_confidence`) | AC-04.2 | ✅ Covered |
| FR-HIST-03 | "Open on the map" | `detections.lat/lon` + `GET /farms/{farm_id}/map-markers` | AC-04.3 (cross-module) | ✅ Covered |

### F5: Settings & Profile (FR-SETT)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-SETT-01 | View and edit the profile | `GET/PATCH /me`, `users` table | AC-05.1 | ✅ Covered |
| ~~FR-SETT-02~~ | ~~Notification settings~~ **removed from the PRD on 2026-12-02** (tombstone in `FR-05-settings-and-profile.md`; the ID will not be reused). Notifications returned on 2026-12-03 as `FR-SETT-05` under a new ID | None, and not required. `users.preferred_language` stays because it belongs to language, not notifications | ~~AC-05.2~~ (removed) | ⛔ Not in v1 |
| FR-SETT-05 | Notifications: the capability is decided, the event list is TBD (OQ-09) | `I11` (`01-integration/contracts/I11-notifications.md`) + ADR-007 (push is an optional fallback only) | AC-05.4 | 🟡 Contract written, transport and event list TBD |
| FR-SETT-03 | Connection status and sync queue status | App only (D9) + `D8` | AC-05.3 | 📱 App only |
| FR-SETT-04 | Safe logout | `POST /auth/logout` + `users.token_version` | AC-05.3 (logout control) + AC-AUTH-04 (session revocation and credential clearing) | ✅ Covered |

### F6: Offline Mode & Sync (FR-SYNC)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-SYNC-01 | Write everything locally before sending | `D5`, Local DB (ADR-004), NFR-REL-01 | AC-06.1 (airplane mode) | ✅ Covered |
| FR-SYNC-02 | Automatic upload when the network comes back | `D5` (network state listener) | AC-06.2 | ✅ Covered |
| FR-SYNC-03 | The five states and the sequential transition | `D8` (the table and the diagram; the shortcut was removed 2026-12-02) | AC-06.3 (state machine) | ✅ Covered |
| FR-SYNC-04 | No duplicate on re-upload | `detections.client_uuid` UK + `I1` (200 for the existing record) | AC-06.4 (idempotency, 5 times = one record) | ✅ Covered |
| FR-SYNC-05 | No AI result before upload and processing | `D5` rule 1, `D8` | AC-06.5 | ✅ Covered |

### F7: Farm Analytics (FR-ANL)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-ANL-01 | Compare detection counts by day and by week | `GET /farms/{farm_id}/analytics/trends` (GROUP BY on `detections`) | AC-07.1 | ✅ Covered |
| FR-ANL-02 | The most widespread diseases | `GET /farms/{farm_id}/analytics/pathogens` | AC-07.2 | ✅ Covered |
| FR-ANL-03 | Recurring problem areas | `GET /farms/{farm_id}/analytics/hotspots` | AC-07.2 | ✅ Covered |
| FR-ANL-04 | Filter analytics by farm and field | query params on the three endpoints | AC-07.3 | ✅ Covered |

### F8: Scouting Missions (FR-MSN)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-MSN-01 | Create a mission with spatial bounds | `POST /farms/{farm_id}/missions`, `missions.target_area`/`field_id` | AC-08.1 | ✅ Covered |
| FR-MSN-02 | A checklist that can be ticked | `mission_tasks`, `POST /missions/{id}/tasks`, `PATCH …/tasks/{task_id}` | AC-08.2 | ✅ Covered |
| FR-MSN-03 | Mission lifecycle (Pending/In Progress/Completed) | `missions.status` + `PATCH /missions/{mission_id}` | AC-08.3 | ✅ Covered |
| FR-MSN-04 | No autonomous flight commands | The system limits in `scope-and-drivers.md`; no flight endpoint and no flight field | AC-08.4 (architectural guardrail) | ✅ Covered |

### F9: Export Reports (FR-REP)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-REP-01 | A PDF with images and results | `POST /farms/{farm_id}/reports` (I10) | AC-09.1 (PDF parsing) | ✅ Covered |
| FR-REP-02 | Disease name, time and GPS in the PDF | The same endpoint, data from `detections` | AC-09.1 | ✅ Covered |
| FR-REP-03 | Sensor readings in the PDF | `ReportRequest.include_sensor_data` + `sensor_readings` | AC-09.2 | ✅ Covered |
| FR-REP-04 | A report for a whole farm or a field | `ReportRequest.field_id` (null = the farm) | AC-09.1 | ✅ Covered |
| FR-REP-05 | Save and share from the phone | App only (share sheet, D9) | AC-09.3 | 📱 App only |

### F10: Multiple Farms & Fields (FR-FRM)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-FRM-01 | Create and manage more than one farm and field | `POST /farms` (transaction + owner, decision 2026-12-02), `POST /farms/{id}/fields`, `farms`/`fields` | AC-10.1 | ✅ Covered |
| FR-FRM-02 | More than one field under a farm | `fields.farm_id` + `GET /farms/{farm_id}/fields` | AC-10.1 | ✅ Covered |
| FR-FRM-03 | Data isolation between farms | `farm_members` + the 404 rule in `auth-and-roles.md` + every query scoped to the farm | AC-10.2 (multi-tenant) | ✅ Covered |
| FR-FRM-04 | Switching the active farm | `GET /farms/active` + `PUT /farms/active` + `users.active_farm_id` (settled 2026-12-02: the Backend is the source of truth; it used to be in the App only) + the screen in D9 | AC-10.3 | ✅ Covered |
| FR-FRM-05 | The Owner adds a member by email and role, with no invite, no acceptance and no code | `POST /farms/{farm_id}/members` (direct add), `farm_members.role` | AC-10.4 | ✅ Covered |
| FR-FRM-06 | Creating a farm with no clear reply: no automatic resend, and list-read first | `POST /farms` (no idempotency key) + the App rule in `errors.md` and `auth-and-roles.md` | AC-10.5 | ✅ Covered |
| FR-FRM-07 | Change a member's role, remove a member, keep at least one Owner | `PATCH`/`DELETE /farms/{farm_id}/members/{user_id}` (I9), `farm_members.role`, `409 LAST_OWNER` | AC-10.6 (new) | ✅ Covered |

### F11: Camera & Submission (FR-CAM)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-CAM-01 | Capture an image with the phone camera | I6 (ADR-008), `POST /fields/{field_id}/detections` | AC-11.1 | ✅ Covered |
| FR-CAM-02 | GPS at the moment of capture (where available) | `lat`/`lon` nullable in `detections` and `I1` | AC-11.2 | ✅ Covered |
| FR-CAM-03 | The send path to the Backend | `I1` (multipart + client_uuid), 202/200 | AC-11.3 | ✅ Covered |

### F12: AI Agent (FR-AGT)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| FR-AGT-01 | Questions in natural language | `POST /farms/{farm_id}/chat/messages` (I5) | AC-12.1 | ✅ Covered |
| FR-AGT-02 | Ask Agro: the detection result and its image are attached to the conversation (2026-12-03) | `ChatRequest.detection_id` → the Backend resolves the stored image → `I5` attachment (1024 px long edge) + `ChatMessage.attachment` | AC-12.2 | ✅ Covered |
| FR-AGT-03 | Symptoms ← causes ← impact ← prevention and treatment | `ChatReply.reply` + rule 4 in `D7` (the ordering belongs to the prompt) | AC-12.3 | ✅ Covered |
| FR-AGT-04 | Multi-turn context and farm history | `chat_messages`, `conversation_id`, `GET /farms/{id}/chat/conversations` + `…/messages` | AC-12.4 | ✅ Covered |
| FR-AGT-05 | A mandatory disclaimer on every diagnostic reply | The Backend constant `DISCLAIMER_TEXT[lang]` (2026-12-03), served on every reply and every detection read; not stored, not supplied by the Agent. `D7`, `I2`, `I5` | AC-12.5 + UI test on the details screen | ✅ Covered |

---

## 2. Cross-Cutting Capabilities

### CAP-AI (disease-detection.md)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| CAP-AI-01 | Inference on the Backend only | `ADR-003`, `I4`, the background worker in `D13` | AC-03.3 (e2e), AC-XC-01 | ✅ Covered |
| CAP-AI-02 | Image ← label + confidence | `I4` (Backend ↔ AI Service), `detections.disease_label`/`confidence` | AC-03.3, AC-02.3 | ✅ Covered |
| CAP-AI-03 | bbox where the model supports it | `Prediction.bbox` nullable (0..1) | AC-03.3, AC-XC-02 | ✅ Covered |
| CAP-AI-04 | The result appears on every screen | `detections` + `I2` (dashboard, history, map, reports) | AC-03.3, AC-04.1, AC-01.1, AC-02.2, AC-09.1 | ✅ Covered |
| CAP-AI-05 | The model and the GPU are not settled yet | TBD in `ADR-003` and `D13` (`model_version` is a free field) | — | ⏳ TBD |

### CAP-IOT (sensor-data.md)

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| CAP-IOT-01 | Receive temperature, humidity and soil moisture | `POST /telemetry` (`X-Node-Key`), `sensor_readings`, `I3` | AC-03.1, AC-03.4 | ✅ Covered |
| CAP-IOT-02 | Support optional sensors | nullable columns in `sensor_readings` (`battery_v`, `leaf_wetness`, `soil_temp_c`; columns exist but are not required in v1) | — | ⛔ Out of scope |
| CAP-IOT-03 | C++/Arduino firmware on the ESP32 | `NFR-ARCH-03`, `I3`, `ADR-002` | AC-XC-03, AC-XC-04 | ✅ Covered |
| CAP-IOT-04 | Readings appear on every screen | `latestSensorReadings`, `sensor-readings`, `Dashboard.latest_readings`, `ReportRequest.include_sensor_data` | AC-03.1, AC-09.2, AC-01.1, AC-04.1 | ✅ Covered |
| CAP-IOT-05 | The protocol and the cadence | `ADR-006`: HTTP REST POST every 5 to 15 minutes + deep sleep, `I3` | AC-03.4, AC-XC-05 | ✅ Covered |

---

## 3. Non-Functional Requirements

| ID | Requirement | SDD element | Test | Status |
| :-- | :-- | :-- | :-- | :-- |
| NFR-ARCH-01 | Clean Architecture in the App | App only (D9). The SDD defines the contracts only | Architecture review | 📱 App only |
| NFR-ARCH-02 | BLoC / Cubit | App only (D9) | Code review | 📱 App only |
| NFR-ARCH-03 | C++/Arduino firmware | ESP32 Node, `I3`, `ADR-002` | AC-XC-03, AC-XC-04 | ✅ Covered |
| NFR-REL-01 | Zero data loss offline | `D5`, Local DB (ADR-004), the "no image is deleted because of a token" rule in `auth-and-roles.md` | AC-06.1 | ✅ Covered |
| NFR-REL-02 | Idempotent upload | `detections.client_uuid` UK + `I1` + `D5` rule 3 | AC-06.4 | ✅ Covered |
| NFR-REL-03 | The five states are visible to the user | `D8` + `detections.status` + `conventions.md` (the status values table) | AC-06.3 | ✅ Covered |
| NFR-SAFE-01 | An explicit warning on every detection and on every Agent reply | The Backend constant `DISCLAIMER_TEXT[lang]` (2026-12-03) on every detection read and every Agent reply; not stored. `D7`, `I2`, `D4` | AC-12.5, AC-XC-07 | ✅ Covered |
| NFR-SAFE-02 | Sources and confidence where supported | `ChatReply.sources` + `confidence`, `D7` rule 4 | AC-12.3, AC-XC-08 | ✅ Covered |
| NFR-USE-01 | Arabic and English, decided 2026-12-03 | The API returns codes, not text (`conventions.md`, `errors.md`), and the App translates. One deliberate exception: the notice is the Backend constant `DISCLAIMER_TEXT` in `ar` and `en`, served in the request language | AC-XC-09 | ✅ Covered |
| NFR-USE-02 | Loading, empty, error and offline defined on every screen; no hard-coded interface copy | `06-cross-cutting/ui-behaviour.md` (the four states, the error map, 31 screen decisions) and the string catalog | AC-XC-10 | ✅ Covered |
| NFR-PERF-01 | The limits of the visual camera | `ADR-008` (the phone camera) + `scope-and-drivers.md` (DRV-08). The hardware detail is not the SDD's to decide | AC-XC-11 | Measurement pending — no approved threshold |
| NFR-PERF-02 | Receiving telemetry at different cadences | `ADR-006` + `TelemetryBatch.readings[]` (batch or a single reading) | AC-03.4, AC-XC-05, AC-XC-06 + battery measurement | ✅ Covered |

---

## 4. What is not covered (and on purpose)

| Requirement / item | Why |
| :-- | :-- |
| FR-DASH-04, FR-DASH-05, FR-MAP-04, FR-SETT-03, FR-REP-05, FR-FRM-04, NFR-ARCH-01/02 | UI inside the App. Its place is `05-tracks/flutter` (D9), which is not written yet, and the SDD does not define a track's internals |
| FR-DASH-06 (weather) | Proposed and conditional in the PRD, and outside the v1 baseline |
| ~~FR-SETT-02~~ (notification settings) | Removed from the PRD itself on 2026-12-02, not from the SDD. It no longer needs a decision |
| CAP-AI-05, OQ-4 (the model and the taxonomy) | TBD in the PRD itself. The contract is fixed (`label` as free text + `model_version`) |
| CAP-IOT-02, optional sensor ingestion | Proposed in the PRD itself |
| I7 (the drone image path) | TBD (OQ-2). There is no contract, and no GPS field for the drone |
| TBD-RISK-01 (a risk ratio from the sensors) | Not designed. There is no endpoint and no column (recorded in `scope-and-drivers.md`) |
| The 24 proposed features (FEAT-REC) | Outside the core scope (12 features), except F17 (QR pairing), which entered v1 as FR-MON-06 on 2026-12-03 |
| Detection review (F-04, `PUT /detections/{id}/review`) | Left v1 on 2026-12-03: the endpoint and the table were removed from the contract, and the deferral is recorded in `00-overview/scope-and-drivers.md` |

---

## 5. Tests that cover more than one requirement

These are the tests that repeat across more than one row above, and are run once at system level:

| Test | What it covers |
| :-- | :-- |
| Idempotency: the same payload 5 times = one record | NFR-REL-02, FR-SYNC-04, AC-06.4 |
| State machine: every row in the D8 table, and no transition outside the table | NFR-REL-03, FR-SYNC-03, AC-06.3 |
| Offline: take a photo with the network off, close the App, reopen it, bring the network back | NFR-REL-01, FR-SYNC-01/02, AC-06.1/06.2 |
| Farm isolation: a user from another farm on the same IDs gets 404, not 403 | FR-FRM-03, AC-10.2 |
| First farm: a new account creates a farm (2026-12-02) | FR-FRM-01, D-01 |
| No farm yet: a new account opens the App | FR-FRM-05, FR-AUTH-08, AC-AUTH-08 (empty screen + `404 NO_ACTIVE_FARM`) |
| Resending farm creation: cut the connection after the Backend created the farm | FR-FRM-06, AC-10.5, D-10 |
| Disclaimer: every chat reply and every completed detection has non-empty text with it | NFR-SAFE-01, FR-AGT-05, AC-12.5, AC-XC-07 |
| Full trace: an image from the camera until it shows up in the PDF | CAP-AI-04, FR-HIST-01, FR-REP-01/02, AC-03.3/04.1/09.1, AC-01.1, AC-02.2 |

---

## 6. How the matrix is updated

1. Any new requirement in the PRD: a new row here in the same commit that adds it in the SDD.
2. Any new endpoint or column: written in the "SDD element" column on the same row as the requirement it serves.
3. If a requirement becomes `⏳ TBD` or `⛔ Out of scope`, the reason goes in section 4, not just in the cell.
4. This matrix is not part of the contract. What changes in the API changes in `03-api/openapi.yaml` first.

## 7. Against the completion checklist (playbook §12)

- [x] Every FR and NFR is tied to an SDD element: this matrix.
- [x] Every arrow between two tracks has an I-number, a description in the table and an owner (`integration-table.md`; I7 is still TBD and is written as such).
- [x] Every TBD in the PRD is either an ADR or explicitly written as TBD.
- [ ] Someone from outside the team read D2 and understood the system in 5 minutes.
- [ ] Flutter tried a mock from the OpenAPI.
- [x] No technology in the SDD that is not in the PRD, except with an ADR.
- [x] The diagrams and the tables use the same names and colours.

## Open TBDs

The rows whose status is `⏳ TBD` (CAP-AI-05), plus I7 and TBD-RISK-01. NFR-PERF-01 remains open under Measurement pending — no approved threshold (AC-XC-11). Any `📱 App only` row closes when D9 is written.

## Related ADRs

ADR-001..009.
