# 01. Feature Catalog — 12 Core Baseline Features

> **Status**: Draft – Derived from Source File  
> **Module**: PRD / Product Features  
> **Source Reference**: `Source File.docx` (§3)

---

## 1. Core Feature Inventory `[Confirmed]` (Source: §3)

The following twelve features constitute the baseline functional inventory of the AgroScout AI platform.

---

### FEAT-01: Dashboard `[Confirmed]` (Source: §3 F1)
- **Objective**: Provides a centralized operational overview of the currently active farm and recent field activities.
- **Key Capabilities**:
  - Displays primary farm information and summary status.
  - Lists recent plant disease detections, newest first; no ranking, severity, or alert score in v1 `(Decision: 2026-12-03)`.
  - Presents latest telemetry readings from ground-node sensors (temperature, humidity, soil moisture).
  - Supplies one-tap navigation shortcuts to Farm Map, Live Monitoring, Scouting Missions, History, Farm Analytics, and Export Reports.
  - Displays pending offline synchronization counters when un-uploaded records exist locally.
  - Displays integrated weather information when a suitable external data feed is connected `(Source: §3 F1)`.

---

### FEAT-02: Farm Map `[Confirmed]` (Source: §3 F2)
- **Objective**: Geospatial visualization of the active Farm View (its registered fields), IoT sensor nodes, and location-linked diagnostic findings. A farm is a view that groups its fields and has no geographic outline of its own `(Decision: 2026-12-02)`.
- **Key Capabilities**:
  - Renders each field's polygon and label for the active farm, grouped as a Farm View. No farm-level outline is drawn or required `(Decision: 2026-12-02)`.
  - Plots interactive markers for disease detections when valid GPS coordinates or mapped field zones exist.
  - Enables users to tap a marker to inspect details: foliage photo, disease label, timestamp, and confidence score.
  - Supports geospatial navigation and zooming across the fields and high-infection zones of the active farm; moving between farms is done from the active farm selector `(Source: §3 F2; Decision: 2026-12-02)`.

---

### FEAT-03: Live Monitoring `[Confirmed]` (Source: §3 F3)
- **Objective**: Presents incoming or recently received environmental sensor telemetry and camera visuals.
- **Key Capabilities**:
  - Displays periodic readings (reported every ~5 to 15 minutes) of ambient air temperature, relative humidity, and soil moisture.
  - Reports hardware operational status of connected ground nodes.
  - Links a physical node to a field by scanning the QR code on its enclosure `(Source: §4 F17; Decision: 2026-12-03)`.
  - Displays the stills captured with the mobile phone camera, each one with its processing state and, once completed, its diagnosis. The camera takes a photo, the photo is processed, the result comes back; there is no live stream `(Decision: 2026-12-03)`.
  - Surfaces backend-generated disease analysis results and allows opening full detection records.
  - The app polls the Backend every 10 to 15 seconds; no MQTT or websockets in the initial release `(Source: §3 F3; Decision: 2026-12-01, OQ-01, OQ-06)`.

---

### FEAT-04: History & Details `[Confirmed]` (Source: §3 F4)
- **Objective**: Comprehensive historical repository of past field inspections, sensor logs, and visual diagnostic records.
- **Key Capabilities**:
  - Catalogs past inspections displaying disease name, leaf photo, date/time, GPS coordinates, AI confidence score, and the sensor readings from the same field around the capture time `(Decision: 2026-12-03)`.
  - Provides multi-parameter filtering by farm, registered field, date interval, and diagnosed pathogen type.
  - Allows users to select any historical record and view its precise origin on the interactive Farm Map `(Source: §3 F4)`.

---

### FEAT-05: Settings & Profile `[Confirmed]` (Source: §3 F5)
- **Objective**: User identity management and system diagnostic monitoring.
- **Key Capabilities**:
  - View and update user profile details and account security settings.
  - Monitor local network connectivity and synchronization engine health.
  - Execute secure account logout `(Source: §3 F5)`.

---

### FEAT-06: Offline Mode & Synchronization `[Confirmed]` (Source: §3 F6)
- **Objective**: Ensures unbroken field usability during intermittent or absent cellular network coverage.
- **Key Capabilities**:
  - Persists captured foliage photos, sensor telemetry, and inspection metadata safely in local device storage.
  - Automatically identifies restored network connectivity and uploads queued records to the Backend.
  - Displays explicit item statuses: `Pending Upload`, `Uploading`, `Processing`, `Completed`, and `Failed`.
  - Implements robust retry handling and idempotent deduplication to prevent duplicate records upon upload retries.
  - Enforces the system rule: *new backend disease results are not available for an offline image until that image is successfully uploaded and processed* `(Source: §3 F6)`.

---

### FEAT-07: Farm Analytics `[Confirmed]` (Source: §3 F7)
- **Objective**: Aggregates longitudinal inspection and pathogen detection trends to guide farm management.
- **Key Capabilities**:
  - Compares disease detection frequencies across daily and weekly intervals.
  - Identifies recurring pathogen outbreaks and geographically persistent problem areas.
  - Presents trends via intuitive analytical charts and map-based aggregation views.
  - Supports comparative filtering by specific farm or individual field `(Source: §3 F7)`.

---

### FEAT-08: Scouting Missions `[Confirmed]` (Source: §3 F8)
- **Objective**: Organizes, schedules, and tracks manual or drone-assisted crop inspection tasks.
- **Key Capabilities**:
  - Enables selection of target farm, parcel, inspection zone, or coordinate waypoint.
  - Creates structured mission tasks with predefined inspection checklists.
  - Tracks mission lifecycle statuses: `Pending`, `In Progress`, and `Completed`.
  - Notes explicitly: *Direct drone flight-path control or autonomous navigation is not confirmed for the initial scope* `(Source: §3 F8)`.

---

### FEAT-09: Export Reports `[Confirmed]` (Source: §3 F9)
- **Objective**: Generates shareable, printable PDF agronomic inspection reports for field records and agricultural consulting.
- **Key Capabilities**:
  - Compiles foliar detection photos, disease identifications, capture timestamps, and GPS coordinates.
  - Incorporates the sensor readings (temperature, humidity, moisture) of the same field over the period the report covers `(Decision: 2026-12-03)`.
  - Exports formatted PDF files for a selected farm, specific field, or scouting mission.
  - Facilitates instant saving to device storage or sharing via mobile share sheets `(Source: §3 F9)`.

---

### FEAT-10: Multiple Farms & Fields `[Confirmed]` (Source: §3 F10)
- **Objective**: Provides hierarchical multi-farm organization for enterprise growers or multi-plot smallholders.
- **Key Capabilities**:
  - Links multiple independent farms to a single user account.
  - Enables creation and boundary registration of multiple fields under each farm, with each field carrying its own crop as a field attribute; no Crop Seasons entity is modelled `(Decision: 2026-12-02)`.
  - Maintains strict domain separation, binding sensors, detections, scouting missions, and history to the correct farm and field.
  - Enables instant switching of the active farm context across the mobile application.
  - Adds a registered user to a farm by email with a farm role, with no invitation, acceptance step, or join code anywhere in the product `(Decision: 2026-12-02)`.

---

### FEAT-11: Camera Image + Location Submission `[Confirmed]` (Source: §3 F11)
- **Objective**: Captures crop imagery and packages it with necessary geographic and temporal metadata for backend analysis.
- **Key Capabilities**:
  - Captures a photo of a suspected diseased crop with the mobile phone camera. Field camera and drone import are **[TBD]**.
  - Packages the photo with available native GPS coordinates and capture timestamp.
  - Dispatches the payload from the mobile app to the Backend for spatial mapping and inference, and the result returns to the app `(Source: §3 F11; Decision: 2026-12-01, OQ-01, OQ-02)`.

---

### FEAT-12: AI Agricultural Agent `[Confirmed]` (Source: §3 F12)
- **Objective**: Conversational advisory assistant delivering specialized plant pathology knowledge and treatment recommendations.
- **Key Capabilities**:
  - Accepts natural language inquiries regarding foliar crop diseases and suspected field issues.
  - Explains a specific result through **Ask Agro**: the detection result and the image it was made on are attached to the conversation, and the answer refers to both `(Decision: 2026-12-03)`.
  - Explains observed symptoms, underlying biological causes, and anticipated crop effects.
  - Recommends actionable prevention guidelines and targeted treatment options.
  - Supports multi-turn follow-up dialogues, optionally leveraging historical farm detections as conversational context.
  - Communicates uncertainty responsibly: *AI output is strictly advisory guidance, not a guaranteed agronomic diagnosis* `(Source: §3 F12)`.
