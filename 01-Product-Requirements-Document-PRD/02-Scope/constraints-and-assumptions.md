# 02. Architectural Constraints, Hardware & Software Candidates

> **Status**: Draft – Derived from Source File  
> **Module**: PRD / Scope Definition  
> **Source Reference**: `Source File.docx` (§5)

---

## 1. Hardware & Component Candidates `[Confirmed / Proposed]` (Source: §5)

### A. Ground Nodes & Physical Sensors
The field telemetry layer is implemented via modular ground nodes with the following component statuses:

| Component | Engineering Purpose | Architectural Status in Source |
| :--- | :--- | :--- |
| **ESP32 Microcontroller** | Reads analog/digital sensor values and reports ground-node data to the backend by HTTP REST POST every ~5 to 15 minutes, deep-sleeping between reports `(Source: §5; Decision: 2026-12-01, OQ-06)`. | **Core Proposed Component** `[Confirmed]` |
| **DHT22** | Digital sensor measuring ambient air temperature and relative humidity `(Source: §5)`. | **Core Proposed Sensor** `[Confirmed]` |
| **Capacitive Soil Moisture Sensor** | Probe measuring volumetric soil moisture level resistantly to corrosion `(Source: §5)`. | **Core Proposed Sensor** `[Confirmed]` |
| **Battery Voltage Monitor** | Hardware circuit reporting ground-node battery voltage to detect power depletion `(Source: §5)`. | **Optional** `[Proposed]` |
| **Leaf Wetness Sensor** | Specialized resistive/capacitive grid detecting moisture film on foliage `(Source: §5)`. | **Optional** `[Proposed]` |
| **DS18B20 Waterproof Probe** | Submersible temperature probe for specialized deep-soil or liquid thermal sensing `(Source: §5)`. | **Optional** `[Proposed]` |

### B. Optical & Camera Options `[Confirmed / TBD]` (Source: §5)
The **mobile phone camera** is the primary camera `[Confirmed]` `(Decision: 2026-12-01, OQ-01)`. The camera for the drone path is **not finalized** `[TBD]`. Three options are described below; Options 1 and 3 remain under evaluation for the drone path:

```
+--------------------------------------------------------------------------------------------------+
|                                CAMERA SELECTION TRADE-OFF MATRIX                                 |
+--------------------------+------------------------------------+----------------------------------+
| Option 1: ESP32-CAM      | Option 2: Smartphone Camera        | Option 3: RPi Zero 2 W + Cam v3  |
+--------------------------+------------------------------------+----------------------------------+
| * Low-cost testing tool. | * Superior native image quality.   | * Closest to drone camera.       |
| * Limited resolution.    | * Native on-board GPS receiver.    | * Autofocus & lower latency.     |
| * Requires close range.  | * Validates early field workflow.  | * Team estimate: ~8,000 EGP.     |
| * Needs external GPS.    | * Does not simulate drone camera.  | * Subject to budget & power.     |
+--------------------------+------------------------------------+----------------------------------+
```

1. **Option 1 — ESP32-CAM**: Low-cost module for initial verification of the end-to-end image pipeline (`camera → image/stream transfer → app/system → AI → bounding box`). Constrained by poor high-light exposure, low resolution, and transmission latency; requires a separate GPS module if coordinates must originate from the camera. Status: drone camera path, `[TBD]` `(Source: §5; Decision: 2026-12-01, OQ-01)`.
2. **Option 2 — Mobile Phone Camera** `[Confirmed]` (primary camera): Utilizes the mobile device camera and native smartphone GPS, captured at the moment the image is taken. Delivers high resolution without additional hardware; effective for manual scouting, though it does not simulate aerial drone capture. The AI model stays source-agnostic so it can later run on drone imagery `(Source: §5; Decision: 2026-12-01, OQ-01)`.
3. **Option 3 — Raspberry Pi Zero 2 W + Camera Module 3**: Higher-grade edge computer providing autofocus, superior optics, and reduced streaming latency. Considered the closest simulation of an aerial drone payload. Initial team cost estimate: approximately **8,000 EGP** (requires budget and power verification before purchase). Status: drone camera path, `[TBD]` `(Source: §5; Decision: 2026-12-01, OQ-01)`.

---

## 2. Software Architecture & Technology Candidates `[Confirmed / TBD]` (Source: §5)

The software stack combines affirmed design patterns with open technology candidates:

| Domain | Architecture / Component | Decision Status | Source Reference |
| :--- | :--- | :--- | :--- |
| **Mobile Client** | **Flutter Framework** | **Confirmed** | `§5` |
| **Mobile Architecture** | **Clean Architecture** (Domain, Data, Presentation) | **Confirmed** | `§5` |
| **Mobile State Mgmt** | **BLoC / Cubit Pattern** | **Confirmed** | `§5` |
| **Inference Location** | **Backend-Based Processing** (Centralized AI) | **Confirmed** | `§2, §5` |
| **Embedded Firmware** | **C++ / Arduino Framework** for ESP32 nodes | **Confirmed Candidate** | `§5` |
| **AI Vision Model** | **YOLOv8** (Object localization / bounding boxes) | **Candidate Under Study** `[TBD]` | `§5` |
| **Backend Framework** | **FastAPI** for application APIs, data coordination and authentication (primary auth provider). Database, object storage and hosting remain `[TBD]` | **Confirmed** `[Confirmed]` (framework only) | `§5; Decision: 2026-12-01, OQ-05` |
| **IoT Protocol** | **HTTP REST POST** for ground-node sensor telemetry, every ~5 to 15 minutes; MQTT and websockets deferred | **Confirmed** `[Confirmed]` | `§5; Decision: 2026-12-01, OQ-06` |
| **Map Rendering** | **`flutter_map`** with **OpenStreetMap** tiles | **Confirmed** `[Confirmed]` | `§5; Decision: 2026-12-01, OQ-07` |
| **Local Storage** | **SQLite** (sqflite, not drift) for offline mobile cache | **Confirmed** `[Confirmed]` | `§5; Decision: 2026-12-01, OQ-07` |
| **Firebase Cloud** | **Optional fallback** for authentication and push notifications only. FastAPI is the primary auth provider. Firebase Storage is not used; images go to the object store | **Confirmed** `[Confirmed]` (optional) | `§5; Decision: 2026-12-01, OQ-07` |
