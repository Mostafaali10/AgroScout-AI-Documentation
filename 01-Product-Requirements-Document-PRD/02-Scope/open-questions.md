# 03. Architectural Open Questions & Unfinalized Items

> **Status**: Draft – Derived from Source File  
> **Module**: PRD / Scope Definition  
> **Source Reference**: `Source File.docx` (§2, §5, §7)

---

## 1. Executive Summary `[TBD]` (Source: §7)

This document catalogs all architectural, hardware, and integration decisions explicitly identified in `Source File.docx` as **Not Yet Finalized**. These items serve as an open decision log for engineering alignment between AI, Flutter, Backend, and Embedded domain leads.

---

## 2. Open Decision Register `[TBD]` (Source: §7)

```
+-----------------------------------------------------------------------------------------------------------+
|                                    ARCHITECTURAL OPEN DECISION REGISTER                                   |
+-------+-----------------------------+--------------------------------------+------------------------------+
| ID    | Decision Topic              | Scope & Alternatives Under Study     | Impacted Engineering Domains |
+-------+-----------------------------+--------------------------------------+------------------------------+
| OQ-01 | Camera Hardware & Stream    | Confirmed: primary = mobile phone    | Embedded, Mobile, AI         |
|       |                             | camera; photo only, no live stream   |                              |
|       |                             | (2026-12-03). Drone path: TBD.       |                              |
+-------+-----------------------------+--------------------------------------+------------------------------+
| OQ-02 | Drone Ingestion & GPS       | Confirmed: mobile = app -> backend   | Embedded, Backend, Mobile    |
|       |                             | -> app. Drone image path & GPS: TBD. |                              |
+-------+-----------------------------+--------------------------------------+------------------------------+
| OQ-03 | Sensors vs Image Analysis   | Confirmed: sensors independent of    | AI, Backend, Agronomy        |
|       |                             | images; periodic; sensor risk ratio. |                              |
+-------+-----------------------------+--------------------------------------+------------------------------+
| OQ-04 | AI Model & Crop Taxonomy    | Final model (YOLOv8 candidate),      | AI, Agronomy                 |
|       |                             | supported crop species & pathogens.  |                              |
+-------+-----------------------------+--------------------------------------+------------------------------+
| OQ-05 | Backend Architecture Stack  | Confirmed: FastAPI (primary auth).   | Backend, Cloud DevOps        |
|       |                             | TBD: DB, object storage, hosting.    |                              |
+-------+-----------------------------+--------------------------------------+------------------------------+
| OQ-06 | Field Protocol & Cadence    | Confirmed: HTTP REST POST every      | Embedded, Backend            |
|       |                             | ~5-15 min; MQTT deferred.            |                              |
+-------+-----------------------------+--------------------------------------+------------------------------+
| OQ-07 | Client Mapping & Local DB   | Confirmed: flutter_map + OSM; SQLite;| Mobile (Flutter)             |
|       |                             | Firebase optional (auth/push only).  |                              |
+-------+-----------------------------+--------------------------------------+------------------------------+
| OQ-08 | Autonomous Drone Scope      | Out of initial scope; future         | Embedded, Product            |
|       |                             | autopilot flight path boundary.      |                              |
+-------+-----------------------------+--------------------------------------+------------------------------+
| OQ-09 | Notification Events         | Confirmed: notifications exist.      | Product, Backend, Flutter    |
|       |                             | TBD: which events, the provider,     |                              |
|       |                             | and whether categories are user-     |                              |
|       |                             | switchable.                          |                              |
+-------+-----------------------------+--------------------------------------+------------------------------+
| OQ-10 | Retained Node Reactivation  | Reactivation route for an inactive   | Backend, Embedded            |
|       |                             | retained node: TBD.                  |                              |
+-------+-----------------------------+--------------------------------------+------------------------------+
```

### Detailed Breakdown:

1. **OQ-01: Optical Hardware & Transmission Workflow `(Source: §5, §7)`**
   - *Description*: **[Confirmed]** The primary camera is the **mobile phone camera**. When it captures an image, the location is captured at that moment and bound to the detection when it returns as diseased. The AI model shall remain source-agnostic so that it can later run on drone imagery `(Decision: 2026-12-01, OQ-01)`. **No live stream** `(Decision: 2026-12-03)`: the camera takes a photo, the photo is processed, and the result comes back; there is no continuous video feed anywhere in the product. The drone camera path remains **[TBD]**.
   - *Candidate Solutions (drone path only, [TBD])*: ESP32-CAM or Raspberry Pi Zero 2 W + Camera Module 3.

2. **OQ-02: Aerial Drone Imagery Ingestion & Geolocation Source `(Source: §2, §7)`**
   - *Description*: **[Confirmed]** For the mobile path, the image travels mobile app -> backend -> app `(Decision: 2026-12-01, OQ-02)`. **[TBD]** The drone image path and the GPS source for drone images remain open. A drone that captures on its own needs its own GPS source (EXIF metadata or a telemetry log), not the phone's. The exact source, accuracy, and format of that coordinate metadata must still be agreed upon.

3. **OQ-03: Environmental Telemetry & Image Analysis Independence `(Source: §2, §7)`**
   - *Description*: **[Confirmed]** Sensors are independent of image analysis. Ground-node sensor readings (temperature, ambient humidity, soil moisture) are periodic and are not linked to camera images. No sensor-derived risk ratio is calculated in v1 because no approved formula or risk-ratio thresholds exist. The Backend stores and returns the raw readings; the App displays them as received `(Decision: 2026-12-01, OQ-03)`. No formula, additional thresholds, or new fields were defined by that decision.

4. **OQ-04: AI Model Selection, Target Taxonomy & Datasets `(Source: §5, §7)`**
   - *Description*: Selection of the final deep learning architecture (YOLOv8 is an active example candidate). Definition of supported crop classes, pathogen taxonomy, training/validation datasets, accuracy targets, and GPU inference hosting.

5. **OQ-05: Backend Stack, Persistence & API Contracts `(Source: §5, §7)`**
   - *Description*: **[Confirmed]** The backend framework is **FastAPI**, which is also the primary authentication provider `(Decision: 2026-12-01, OQ-05)`. **[TBD]** The primary database, binary object storage for foliage photos and the cloud hosting infrastructure remain open at PRD level; ADR-001 proposes PostgreSQL, an object store and Render or Railway, and it was accepted on 2026-12-08. **The interface contracts are no longer open**: they are written in the SDD (`03-api/openapi.yaml` and the contracts I1 to I11), and each one implements a requirement in this PRD.

6. **OQ-06: Telemetry Ingestion Protocol & Cadence `(Source: §3 F3, §5, §7)`**
   - *Description*: **[Confirmed]** ESP32 ground nodes report periodically, roughly every 5 to 15 minutes, by plain HTTP REST POST to the Backend, and deep-sleep between reports. Camera capture is event-driven. In the app, live monitoring polls the Backend every 10 to 15 seconds. MQTT and websockets are not part of the initial release; they are deferred and relevant only if drone live video enters scope `(Decision: 2026-12-01, OQ-06)`.

7. **OQ-07: Mobile Maps, Local Persistence & Firebase Delegation `(Source: §5, §7)`**
   - *Description*: **[Confirmed]** Maps use `flutter_map` with OpenStreetMap tiles. Offline mobile storage uses SQLite (sqflite, not drift). FastAPI is the primary authentication provider; Firebase is an optional fallback for authentication and push notifications only. Firebase Storage is not used; images go to the object store `(Decision: 2026-12-01, OQ-07)`.

8. **OQ-08: Autonomous Drone Navigation Boundaries `(Source: §3 F8, §7)`**
   - *Description*: Confirming that automated mission waypoint dispatch and autonomous flight-path execution remain excluded from initial development, establishing when or if flight control enters the product roadmap.

9. **OQ-09: Notification Events (Source: §3, §4, §7)**
   - *Description*: Confirmed: notifications exist `(Decision: 2026-12-03, OQ-09)`. TBD: which events, the provider, and whether categories are user-switchable.

10. **OQ-10: Retained Node Reactivation**
   - *Description*: Which route is correct for reactivating an inactive retained node: `PATCH` with `is_active: true`, pairing it again, or issuing a new API key? `PATCH` cannot set `field_id` or mint an API key. The correct route remains open.

---

## 3. Decisions Recorded on 2026-12-02 `[Confirmed]` (Decision: 2026-12-02)

These decisions were taken after the source file and are the citation target for every `(Decision: 2026-12-02)` in this PRD. They are listed here so that a reader can resolve the citation without leaving the document.

1. **Farm membership is a direct add.** The Owner adds a member by email address and assigns the farm role. There are no invitations, no acceptance step, and no join code anywhere in the product. Recorded in `FR-FRM-05`.
2. **Crop lives on the field.** A field carries a single crop attribute. No Crop Seasons entity is modelled, and there is no per-season crop history. Recorded in `FR-FRM-02`.
3. **Application and notification preferences are removed.** `FR-SETT-02` is retired rather than left as a requirement the Flutter client cannot implement, because no preference model or notification pipeline exists in the baseline. `US-05.2` and `AC-05.2` are retired with it.
4. **Google login is deferred.** Email address and password is the only authentication method in v1. No requirement is added for social login.
5. **Farm View replaces the farm polygon.** A farm is a visual grouping of its fields. There is no farm boundary in the data model and no farm boundary operation in the API. `FR-MAP-01` and `FR-MAP-04` state this, and field boundaries remain the only geometry the map draws.
6. **No farm health percentage.** No health percentage or health index is exposed in the dashboard or analytics. The sensor-derived risk ratio stays `[TBD]` under `OQ-03`.
7. **No automatic retry on farm creation.** When a farm creation request ends without a definite server response, the app checks the farm list before offering a resubmission, because farm creation is not idempotent. Recorded in `FR-FRM-06`.
8. **Notifications are a decided capability.** A notification pipeline is in the product; the event list, the provider and whether categories are user-switchable are open under `OQ-09`. Recorded as `FR-SETT-05`. The retired `FR-SETT-02` is not revived.
9. **Authentication and session are specified.** The source file has no authentication section, so `FR-00-authentication.md` records the model: email and password login, registration without an email gate, token refresh, logout, a non-blocking verification reminder, password reset request and completion, and offline session behaviour. Each requirement names its screen and its API operation; the verification reminder's operation now exists (`POST /auth/email-verification/resend`, 2026-12-02) and its acceptance criterion is no longer blocked.

---

## 4. Decisions Recorded on 2026-12-03 `[Confirmed]` (Decision: 2026-12-03)

These four decisions closed gaps the app-journey review of 2026-12-03 found between the PRD and the SDD. They are the citation target for every `(Decision: 2026-12-03)` in this PRD.

1. **The camera takes a photo; there is no live stream.** The mobile camera captures a still, the still is processed, and the result comes back. `FR-MON-03` is rewritten on that basis and streaming is out of v1 (`OQ-01`).
2. **"Ask Agro" sends the detection and the image into the conversation.** The detection detail carries an Ask Agro action; the conversation receives the detection result and the image, and the Agent answers from its own data. Recorded in `FR-AGT-02` and in the I5 contract on the SDD side.
3. **The product is bilingual.** Arabic and English, with the advisory notice served from one Backend constant held in both languages. `NFR-USE-01` moves from `[Proposed]` to `[Confirmed]`.
4. **Notifications are in the product.** The event list is not chosen yet (`OQ-09`). Recorded as `FR-SETT-05`, with `FR-SETT-02` staying retired.
