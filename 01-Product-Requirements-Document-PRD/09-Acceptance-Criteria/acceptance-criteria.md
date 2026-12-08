# System Acceptance Criteria (AC)

> **Status**: Draft – Derived from Source File  
> **Module**: PRD / Quality Assurance Gates  
> **Source Reference**: `Source File.docx` (§3)

---

## 1. Quality Acceptance Framework

Criteria in the acceptance verification matrix correspond either to functional bullets in Section 3 of `Source File.docx` or, for cross-cutting criteria, to CAP-* and NFR-* requirements in the PRD. Features must achieve verified **Pass** status across all criteria prior to release baseline approval.

---

## 2. Acceptance Verification Matrix

| AC ID | Target Feature | Acceptance Verification Criterion | Verification Method | Pass / Fail Condition |
| :--- | :--- | :--- | :--- | :--- |
| **AC-01.1** | Dashboard | System renders active farm name, latest disease detections (newest first, no ranking), and recent sensor telemetry (temperature, humidity, moisture), with any reading above the 90% humidity baseline visibly marked. | UI & Integration Test | **Pass**: All three data categories populate correctly from backend without null crashes, detections appear newest first, and a reading above the baseline is marked while one below it is not. |
| **AC-01.2** | Dashboard | Tapping any of the six navigation shortcuts navigates to Map, Monitoring, Missions, History, Analytics, or Reports. | Functional UI Test | **Pass**: 100% of shortcut routes transition to the intended destination screen. |
| **AC-01.3** | Dashboard | When offline records exist locally, a visible pending sync badge displays the exact un-uploaded record count. | Offline Functional Test | **Pass**: Badge matches local database queue count and disappears when sync reaches 0. |
| **AC-01.4** | Dashboard | Weather forecast panel renders ambient conditions when connected to a valid weather data source. | Integration Test | **Pass**: Weather panel displays temperature/forecast without layout overflow. |
| **AC-02.1** | Farm Map | Interactive map renders the active Farm View: every registered field polygon of the selected farm. A farm has no polygon of its own and none is expected. | Geospatial Verification | **Pass**: Every field of the active farm renders its polygon from registered boundary coordinates; no farm-level outline is drawn or required. |
| **AC-02.2** | Farm Map | Recorded disease detections with valid GPS plot as distinct visual markers on the map canvas. | Geospatial Verification | **Pass**: Markers render within correct field polygon boundaries. |
| **AC-02.3** | Farm Map | Tapping a disease marker opens a detail view displaying foliage photo, disease label, timestamp, and confidence score. | UI Verification | **Pass**: Modal displays photo, pathogen name, timestamp, and confidence percentage. |
| **AC-02.4** | Farm Map | Map canvas responds to zoom, pan, and bounds-fitting across the fields of the active farm and affected parcels; changing the active farm reloads the canvas to the new farm. | Gestural Verification | **Pass**: 60fps pan/zoom interaction without rendering artifacts or crashes; the canvas reloads to the selected farm on switch. |
| **AC-03.1** | Live Monitoring | Live monitoring displays incoming temperature, humidity, soil moisture readings, and device online/offline status. | Telemetry Ingestion Test | **Pass**: Ingested sensor metrics update UI within one polling interval (10 to 15 seconds) of the Backend recording them. |
| **AC-03.2** | Live Monitoring | Each photo captured with the mobile phone camera appears on the monitoring screen with its processing state and, once completed, with its diagnosis. No live stream is offered. | Capture Pipeline Test | **Pass**: The captured photo appears with `processing`, then the diagnosis replaces it, and no stream or continuous preview connection is opened. |
| **AC-03.3** | Live Monitoring | Backend-generated disease analysis results appear in monitoring view and open full diagnostic details. | End-to-End Pipeline Test | **Pass**: Inference output surfaces in monitoring feed with clickable detail access. |
| **AC-03.4** | Live Monitoring | Client polls the Backend every 10 to 15 seconds and nodes report by HTTP REST POST every ~5 to 15 minutes. | Cadence Ingestion Test | **Pass**: Client renders the latest stored reading at each poll; no MQTT or websocket connection is used. |
| **AC-03.5** | Live Monitoring | Owner or Farm Manager links a physical sensor node to a field by scanning the QR code on its enclosure, and an active code cannot be linked twice. | Node Pairing Test | **Pass**: Scanning a new code creates a node under the chosen field and shows its key once; scanning a code assigned to an active node returns `409 NODE_ALREADY_PAIRED` and creates no second node; a Worker attempt returns `403`. |
| **AC-03.6** | Live Monitoring | A node can be renamed and removed; a removed node leaves monitoring and keeps its past readings; its code can be paired again. | Node Lifecycle Test | **Pass**: Rename shows the new name in monitoring; removal drops the node from monitoring while history stays; pairing the same `hardware_id` to another field reactivates the same row with a new credential; readings already stored before re-pairing remain associated with the original field and are not attributed to the new field. |
| **AC-04.1** | History & Details | Historical log displays disease name, photo, date/time, GPS coordinates, confidence score, and the sensor readings from the same field within the window around the capture time. | Database Query Test | **Pass**: Complete historical record renders all required evidence fields; the readings shown belong to the same field and fall inside the window, and a record with no readings in that window renders without them. |
| **AC-04.2** | History & Details | Applying filters by farm, field, date range, and disease classification isolates matching records. | Data Filter Test | **Pass**: Query results contain only records satisfying 100% of selected filter parameters. |
| **AC-04.3** | History & Details | Selecting "Open on Map" from a historical finding centers the Farm Map on the finding's GPS coordinates. | Cross-Module Navigation | **Pass**: Map re-centers on coordinate pin with detail modal open. |
| **AC-05.1** | Settings & Profile | User can view and edit profile details, persisting updates across mobile and backend. | Account Management Test | **Pass**: Updated profile attributes persist across app restarts and database queries. |
| **AC-05.3** | Settings & Profile | Interface displays active connectivity status, sync queue health, and enables secure logout. | Session Security Test | **Pass**: Logout clears cached authentication tokens and returns to login gate. |
| **AC-05.4** | Settings & Profile | A notification triggered by the Backend reaches the device and opens the screen it refers to. The event list is TBD (`OQ-09`). | Notification Transport Test | **Pass**: The test notification is delivered and opens the referenced screen; event-specific criteria are added when `OQ-09` closes. |
| **AC-06.1** | Offline Mode | App persists captured photos, sensor logs, and coordinate metadata to local storage when offline. | Airplane Mode Storage Test| **Pass**: 100% of offline captures survive app kill and device reboot in local storage. |
| **AC-06.2** | Offline Mode | Restoring network connection initiates automatic background upload of queued records to Backend. | Network State Listener | **Pass**: Upload sequence triggers within 5 seconds of network restoration. |
| **AC-06.3** | Offline Mode | Queued items transition sequentially through `Pending Upload`, `Uploading`, `Processing`, `Completed`, `Failed`. | State Machine Test | **Pass**: Every sync item logs each of the five states without illegal state skips. |
| **AC-06.4** | Offline Mode | Repeated upload attempts triggered by dropped connections do not create duplicate records on backend. | Idempotency Test | **Pass**: 5 repeated uploads of identical payload result in exactly 1 backend record. |
| **AC-06.5** | Offline Mode | UI explicitly indicates that new backend disease results require successful upload and processing. | UI Content Verification | **Pass**: Offline items show "Awaiting Upload / Processing" rather than fake results. |
| **AC-07.1** | Farm Analytics | Analytics dashboard compares pathogen detection counts by day and week. | Metric Aggregation Test | **Pass**: Daily and weekly aggregated totals match raw inspection database records. |
| **AC-07.2** | Farm Analytics | Analytics engine computes and displays most frequently detected diseases and persistent problem areas. | Ranking Algorithm Test | **Pass**: Diseases are ranked correctly by frequency; recurring problem zones highlighted. |
| **AC-07.3** | Farm Analytics | Visual trend charts and map summaries update when filtered by specific farm or individual field. | Analytics UI Test | **Pass**: Charts dynamically recalculate values matching selected spatial filter. |
| **AC-08.1** | Scouting Missions | User can create a scouting mission by selecting farm, field, inspection area, or coordinate target. | Mission Creation Test | **Pass**: Mission entity is created with correct spatial boundary association. |
| **AC-08.2** | Scouting Missions | Mission view presents assigned inspection checklist with interactive check-off controls. | Checklist UI Test | **Pass**: Check-off actions persist and reflect completion progress percentage. |
| **AC-08.3** | Scouting Missions | Mission transitions through `Pending`, `In Progress`, and `Completed` lifecycle states. | Mission Lifecycle Test | **Pass**: Mission status updates correctly upon initial start and final task completion. |
| **AC-08.4** | Scouting Missions | Mission workflow adheres to scope boundary: no autonomous drone waypoint flight commands emitted. | Architectural Guardrail | **Pass**: Zero MAVLink/autopilot execution calls verified in mission code. |
| **AC-09.1** | Export Reports | System compiles foliage photos, disease labels, capture timestamps, and GPS coordinates into a formatted PDF. | PDF Parsing Test | **Pass**: Generated PDF contains all inspection findings without corrupted text/images. |
| **AC-09.2** | Export Reports | Exported PDF includes the temperature, humidity, and soil moisture readings recorded in the same field over the period the report covers. | Report Generation Test | **Pass**: Sensor telemetry table appears in the PDF for a field with readings inside the covered period, and a field with no readings in that period produces the report without it. |
| **AC-09.3** | Export Reports | User can save PDF to device storage and share via native mobile OS share sheets. | Native Integration Test | **Pass**: OS share sheet launches with valid binary PDF attachment. |
| **AC-10.1** | Multi-Farm & Field | User can create and manage multiple farms and add multiple registered fields under each farm. | Hierarchical Data Test | **Pass**: User account binds cleanly to N farms, each containing M independent fields. |
| **AC-10.2** | Multi-Farm & Field | Sensors, detections, missions, and history remain isolated within their registered farm and field. | Multi-Tenant Data Test | **Pass**: Zero cross-farm data leakage observed in queries or UI displays. |
| **AC-10.3** | Multi-Farm & Field | Switching active farm selector reloads dashboard, map, and telemetry to selected farm immediately. | UI State Context Test | **Pass**: All views refresh to target farm context within 500ms of selector change. |
| **AC-10.4** | Multi-Farm & Field | Owner adds a registered user to a farm by email and assigns a farm role; membership takes effect with no invitation or acceptance step. | Membership Test | **Pass**: The added user sees the farm on next load with the assigned role and performs no acceptance action; an unregistered address fails with a reported reason. |
| **AC-10.5** | Multi-Farm & Field | Farm creation that ends without a definite server response is not resubmitted automatically; the farm list is checked first. | Failure Handling Test | **Pass**: After an interrupted creation the app re-reads the farm list and does not resubmit when the farm exists; it offers resubmission only when it does not. |
| **AC-10.6** | Multi-Farm & Field | An Owner changes a member's role and removes a member, and the farm never loses its last Owner. | Membership Administration Test | **Pass**: A role change applies on the member's next load; a removal drops the farm from their switcher; removing the last Owner returns `409 LAST_OWNER` and changes nothing; a self-removal is refused. |
| **AC-10.7** | Multi-Farm & Field | When an authenticated user has no active farm, the application displays the Create-a-Farm screen instead of a not-found screen. | No-Active-Farm UI Test | **Pass**: `GET /farms/active` returns `404 NO_ACTIVE_FARM`; the app displays the S08 Create-a-Farm screen, not a not-found screen. |
| **AC-11.1** | Camera Submission | System captures foliage photo via the mobile phone camera. Field camera and external drone import: TBD. | Image Capture Test | **Pass**: Photo buffer is loaded into memory without resolution degradation. |
| **AC-11.2** | Camera Submission | Image is packaged with the capture timestamp recorded at the moment of capture; GPS coordinates are included only when available. | Metadata Extraction | **Pass**: A payload with a GPS fix contains coordinates and an ISO capture timestamp; a payload without a GPS fix contains the capture timestamp and no GPS coordinates. |
| **AC-11.3** | Camera Submission | Payload transmits through agreed communication pathway to Central Backend. | Network Transport Test | **Pass**: Backend confirms reception with HTTP 200/202 status code. |
| **AC-12.1** | AI Agent | Agent accepts natural language questions regarding crop diseases and returns agronomic explanations. | Conversational Q&A Test | **Pass**: Agent produces relevant, coherent answers to plant pathology inquiries. |
| **AC-12.2** | AI Agent | Ask Agro on a completed detection opens the conversation with the detection result and the image attached, and the reply refers to both. A follow-up on the same plant needs no second upload. | Multi-Modal Dialogue Test | **Pass**: The conversation shows the attachment, the reply references the detected label and the attached image, and the follow-up is answered from the attachment. |
| **AC-12.3** | AI Agent | Agent structures guidance to include symptoms, underlying causes, potential effects, and treatments. | Response Structure Test | **Pass**: Output contains discrete sections for symptoms, causes, and treatments. |
| **AC-12.4** | AI Agent | Agent maintains multi-turn context and incorporates active farm detection history when relevant. | Context Retention Test | **Pass**: Follow-up queries correctly reference entities mentioned in previous turn. |
| **AC-12.5** | AI Agent | 100% of agent diagnostic outputs include the mandatory advisory disclaimer communicating uncertainty. | Safety Guardrail Test | **Pass**: Automated string assertion confirms disclaimer is present in every response. |

> **AC-05.2 was removed on 2026-12-02** with `FR-SETT-02` (application and notification preferences). The ID is retired and is not reused.

---

## 3. Authentication Acceptance Criteria `[Confirmed]` (Decision: 2026-12-02)

These criteria cover `FR-00-authentication.md`. They are separated from the feature matrix above because authentication is a precondition for every feature rather than a feature in the `§3` baseline.

| AC ID | Target Feature | Acceptance Verification Criterion | Verification Method | Pass / Fail Condition |
| :--- | :--- | :--- | :--- | :--- |
| **AC-AUTH-01** | Authentication | Valid email and password returns an access and a refresh token and opens the authenticated shell; a wrong password shows a field-level error and triggers no refresh. | Session Test | **Pass**: Both tokens stored on success; `INVALID_CREDENTIALS` shown on failure with no token stored and no refresh attempt. |
| **AC-AUTH-02** | Authentication | Registration returns a session immediately and is not gated on email verification. | Registration Test | **Pass**: Tokens returned and the authenticated shell opens with no verification prompt; a duplicate email shows `EMAIL_ALREADY_REGISTERED` on the email field. |
| **AC-AUTH-03** | Authentication | An expired access token is refreshed once without prompting for credentials; a rejected refresh returns to the authentication entry screen. | Token Lifecycle Test | **Pass**: The refresh happens once and the request completes; a rejected refresh clears both stored tokens. |
| **AC-AUTH-04** | Authentication | Logout revokes the refresh token server-side, rejects an access token carrying the old `token_version` on its next request, and clears local credentials. | Session Termination Test | **Pass**: A refresh attempt after logout is rejected; a request using an access token with the old `token_version` returns `401 UNAUTHENTICATED`; no tokens remain on the device. |
| **AC-AUTH-05** | Authentication | The unverified-email notification appears after registration and blocks nothing; opening the emailed link verifies the address and the notification disappears. | Non-Blocking Verification Test | **Pass**: Banner visible and every module reachable while `UserProfile.email_verified` is false; `POST /auth/email-verification/confirm` with the emailed token returns `200` with `email_verified: true` and the banner is absent on the next load; a reused or expired token returns `400 VERIFICATION_TOKEN_INVALID` and the address stays unverified; `POST /auth/email-verification/resend` returns `202` either way. |
| **AC-AUTH-06** | Authentication | A password reset request returns the same acknowledgement for a registered and an unregistered address. | Enumeration Resistance Test | **Pass**: Identical status and body for both cases. |
| **AC-AUTH-07** | Authentication | A valid reset token sets a new password; an invalid, expired, or reused token is rejected distinctly. | Reset Token Test | **Pass**: The new password works; reuse returns `RESET_TOKEN_INVALID` and prompts for a new link. |
| **AC-AUTH-08** | Authentication | An authenticated user with an expired token opens cached data offline; permissions are revalidated on reconnect; local records stay scoped to their account. | Offline Session Test | **Pass**: Cached screens open offline with the offline indicator and last-sync time; a revoked membership disappears on reconnect and queued uploads are rejected rather than reported as synced; a second account sees none of the first account's records. |

## 4. Cross-Cutting Acceptance Criteria

### AC-XC-01 — CAP-AI-01

- **Criterion**: Submitted foliage imagery reaches the Central Backend and inference executes there; on-device neural execution is not the primary path.
- **Test type**: Code inspection and network trace.
- **Pass condition**: The trace shows the submitted image reaching the Central Backend and inference executing there, and code inspection confirms that on-device neural execution is not the primary operational path.
- **PRD source**: `01-Product-Requirements-Document-PRD/05-Functional-Requirements/disease-detection.md:32`.

### AC-XC-02 — CAP-AI-03

- **Criterion**: Record whether the selected model architecture supports localization. When supported, the response carries normalized bounding-box coordinates; when not supported, bounding boxes are not required.
- **Test type**: Response contract test.
- **Pass condition**: The evidence records the supported or not-supported branch. The supported branch passes only when normalized bounding-box coordinates are present; the not-supported branch is recorded without requiring coordinates.
- **PRD source**: `01-Product-Requirements-Document-PRD/05-Functional-Requirements/disease-detection.md:42`.

### AC-XC-03 — CAP-IOT-03, NFR-ARCH-03

- **Criterion**: The firmware is implemented in C++ against the Arduino framework on ESP32, and its GPIO interface is exercised on both digital and analog pin classes.
- **Test type**: Target build and physical GPIO test.
- **Pass condition**: The firmware compiles for the ESP32 Arduino target; both pin classes are exercised; the test record names each pin exercised and the sensor connected to it, or records that no sensor was connected to that pin.
- **PRD source**: `01-Product-Requirements-Document-PRD/05-Functional-Requirements/sensor-data.md:62`; `01-Product-Requirements-Document-PRD/06-Non-Functional-Requirements/non-functional-requirements.md:30`.

### AC-XC-04 — NFR-ARCH-03, CAP-IOT-03

- **Criterion**: Firmware for every physical ground node in the v1 build compiles for the ESP32 Arduino target from C++ sources.
- **Test type**: Continuous compilation check of firmware source.
- **Pass condition**: The build record identifies every physical ground node in the v1 build and shows a successful ESP32 Arduino-target build from C++ sources for each node.
- **PRD source**: `01-Product-Requirements-Document-PRD/06-Non-Functional-Requirements/non-functional-requirements.md:30`; `01-Product-Requirements-Document-PRD/05-Functional-Requirements/sensor-data.md:62`.

### AC-XC-05 — CAP-IOT-05, NFR-PERF-02

- **Criterion**: At the PRD's 5- and 15-minute cycles, the node sends plain HTTP REST POST reports, uses no MQTT or websocket, and enters deep sleep between reports.
- **Test type**: Physical-node protocol and sleep test.
- **Pass condition**: At both cycles, the evidence confirms HTTP REST POST reporting, no MQTT or websocket use, and deep sleep between reports. State whether sleep was verified by current-draw measurement or firmware inspection; do not apply a battery threshold.
- **PRD source**: `01-Product-Requirements-Document-PRD/05-Functional-Requirements/sensor-data.md:76`; `01-Product-Requirements-Document-PRD/06-Non-Functional-Requirements/non-functional-requirements.md:95`.

### AC-XC-06 — NFR-PERF-02

- **Criterion**: Record battery discharge during telemetry cycles of 5, 10, and 15 minutes.
- **Test type**: Battery measurement.
- **Pass condition**: The measured discharge and its units are recorded for each of the three cycles. This criterion records measurements only; it has no threshold and does not claim that NFR-PERF-02 is met.
- **PRD source**: `01-Product-Requirements-Document-PRD/06-Non-Functional-Requirements/non-functional-requirements.md:97`.

### AC-XC-07 — NFR-SAFE-01

- **Criterion**: The advisory uncertainty notice appears on a completed detection's detail view and on an Agent reply, in the active language.
- **Test type**: Localized UI test.
- **Pass condition**: In each tested active language, the notice is visible on both the completed detection detail view and the Agent reply.
- **PRD source**: `01-Product-Requirements-Document-PRD/06-Non-Functional-Requirements/non-functional-requirements.md:58`.

### AC-XC-08 — NFR-SAFE-02

- **Criterion**: Where a recommendation supports references and confidence, it shows both.
- **Test type**: Agent response test.
- **Pass condition**: The evidence records whether the exercised recommendation supports references and confidence. If supported, both references and confidence are present in the recommendation.
- **PRD source**: `01-Product-Requirements-Document-PRD/06-Non-Functional-Requirements/non-functional-requirements.md:63`.

### AC-XC-09 — NFR-USE-01

- **Criterion**: The language switch works, and interface strings, menus, labels, alerts, validation messages, and report templates exist in Arabic (RTL) and English (LTR). The advisory notice matches the `DISCLAIMER_TEXT` entry for the active language.
- **Test type**: Localization and RTL/LTR UI test.
- **Pass condition**: Switching languages displays the specified interface content in both languages with the corresponding RTL/LTR direction, and the notice matches the `DISCLAIMER_TEXT` entry for the active language.
- **PRD source**: `01-Product-Requirements-Document-PRD/06-Non-Functional-Requirements/non-functional-requirements.md:72-73`.

### AC-XC-10 — NFR-USE-02

- **Criterion**: Each data-reading screen implements loading, empty, error, and offline states; each empty state offers the creating action or explains why none exists; each error is one localized sentence derived from the Backend error code, with retry only where safe; no user-visible string is hard-coded outside the bilingual catalog.
- **Test type**: Per-screen state test and catalog static check.
- **Pass condition**: Every data-reading screen passes all four state checks, empty states meet the specified action/explanation rule, errors meet the localization and safe-retry rules, and the static check finds no user-visible strings hard-coded outside the bilingual catalog.
- **PRD source**: `01-Product-Requirements-Document-PRD/06-Non-Functional-Requirements/non-functional-requirements.md:78`.

### AC-XC-11 — NFR-PERF-01

- **Criterion**: Benchmark the camera under direct midday sunlight and close-canopy shade and record the measurements.
- **Test type**: Camera image-quality measurement.
- **Pass condition**: Measurements are recorded for both specified lighting conditions. This criterion has no threshold and does not claim that NFR-PERF-01 is met.
- **PRD source**: `01-Product-Requirements-Document-PRD/06-Non-Functional-Requirements/non-functional-requirements.md:92`.
