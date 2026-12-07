# 03. High-Level System Flow & Architectural Boundaries

> **Status**: Draft – Derived from Source File  
> **Module**: PRD / Product Overview  
> **Source Reference**: `Source File.docx` (§2, §5)

---

## 1. End-to-End Operational Flow `[Confirmed]` (Source: §2)

The AgroScout AI operational lifecycle proceeds through six discrete, coordinated stages:

```mermaid
sequenceDiagram
    autonumber
    actor Field as Mobile Phone (primary) / Drone (TBD)
    participant Edge as ESP32 Ground Node
    participant BE as Central Backend Services
    participant AI as AI Vision Engine
    participant App as Flutter Mobile Application

    Field->>Field: 1. Capture plant or field imagery
    Field->>Field: 2. Capture location & timestamp at moment of capture
    Field->>BE: 3a. Transmit image & metadata (mobile app to backend)
    Edge->>BE: 3b. Periodic sensor readings (HTTP REST POST, ~5-15 min)
    BE->>AI: 4a. Coordinate AI image analysis request
    AI-->>BE: 4b. Return disease detection & bounding box results
    BE->>BE: 4c. Persist inspection records & metadata
    BE->>BE: 5. Store & return raw sensor readings (independent of images; no risk ratio calculated in v1)
    BE-->>App: 6. Deliver findings, sensor readings & map markers (app polls)
    App->>App: Render on Dashboard, Farm Map, History & Live Monitoring
```

1. **Stage 1 (Image Capture)**: The mobile phone camera captures plant imagery. Capture is event-driven. A drone camera path is **[TBD]** `(Source: §2; Decision: 2026-12-01, OQ-01)`.
2. **Stage 2 (Metadata Tagging)**: At the moment of capture, the phone records its location and capture time, which are bound to the detection when it returns as diseased. A drone that captures on its own needs its own GPS source (EXIF or telemetry log), **[TBD]** `(Source: §2; Decision: 2026-12-01, OQ-01, OQ-02)`.
3. **Stage 3 (Ingestion & Transmission)**: Mobile images travel from the mobile app to the Central Backend. Independently, ground nodes send sensor readings by HTTP REST POST every ~5 to 15 minutes and deep-sleep between reports. The drone image path is **[TBD]** `(Source: §2; Decision: 2026-12-01, OQ-02, OQ-06)`.
4. **Stage 4 (Centralized Analysis & Storage)**: The Backend coordinates AI image analysis (executing pathogen classification and bounding box localization where supported) and securely stores the resulting inspection records `(Source: §2)`.
5. **Stage 5 (Sensor Data Path)**: Sensor readings are independent of image analysis and are not linked to images. The Backend stores and returns the raw readings, and the App displays them as received. No sensor-derived risk ratio is calculated in v1 because no approved formula or risk-ratio thresholds exist `(Source: §2; Decision: 2026-12-01, OQ-03)`.
6. **Stage 6 (Client Presentation)**: The Flutter mobile application retrieves, by polling the Backend every 10 to 15 seconds for live monitoring, and displays detections, sensor telemetry, and location-linked findings on executive dashboards, historical audit screens, and the interactive farm map `(Source: §2)`.

---

## 2. Architectural Scope Boundaries & Invariants `[Confirmed]` (Source: §2, §5)

To prevent architectural deviation, the following invariants are formally defined:

- **Centralized Backend Inference `[Confirmed]`**: Disease detection is architected as a **Backend-based processing pipeline** in the baseline specification. On-device local inference (e.g., edge TFLite on mobile) is **not** the primary path `(Source: §2, §5)`.
- **Asynchronous Offline Behavior `[Confirmed]`**: When capturing images offline, the mobile client preserves images and metadata locally. However, **new AI disease results are not available for an offline image until that image is successfully uploaded to the Backend and processed** `(Source: §3 F6)`.
- **Sensors Independent of Image Analysis `[Confirmed]`**: Sensor readings are periodic, are independent of the camera, and are not linked to images. The Backend stores and returns raw readings; the App displays them as received. No sensor-derived risk ratio is calculated in v1 `(Decision: 2026-12-01, OQ-03)`.
- **Plain HTTP REST for Telemetry `[Confirmed]`**: Ground nodes send readings by HTTP REST POST roughly every 5 to 15 minutes. The app polls the Backend. MQTT and websockets are deferred and relevant only if drone live video enters scope `(Decision: 2026-12-01, OQ-03, OQ-06)`.
- **Architecture Boundaries Under Confirmation `[TBD]`**:
  - The mobile camera pipeline is mobile app -> backend -> app. The drone camera transmission pipeline remains to be confirmed `(Source: §2; Decision: 2026-12-01, OQ-01, OQ-02)`.
  - The drone integration method, the drone image path and the GPS source for drone images (EXIF or telemetry log) remain to be confirmed `(Source: §2; Decision: 2026-12-01, OQ-02)`.
