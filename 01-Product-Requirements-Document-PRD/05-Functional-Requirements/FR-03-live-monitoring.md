# FR-03: Live Monitoring Specification

> **Status**: Draft – Derived from Source File  
> **Module**: Functional Requirements / Live Monitoring  
> **Source Reference**: `Source File.docx` (§3 F3, §5, §7)

---

## 1. Module Objective `[Confirmed]` (Source: §3 F3)

Provides a near-live operational view, refreshed by polling the Backend every 10 to 15 seconds, of ground-node environmental telemetry, device operational health, captured field imagery and its backend diagnosis `(Decision: 2026-12-01, OQ-06; Decision: 2026-12-03, OQ-01)`.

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
- **The threshold** `(Decision: 2026-12-03)`: a node is shown as offline when no reading has arrived for more than **15 minutes**, which is the upper bound of the reporting cadence in `FR-MON-05`. The value is one constant in the Backend (`NODE_OFFLINE_AFTER_MINUTES = 15`) and is not configurable in v1.

### FR-MON-03: Captured Image Presentation, No Live Stream `[Confirmed]` (Source: §3 F3, §7; Decision: 2026-12-03, OQ-01)
- **Requirement Statement**: The monitoring screen shall present the still images captured with the mobile phone camera. Each image appears with its own processing state and, once the Backend completes it, with its diagnosis. The flow is: the phone camera takes a photo, the photo is processed, the result comes back `(Decision: 2026-12-03)`. There is no live video stream and no continuous camera preview anywhere in the product. Other camera sources (ESP32-CAM, Raspberry Pi Zero 2 W, drone) remain **[TBD]** under OQ-01.
- **Rationale**: The phone camera is the only capture device in the baseline (ADR-008), so what this screen can present is a captured still and its result, not a feed. Writing it this way stops the screen being built against a stream that does not exist, and stops a TBD from hiding inside a requirement that reads as if the stream were coming.
- **Verification**: Capture a photo, verify it appears on the monitoring screen with its state, and verify the diagnosis replaces the processing state when the Backend completes it. Verify that no stream, websocket or continuous preview connection is opened by the screen.

### FR-MON-04: Backend Diagnostic Result Presentation `[Confirmed]` (Source: §3 F3)
- **Requirement Statement**: The interface shall present backend-generated disease analysis results associated with incoming imagery, providing access to full detection details and bounding boxes where supported.
- **Rationale**: Delivers automated disease analysis directly into the live monitoring workflow.
- **Verification**: Dispatch an image payload, await backend inference completion, and verify diagnosis details appear in the feed.

### FR-MON-05: Adaptive Telemetry Cadence `[Confirmed]` (Source: §3 F3, §7; Decision: 2026-12-01, OQ-06)
- **Requirement Statement**: The monitoring interface shall poll the Backend every 10 to 15 seconds. Ground nodes report every ~5 to 15 minutes by HTTP REST POST, so the interface shows the most recent stored reading.
- **Rationale**: Accommodates varying field connectivity constraints and device battery conservation strategies.
- **Verification**: Verify that the client polls at 10 to 15 second intervals and renders the latest stored reading; verify that no MQTT or websocket connection is opened.

### FR-MON-07: Sensor Node Rename and Removal `[Confirmed]` (Decision: 2026-12-03)
- **Requirement Statement**: An Owner or a Farm Manager shall be able to rename a paired sensor node and to remove it from its field. Removing a node stops its readings appearing in monitoring, analytics and reports from that point on; readings already stored by the Backend stay in history with the field association recorded when ingested. A removed node can be paired again with the same QR code: the retained row is reactivated with a new credential and the current field association, while its historical readings remain associated with their original field.
- **Rationale**: `FR-MON-06` lets a node be paired and never corrected: a mis-scanned code or a node moved to another field would stay wrong forever. Retaining the node identity permits the same QR code to be paired again without moving historical readings to the node's new field.
- **Verification**: Rename a node and verify the new name appears in monitoring. Remove a node and verify it disappears from monitoring while its past readings remain in history. Pair the same QR code to a different field and verify the same node row is reactivated with a new credential, new readings belong to the new field, and readings already stored before re-pairing remain associated with the field where they were ingested.
- **API**: `PATCH /sensor-nodes/{node_id}`, `DELETE /sensor-nodes/{node_id}` (I9).

### FR-MON-06: Sensor Node Pairing by QR Code `[Confirmed]` (Source: §4 F17; Decision: 2026-12-03)
- **Requirement Statement**: The system shall let an Owner or Farm Manager link a physical sensor node to a field by scanning the QR code on the node's enclosure. The scanned code identifies the physical node; the field is chosen in the same step. A code assigned to an active node shall be rejected rather than creating a second node; a code on an inactive retained row may be re-paired under `FR-MON-07`. A node linked to a field stops appearing as available for another field. Before the pairing is confirmed, the system shall warn the user if the node being paired already holds readings that have not reached the Backend, because those readings will be stored against the newly selected field.
- **Rationale**: A node that cannot be linked to a field cannot report into the product at all, so pairing is what makes the telemetry pipeline reachable from the field. The QR code is the only identifier a technician can read off the enclosure without opening it, and rejecting a code that is already linked stops one physical node from being counted twice.
- **Verification**: As an Owner, scan the QR code of an unlinked node, choose a field, and verify the node appears under that field with its key shown once. Scan the same code while its node is active and verify the operation fails with `409 NODE_ALREADY_PAIRED` and no second node is created. Sign in as a Worker and verify pairing is refused with `403`.
