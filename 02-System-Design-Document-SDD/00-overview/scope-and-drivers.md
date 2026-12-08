# Scope and Drivers
Status: Draft    Owner: Backend lead (with one representative per track)    Version: 0.4
Updated: 2026-12-01 (decisions OQ-1/2/3/5/6/7), 2026-12-02 (SDD review decisions, then the decisions from matching the new PRD), 2026-12-03 (the blocker-removal round, then the email-verification round D-16), and 2026-12-07 (reference and open-question corrections), and 2026-12-08 (the seven ADR statuses accepted). Correction of 2026-12-01: sensors are independent of image analysis, and every link between a sensor reading and a detection was removed.
PRD refs: FR-SYNC-01..05, FR-FRM-03, FR-CAM-02, CAP-AI-01, CAP-IOT-01/02/05, NFR-REL-01..03, NFR-SAFE-01/02, NFR-ARCH-01..03, NFR-PERF-01/02, NFR-USE-01, OQ-01..OQ-10

## Purpose

This is the stage 0 file of the playbook. It collects only the requirements and TBDs that **actually drive the architecture**. It does not repeat the whole PRD. A requirement that is not here is a UI detail or logic inside one track that does not affect the contracts.

The PRD is the single source of truth (`01-Product-Requirements-Document-PRD`). This folder is now the content of `02-System-Design-Document-SDD` in the repo (2026-12-02), after the placeholder that used to live there was removed. The map from the old folder to the new one is in the README.

## Scope (inside / outside)

| Inside the system (v1) | Outside the system |
| :-- | :-- |
| App (Flutter) + Local DB | Autonomous drone control and flight path (OQ-8; the PRD confirms this is out) |
| Backend + Database + Object Store | Training the model itself (it happens outside the system; the AI Service takes ready weights) |
| AI Service (image to class + bbox + confidence) | The Map Provider (an external service) |
| AI Agent (chat advisor) | The drone itself and its camera (drone image path TBD, OQ-2) |
| ESP32 Node firmware and its data | Weather forecast (FR-DASH-06, proposed and conditional, not in the v1 baseline) |

## The drivers that shape the architecture

| ID | From the PRD | Driver | Effect on the architecture | Covered in |
| :-- | :-- | :-- | :-- | :-- |
| DRV-01 | CAP-AI-01, FR-SYNC-05 | Inference runs on the Backend only; no model on the phone | The App cannot show a diagnosis before the image is uploaded and processed. An AI Service sits behind the Backend | D2, I4, ADR-003 |
| DRV-02 | NFR-REL-01, FR-SYNC-01 | Every image and its metadata are written locally before anything is sent | The Local DB lives inside the App, and the sync queue reads from it | D5, ADR-004 |
| DRV-03 | NFR-REL-02, FR-SYNC-04 | Upload is idempotent: five attempts produce one record | `client_uuid` is generated in the App, a unique index on `detections`, and the Backend returns the existing record | I1, D3, D5 |
| DRV-04 | NFR-REL-03, FR-SYNC-03 | Five visible states per item | A state machine shared by App and Backend. The Backend stores three states and the App adds two | D8, `detections.status` |
| DRV-05 | NFR-SAFE-01, NFR-SAFE-02, FR-AGT-05 | A mandatory notice on every diagnosis and every Agent reply | The Backend constant `DISCLAIMER_TEXT` served in the request language on every reply and every detection read. Nothing is stored and the Agent does not supply it (2026-12-03) | D7, I5, I2, D4 |
| DRV-06 | FR-FRM-03, FR-FRM-01/02 | Full isolation between farms and fields | Every query carries `farm_id` and is constrained by the user's membership of the farm (`farm_members`) | ERD, auth-and-roles |
| DRV-07 | §4 F19 (Proposed) | Four roles: Owner / Farm Manager / Agronomist / Worker | The `farm_members.role` table and the permission check in the Backend | auth-and-roles |
| DRV-08 | FR-CAM-02, OQ-2 | GPS "where available". The phone records the location at the moment of capture. The drone needs its own GPS source (EXIF or a telemetry log) and its image path is TBD | `lat` and `lon` are nullable in the API and in the DB | I1, I6, D3 |
| DRV-09 | CAP-IOT-01/02 | Three core sensors plus three optional ones | The schema has nullable optional fields and must not break a minimal node | I3 (ADR-002), D3 |
| DRV-10 | CAP-IOT-05, NFR-PERF-02, FR-MON-05 | Settled (2026-12-01): HTTP REST POST every 5 to 15 minutes with deep sleep, no MQTT | The payload accepts `readings[]` (one or a batch). The App polls every 10 to 15 seconds | I3, ADR-006 |
| DRV-11 | CAP-AI-05, OQ-4 | Model and taxonomy TBD | I4 returns `label` as an open string plus `model_version`. There is no disease enum in the API | ADR-003 |
| DRV-12 | CAP-AI-03 | bbox "if the model supports it" | `bbox` is allowed to be null in the contract | I4 |
| DRV-13 | NFR-ARCH-01/02 | Clean Architecture + BLoC in Flutter | The App internals (D9) belong to the Flutter track. The SDD defines only the contracts | README (not written) |
| DRV-14 | NFR-ARCH-03 | C++/Arduino firmware on the ESP32 | The ESP32 Node speaks a simple HTTP client and needs a small payload | I3 |
| DRV-15 | NFR-USE-01 | Arabic (RTL) and English | The API returns codes (error code, label), not translated text. Translation happens in the App | errors.md, conventions.md |
| DRV-16 | FR-REP-01..05 | A PDF generated on demand and shared from the phone | The Backend generates the PDF (I10), and the App saves it and opens the share sheet | I10 |
| DRV-17 | FR-ANL-01..04 | Daily and weekly analytics, most frequent diseases, recurring zones | Computed from the `detections` table at request time; there is no separate analytics table in v1 | openapi (analytics) |
| DRV-18 | Playbook §2 (a team constraint, not from the PRD) | One junior Backend engineer | The simplest possible shape: one monolith, one container, one Postgres | ADR-001, deployment |

## The PRD open questions and where the SDD stands on each

The ten open questions are in `02-Scope/open-questions.md`. On **2026-12-01** Mostafa settled six of them (OQ-01, OQ-02 partly, OQ-03, OQ-05, OQ-06, OQ-07).
**OQ-04, OQ-08 and OQ-10 are still open.**
OQ-09 is partly confirmed. Seven ADRs are **Status: Accepted**: the owner accepted ADR-001, ADR-003, ADR-005, ADR-006, ADR-007, ADR-008 and ADR-009 on 2026-12-08. ADR-002 and ADR-004 stay **Superseded (partly)**, and the drone-camera part of ADR-002 is still Proposed.

| OQ | Topic | Status in the SDD | ADR |
| :-- | :-- | :-- | :-- |
| OQ-1 | Camera and transport | **Resolved (2026-12-01).** The primary camera is the phone camera. The location is recorded at the moment of capture and bound to the affected plant. The model is source-agnostic, and the drone camera path is TBD | ADR-008 |
| OQ-2 | Drone image import and GPS source | **Partly resolved (2026-12-01).** The phone path is App to Backend to App (the App reads the result from the Backend; there is no App to App). **The drone path and its GPS source are still TBD**: a drone that captures on its own needs its own GPS (EXIF or a telemetry log), not the phone's | ADR-008 |
| OQ-3 | Sensors are independent of image analysis | **Resolved (2026-12-01).** Sensors are fully independent of image analysis: no link between a sensor reading and a detection or an AI result. Readings are periodic, stored as their own records, and read as their own stream. The camera is event-driven. The sensor-derived risk ratio is still TBD (TBD-RISK-01) | ADR-006 |
| OQ-4 | Model and taxonomy | **TBD.** The contract is fixed and the model is open (YOLOv8 candidate) | ADR-003 |
| OQ-5 | Backend stack | **Resolved (2026-12-01).** FastAPI. `openapi.yaml` is the contract FastAPI implements, and it is generated from the code from here on | ADR-005 |
| OQ-6 | Telemetry protocol and cadence | **Resolved (2026-12-01).** HTTP REST POST every 5 to 15 minutes, the ESP32 deep-sleeps between reports. No MQTT, no broker, no permanent connection | ADR-006 |
| OQ-7 | Map / Local DB / Firebase | **Resolved (2026-12-01).** `flutter_map` with OpenStreetMap. SQLite via `sqflite` (ADR-007, accepted 2026-12-08), not Hive. Firebase is an optional fallback for auth and push only, and Storage is not used | ADR-007 |
| OQ-8 | Drone autonomous navigation | **Out of scope (the PRD confirms it). Still open** under a temporary assumption: no flight control in the first release | None |
| OQ-09 | Notification events | **The capability is in v1 (FR-SETT-05); the event list, provider and category controls remain TBD** | I11 |
| OQ-10 | Retained node reactivation | **The route is TBD:** `PATCH is_active=true`, pairing again, or issuing a new API key; `PATCH` cannot set `field_id` or mint an API key | None |

## Decisions of 2026-12-02 (the SDD review)

Mostafa reviewed the SDD on 2026-12-02 and asked for five problems to be fixed. The decisions taken are recorded here because the PRD was silent about them:

| # | Decision | Why | Applied in |
| :-- | :-- | :-- | :-- |
| D-01 | **Any registered user can create a farm and becomes its Owner.** `POST /farms` checks identity only; the farm and the membership are created in one transaction, and the Backend sets the role | The check used to look in `farm_members` before the farm existed, which made the first farm in the system impossible | `06-cross-cutting/auth-and-roles.md`, `03-api/openapi.yaml` |
| D-02 | **`x-roles` got a vocabulary**: `public` / `authenticated` / `node` / the four role names | Every operation carried a farm role, including `POST /auth/register`, which has no farm at all | `03-api/conventions.md`, `auth-and-roles.md` |
| D-03 | ~~**The disclaimer is stored with the detection** (`detections.disclaimer`)~~. **Superseded 2026-12-03 by D-17**: the notice is a Backend constant served in the request language and is not stored | The stored copy existed only so the App could read the notice; once the App is bilingual the copy is a second source of truth that can drift from the constant | `02-data/erd.md`, `data-dictionary.md`, I2, D4, openapi |
| D-04 | **The sync path became fully sequential**: the `Uploading → Completed` shortcut was removed, and `200 completed` goes through `processing` first | FR-SYNC-03 and AC-06.3 ("without illegal state skips") | `04-flows/D8-sync-state-machine.md`, D5 |
| D-05 | **`POST /auth/password-reset/request` and `/confirm` were added**, over free SMTP with the token stored as a hash | Not in the PRD, but without it an account is locked forever when the password is forgotten. The cost is zero | `auth-and-roles.md`, `errors.md`, `deployment.md`, openapi |
| D-06 | **`PATCH`/`DELETE` for sensor nodes, and a conversations list for the chat** | The PRD required these operations (FR-MON-02, FR-AGT-04) and there was no endpoint for them | openapi, `data-dictionary.md` |
| D-07 | **Email verification (FR-AUTH-05)**: `POST /auth/email-verification/resend` plus `users.email_verified_at`. The notice is not a blocker: login and every operation work before verification | The PRD gained the requirement and the SDD had no verification operation, so it had to be added rather than left as a requirement with no contract | `auth-and-roles.md`, openapi, `data-dictionary.md` |
| D-08 | **The active farm moved to the Backend**: `GET /farms/active` and `PUT /farms/active` plus `users.active_farm_id` | The PRD asked for the endpoint and the SDD said the choice lived only in the App: there was no single source of truth, and the choice did not survive a device change or a reinstall | openapi, `data-dictionary.md`, `erd.md`, `auth-and-roles.md` |
| D-09 | **The "no farm yet" state is defined**: `GET /farms/active` returns `404 NO_ACTIVE_FARM`, and `GET /farms` returns an empty list | The state exists in reality (every new account) and was defined nowhere, so Flutter would have guessed it | openapi, `errors.md`, `auth-and-roles.md` |
| D-10 | **`POST /farms` with no clear response**: no automatic resubmission, and `GET /farms` is read first (FR-FRM-06) | Creation is not idempotent, so a blind retry turns one intention into two farms | `errors.md`, `auth-and-roles.md`, openapi, `conventions.md` |

## Decisions of 2026-12-03 (the blocker-removal round)

The PRD-to-SDD match check turned up five things that stop the team. The decisions taken:

| # | Decision | Why | Applied in |
| :-- | :-- | :-- | :-- |
| D-11 | **The dashboard has no priority and no severity**: the word priority was removed from the PRD, and the dashboard shows the latest detections by recency plus the readings whose humidity is above 90% (the baseline in UC-02). The marker is an App display rule (`FUNGAL_RISK_HUMIDITY_PCT = 90`); there is no column and no model | The PRD asked for priority alerts and the SDD had no severity column or field, so the first screen could not be built as written. There is also no data to derive a severity from | `FR-01-dashboard.md`, `AC-01.1`, openapi (`getDashboard`), I2 |
| D-12 | **Nearby readings**: the detection detail returns `nearby_readings`, the readings of the same field in a window around `captured_at` (± 30 minutes by default, or `from`/`to`), read at request time. There is no link column, and ADR-006 stands as written | The PRD asked for concurrent sensor readings on every record, and the SDD explicitly forbids any link between `sensor_readings` and a detection. The window answers the question without breaking the decision | `FR-04`, `AC-04.1`, `getDetection`/`DetectionDetail`, I2, `data-dictionary.md` |
| D-13 | **Detection review left v1**: `PUT /detections/{id}/review`, `detection_reviews` and the `Review`/`ReviewRequest` schemas were removed from the contract, and the deferral is recorded below | It was a proposed feature (F-04) with no requirement in the PRD, and it needs a reviewer screen and a reviewer role rule. Removing it removes work rather than adding it | openapi, `data-dictionary.md`, `erd.md`, `auth-and-roles.md`, `matrix.md` |
| D-14 | **QR pairing of nodes entered v1**: `FR-MON-06` and `AC-03.5`. `POST /fields/{id}/sensor-nodes` now takes the `hardware_id` read from the QR code (unique), and a duplicate returns `409 NODE_ALREADY_PAIRED` | F17 was proposed and had no requirement, but without it there is no way to bind a node to a field, which means no telemetry arrives at all | openapi, `data-dictionary.md`, `erd.md`, `errors.md`, `matrix.md`, I9, PRD `FR-03` and the RTM |
| D-15 | **The assignment role is separate from the account role**: `AssignmentRole` has three values (`farm_manager`, `agronomist`, `worker`); `owner` belongs to the farm and cannot be assigned | `Role` contained `owner` and `POST /members` accepted it, which put the PRD (three assignable roles) and the API in direct conflict | openapi, `auth-and-roles.md`, PRD `FR-FRM-05` |

## Decisions of 2026-12-03 (closing the email-verification loop)

| # | Decision | Why | Applied in |
| :-- | :-- | :-- | :-- |
| D-17 | **The disclaimer is one Backend constant, not a column**: `DISCLAIMER_TEXT` holds the notice in `ar` and `en` and is served in the request language on every detection read and every Agent reply. `detections.disclaimer` and `chat_messages.disclaimer` are removed | With two languages a stored copy needs two columns and can drift from the constant that generates it. One constant, one source, nothing to keep in sync | `02-data/erd.md`, `data-dictionary.md`, I2, I5, D4, D7, openapi |
| D-16 | **The email-verification loop is complete**: `POST /auth/email-verification/confirm` takes `{token}` from the link in the email and returns `UserProfile`. The token is verified as a hash and is cleared with its expiry the moment confirmation succeeds; a wrong, expired or already-used token returns `400 VERIFICATION_TOKEN_INVALID` | D-07 added sending only: no operation consumed the token in the email, so `email_verified_at` could never be written and the banner could never disappear. An incomplete loop is not a missing feature | openapi, `auth-and-roles.md`, `errors.md`, `matrix.md`, I9 |

## Decisions of 2026-12-08 (the ADR statuses)

The owner answered the nine-ADR list on 2026-12-08 and accepted the seven that were still Proposed. The two partly superseded ADRs keep their status: the drone-camera part of ADR-002 stays Proposed, and ADR-004 is covered by ADR-007.

| # | Decision | Why | Applied in |
| :-- | :-- | :-- | :-- |
| D-18 | **ADR-001 is Accepted**: the modular monolith with FastAPI, PostgreSQL, JWT, one container on Render or Railway and an Object Store | C3: the owner accepted the proposal, so it is a decision and no longer a proposal. The middle path stays undecided | `07-adr/ADR-001-backend-shape.md` |
| D-19 | **ADR-003 is Accepted**: server-side inference behind one fixed contract, the model left open | Same acceptance (C3). OQ-4 (model, taxonomy, dataset) stays open inside it | `07-adr/ADR-003-ai-inference.md` |
| D-20 | **ADR-005 is Accepted**: the Backend is FastAPI | Same acceptance (C3) | `07-adr/ADR-005-fastapi-backend.md` |
| D-21 | **ADR-006 is Accepted**: periodic sensor telemetry over HTTP REST, sensors independent of images, App polling | Same acceptance (C3). TBD-RISK-01 stays open | `07-adr/ADR-006-telemetry-http-rest.md` |
| D-22 | **ADR-007 is Accepted, and the local storage is `sqflite`**, not `drift` | Same acceptance (C3). This closes the `drift`-versus-`sqflite` item that ADR-007 item 2 and the ADR-004 banner had left to the Flutter track | `07-adr/ADR-007-flutter-mobile-stack.md` |
| D-23 | **ADR-008 is Accepted**: the phone camera is the primary camera, no live stream, the drone path stays TBD | Same acceptance (C3). OQ-2 (the drone) stays open | `07-adr/ADR-008-camera-mobile-primary.md` |
| D-24 | **ADR-009 is Accepted**: a hosted LLM on a free plan with local RAG, and an open model as the local fallback | Same acceptance (C3). The provider, the model and the library stay with the AI track | `07-adr/ADR-009-ai-agent-llm.md` |

ADR-002 stays **Superseded (partly)**: the telemetry half is ADR-006 and the camera half is ADR-008, and the drone-camera part remains Proposed. ADR-004 stays **Superseded (partly)** by ADR-007, which now also settles `sqflite` over `drift`.

## Deferred (not in v1)

| Item | Why |
| :-- | :-- |
| Detection review (F-04) | A proposed feature with no requirement. It needs a reviewer screen, a rule for who reviews, and a table. The endpoint and the table were removed from the contract on 2026-12-03 |
| Severity / priority alerts | Needs real data from a season or from model trials. The dashboard shows the latest detections plus the readings that crossed the baseline up to that point |

Two rules that have not changed: the PRD is still the source of truth, and anything not in it is recorded here as a decision, not as a requirement.

## Other TBDs found while writing (not in the OQ table)

- **I2 delivery**: settled (2026-12-01). The App reads from the Backend by polling, and the monitoring screen polls every 10 to 15 seconds. No websockets. The polling interval for the detection result itself is still TBD (Flutter + Backend).
- **Maximum image size and supported formats**: not set in the PRD. Value TBD (AI + Backend).
- **Where the AI Service is hosted and whether there is a GPU**: CAP-AI-05 says GPU hosting is TBD. The proposed deployment assumes CPU in the same container.
- **The LLM / RAG behind the AI Agent**: belongs to the AI track and is not mentioned in the PRD. It now has **ADR-009 (Accepted 2026-12-08)** with the free options and a recommendation; the final decision is still the AI track's. The SDD defines only the contract (I5).
- **Taxonomy names** (crops and pathogens): OQ-4.
- **Notifications**: the capability is in v1 under FR-SETT-05; the event list, delivery transport, and category controls remain TBD under OQ-09. FR-SETT-02 (notification preferences) was retired on 2026-12-02 and is not revived, and no preferences screen is specified. I11 defines the notification payload and adds no device-registration endpoint until the transport is chosen. The API carries preferred_language for the interface language.
- **The sensor-derived risk ratio**: not calculated in v1; recorded below as TBD-RISK-01.

## TBD-RISK-01: the sensor-derived risk ratio (recorded 2026-12-01)

**Status:** No sensor-derived risk ratio is calculated in v1 because no approved formula or risk-ratio thresholds exist. TBD-RISK-01 remains open; agronomic research is required before any future design.

**What is known**
- Available inputs: air temperature and air humidity from the DHT22, soil moisture from the capacitive probe, and soil temperature from the DS18B20 (optional).
- The Backend stores and returns the raw periodic readings; the App displays them as received.
- Sensor readings are periodic (every 5 to 15 minutes) and fully independent of images; there is no link to any detection.

**What is unknown**
- The equation itself.
- The thresholds.
- The calibration for each soil type.
- Whether the ratio varies per crop or is one for all farms.

**Owner:** Mostafa (the agronomic research). The Backend owner implements once the decision is made.

**Effect on the SDD today:** zero on the contracts. There is no endpoint, column or field in the API or the DB. The only placeholder is a comment in `03-api/openapi.yaml` (the sensor paths and `Dashboard`) and in `01-integration/contracts/I2-results-delivery.md`.
