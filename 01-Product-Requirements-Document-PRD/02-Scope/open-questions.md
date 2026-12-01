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
|       |                             | camera. Drone camera path: TBD.      |                              |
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
```

### Detailed Breakdown:

1. **OQ-01: Optical Hardware & Transmission Workflow `(Source: §5, §7)`**
   - *Description*: **[Confirmed]** The primary camera is the **mobile phone camera**. When it captures an image, the location is captured at that moment and bound to the detection when it returns as diseased. The AI model shall remain source-agnostic so that it can later run on drone imagery `(Decision: 2026-12-01, OQ-01)`. The drone camera path and any live video stream remain **[TBD]**.
   - *Candidate Solutions (drone path only, [TBD])*: ESP32-CAM or Raspberry Pi Zero 2 W + Camera Module 3.

2. **OQ-02: Aerial Drone Imagery Ingestion & Geolocation Source `(Source: §2, §7)`**
   - *Description*: **[Confirmed]** For the mobile path, the image travels mobile app -> backend -> app `(Decision: 2026-12-01, OQ-02)`. **[TBD]** The drone image path and the GPS source for drone images remain open. A drone that captures on its own needs its own GPS source (EXIF metadata or a telemetry log), not the phone's. The exact source, accuracy, and format of that coordinate metadata must still be agreed upon.

3. **OQ-03: Environmental Telemetry & Image Analysis Independence `(Source: §2, §7)`**
   - *Description*: **[Confirmed]** Sensors are independent of image analysis. Ground-node sensor readings (temperature, ambient humidity, soil moisture) are periodic, are not linked to camera images, and yield a sensor-derived risk ratio on their own `(Decision: 2026-12-01, OQ-03)`. The existing sensor-side risk logic (for example, air humidity above 90% indicating fungal risk, UC-02) is the shape of that risk ratio. No formula, additional thresholds, or new fields are defined by this decision.

4. **OQ-04: AI Model Selection, Target Taxonomy & Datasets `(Source: §5, §7)`**
   - *Description*: Selection of the final deep learning architecture (YOLOv8 is an active example candidate). Definition of supported crop classes, pathogen taxonomy, training/validation datasets, accuracy targets, and GPU inference hosting.

5. **OQ-05: Backend Stack, Persistence & API Contracts `(Source: §5, §7)`**
   - *Description*: **[Confirmed]** The backend framework is **FastAPI**, which is also the primary authentication provider `(Decision: 2026-12-01, OQ-05)`. **[TBD]** The primary database, binary object storage for foliage photos, cloud hosting infrastructure, and interface contracts remain open.

6. **OQ-06: Telemetry Ingestion Protocol & Cadence `(Source: §3 F3, §5, §7)`**
   - *Description*: **[Confirmed]** ESP32 ground nodes report periodically, roughly every 5 to 15 minutes, by plain HTTP REST POST to the Backend, and deep-sleep between reports. Camera capture is event-driven. In the app, live monitoring polls the Backend every 10 to 15 seconds. MQTT and websockets are not part of the initial release; they are deferred and relevant only if drone live video enters scope `(Decision: 2026-12-01, OQ-06)`.

7. **OQ-07: Mobile Maps, Local Persistence & Firebase Delegation `(Source: §5, §7)`**
   - *Description*: **[Confirmed]** Maps use `flutter_map` with OpenStreetMap tiles. Offline mobile storage uses SQLite (drift or sqflite). FastAPI is the primary authentication provider; Firebase is an optional fallback for authentication and push notifications only. Firebase Storage is not used; images go to the object store `(Decision: 2026-12-01, OQ-07)`.

8. **OQ-08: Autonomous Drone Navigation Boundaries `(Source: §3 F8, §7)`**
   - *Description*: Confirming that automated mission waypoint dispatch and autonomous flight-path execution remain excluded from initial development, establishing when or if flight control enters the product roadmap.
