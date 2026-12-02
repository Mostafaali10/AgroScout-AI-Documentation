# FR-03: Live Monitoring Specification

> **Status**: Draft – Derived from Source File  
> **Module**: Functional Requirements / Live Monitoring  
> **Source Reference**: `Source File.docx` (§3 F3, §5, §7)

---

## 1. Module Objective `[Confirmed]` (Source: §3 F3)

Provides a near-live operational view, refreshed by polling the Backend every 10 to 15 seconds, of ground-node environmental telemetry, device operational health, incoming optical imagery, and centralized backend disease diagnoses `(Decision: 2026-12-01, OQ-06)`.

---

## 2. Detailed Functional Requirements `[Confirmed]` (Source: §3 F3)

### FR-MON-01: Microclimate & Soil Telemetry Ingestion `[Confirmed]` (Source: §3 F3)
- **Requirement Statement**: The system shall present current or recently received telemetry readings for ambient temperature, air humidity, and soil moisture from connected ground nodes.
- **Rationale**: Continuous microclimate visibility allows operators to detect sudden environmental shifts that encourage disease incubation.
- **Verification**: Ingest sample telemetry payloads and verify the Live Monitoring screen shows the new metrics within one polling interval (10 to 15 seconds) of the Backend recording them.

### FR-MON-02: Device Hardware Status Tracking `[Confirmed]` (Source: §3 F3)
- **Requirement Statement**: The monitoring interface shall display the operational status of supported field devices, including connectivity state and battery status where supported by hardware.
- **Rationale**: Enables field staff to identify disconnected or battery-depleted ground nodes promptly.
- **Verification**: Toggle simulated node connectivity and verify status indicator updates between online and offline.

### FR-MON-03: Optical Image & Video Feed Ingestion `[Confirmed / TBD]` (Source: §3 F3, §7)
- **Requirement Statement**: The system shall display incoming camera images from the mobile phone camera path. Streaming video and other camera sources (ESP32-CAM, Raspberry Pi Zero 2 W, drone) remain **[TBD]** `(Decision: 2026-12-01, OQ-01)`.
- **Rationale**: Visual verification of field conditions enables rapid visual inspection without walking to remote plots.
- **Verification**: Transmit test image/stream payloads and verify visual rendering in the live feed container.

### FR-MON-04: Backend Diagnostic Result Presentation `[Confirmed]` (Source: §3 F3)
- **Requirement Statement**: The interface shall present backend-generated disease analysis results associated with incoming imagery, providing access to full detection details and bounding boxes where supported.
- **Rationale**: Delivers automated disease analysis directly into the live monitoring workflow.
- **Verification**: Dispatch an image payload, await backend inference completion, and verify diagnosis details appear in the feed.

### FR-MON-05: Adaptive Telemetry Cadence `[Confirmed]` (Source: §3 F3, §7; Decision: 2026-12-01, OQ-06)
- **Requirement Statement**: The monitoring interface shall poll the Backend every 10 to 15 seconds. Ground nodes report every ~5 to 15 minutes by HTTP REST POST, so the interface shows the most recent stored reading.
- **Rationale**: Accommodates varying field connectivity constraints and device battery conservation strategies.
- **Verification**: Verify that the client polls at 10 to 15 second intervals and renders the latest stored reading; verify that no MQTT or websocket connection is opened.

### FR-MON-06: Sensor Node Pairing by QR Code `[Confirmed]` (Source: §4 F17; Decision: 2026-12-03)
- **Requirement Statement**: The system shall let an Owner or Farm Manager link a physical sensor node to a field by scanning the QR code on the node's enclosure. The scanned code identifies the physical node; the field is chosen in the same step. A code that is already linked to a node shall be rejected rather than creating a second node, and a node linked to a field stops appearing as available for another field.
- **Rationale**: A node that cannot be linked to a field cannot report into the product at all, so pairing is what makes the telemetry pipeline reachable from the field. The QR code is the only identifier a technician can read off the enclosure without opening it, and rejecting a code that is already linked stops one physical node from being counted twice.
- **Verification**: As an Owner, scan the QR code of an unlinked node, choose a field, and verify the node appears under that field with its key shown once. Scan the same code again and verify the operation fails with `409 NODE_ALREADY_PAIRED` and no second node is created. Sign in as a Worker and verify pairing is refused with `403`.
