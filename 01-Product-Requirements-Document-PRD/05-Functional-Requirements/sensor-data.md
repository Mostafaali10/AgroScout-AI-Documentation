# Cross-Cutting Capability: IoT Sensor Telemetry Pipeline

> **Status**: Draft – Derived from Source File  
> **Module**: Functional Requirements / Core Capabilities (IoT Telemetry)  
> **Source Reference**: `Source File.docx` (§1, §2, §3 F3, §5, §7)

---

## 1. Capability Overview `[Confirmed]` (Source: §1, §2)

The IoT sensor telemetry capability governs the collection, transmission, persistence, and presentation of environmental microclimate and soil moisture data acquired from on-field ground nodes. It serves as a shared infrastructure layer powering the Dashboard `(§3 F1)`, Live Monitoring `(§3 F3)`, History Logs `(§3 F4)`, PDF Export Reports `(§3 F9)`, and raw sensor-data presentation `(§2, §4 F2)`.

Sensor readings are periodic and independent of the camera and of image analysis; they are not linked to images. The Backend stores and returns the raw readings, and the App displays them as received. No sensor-derived risk ratio is calculated in v1 because no approved formula or risk-ratio thresholds exist `(Decision: 2026-12-01, OQ-03)`.

---

## 2. Telemetry Architecture & Hardware Hierarchy `[Confirmed / Proposed]` (Source: §5)

```
+-----------------------------------------------------------------------------------+
|                            ESP32 GROUND NODE ARCHITECTURE                         |
+-----------------------------------------------------------------------------------+
| [ ESP32 Microcontroller ] (Core Proposed Component / Firmware: C++ Arduino)      |
|                                                                                   |
|  ├── [ DHT22 Sensor ] ------------------> Ambient Temperature & Relative Humidity |
|  │                                        (Core Proposed Sensor)                  |
|  ├── [ Capacitive Soil Moisture Probe ] -> Volumetric Soil Moisture Level         |
|  │                                        (Core Proposed Sensor)                  |
|  ├── [ Battery Voltage Monitor ] -------> Power Depletion Telemetry (Optional)    |
|  ├── [ Leaf Wetness Sensor ] -----------> Leaf Surface Moisture Film (Optional)   |
|  └── [ DS18B20 Waterproof Probe ] ------> Deep Soil / Liquid Temperature (Optional)|
+-----------------------------------------------------------------------------------+
                                   │
                                   ▼ [ HTTP REST POST, every ~5-15 min ]
+-----------------------------------------------------------------------------------+
|                              CENTRAL BACKEND SERVICES                             |
| Ingestion API -> Telemetry Normalization -> Database Storage -> Polling API       |
+-----------------------------------------------------------------------------------+
```

---

## 3. Detailed Capability Requirements `[Confirmed / TBD]` (Source: §1, §3 F3, §5, §7)

### CAP-IOT-01: Core Environmental Telemetry Ingestion `[Confirmed]` (Source: §1, §5)
- **Requirement Statement**: The telemetry pipeline shall ingest periodic readings (roughly every 5 to 15 minutes, by HTTP REST POST) from the core ground-node sensors:
  1. *Ambient Air Temperature* (via DHT22).
  2. *Relative Air Humidity* (via DHT22).
  3. *Volumetric Soil Moisture* (via Capacitive Soil Moisture Sensor).
- **Rationale**: Temperature, air humidity, and soil moisture constitute the primary physical variables governing foliar fungal and bacterial spore germination.
- **Verification**: Transmit simulated ESP32 payload containing temperature, humidity, and moisture values; verify proper storage and retrieval via backend API.

### CAP-IOT-02: Optional Sensor Ingestion Support `[Proposed]` (Source: §5)
- **Requirement Statement**: The ingestion pipeline and database schema shall support optional telemetry attributes when equipped on specific ground nodes:
  - *Battery Voltage*: Telemetry reporting battery charge to indicate low-power warning states.
  - *Leaf Wetness*: Specialized sensor data recording liquid water film duration on foliage.
  - *Submersible Soil Temperature*: High-precision waterproof probe temperature readings (via DS18B20).
- **Rationale**: Extends telemetry fidelity for advanced microclimate monitoring without breaking base nodes.
- **Verification**: Ingest payload with optional battery voltage, leaf wetness, and DS18B20 fields; confirm successful database ingestion.

### CAP-IOT-03: Embedded Firmware Implementation `[Confirmed Candidate]` (Source: §5)
- **Requirement Statement**: The firmware for the ESP32 ground-node microcontrollers shall be implemented in C++ utilizing the Arduino framework, interfacing with digital and analog GPIO sensor pins.
- **Rationale**: C++ / Arduino on ESP32 offers mature sensor driver libraries, low power sleep modes, and rapid prototyping.
- **Verification**: Firmware compilation and physical serial monitoring verifying clean sensor readouts.

### CAP-IOT-04: Multi-Screen Telemetry Distribution `[Confirmed]` (Source: §3)
- **Requirement Statement**: Ingested sensor telemetry shall be indexed by farm and field, feeding:
  - **Dashboard**: Showing latest microclimate parameters `(Source: §3 F1)`.
  - **Live Monitoring**: Displaying the latest stored sensor metrics and device statuses (the app polls the Backend) `(Source: §3 F3)`.
  - **History & Details**: Showing historical environmental conditions by farm and field, independent of image detections `(Source: §3 F4)`.
  - **Export Reports**: Incorporating the readings of the same field over the period the report covers in PDF exhibits `(Source: §3 F9; Decision: 2026-12-03)`.
- **Rationale**: Ensures farmers and agronomists have environmental context available on the same screens as disease information. Sensor readings are not joined to individual image detections.
- **Verification**: Verify that telemetry ingested from Node A updates Dashboard, Live Monitoring, and History views for the parent field.

### CAP-IOT-05: Protocol Selection & Transmission Cadence `[Confirmed]` (Source: §3 F3, §5, §7; Decision: 2026-12-01, OQ-06)
- **Requirement Statement**: Ground nodes shall transmit to the Backend by plain HTTP REST POST, roughly every 5 to 15 minutes, and deep-sleep between reports. MQTT and websockets are not part of the initial release; they are deferred and relevant only if drone live video enters scope.
- **Rationale**: Balances battery life against data freshness in remote fields.
- **Verification**: Measure ESP32 battery discharge and delivery success on physical test nodes at 5-minute and 15-minute REST POST intervals.
