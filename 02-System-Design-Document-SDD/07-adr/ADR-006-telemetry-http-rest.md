# ADR-006: Periodic Sensor Telemetry over HTTP REST, Sensors Independent of Images, App Polling
Status: Accepted     Date: 2026-12-01 (updated 2026-12-08)     Owner: Embedded + Backend     Version: 0.2
PRD refs: OQ-3, OQ-6, CAP-IOT-01/02/05, FR-MON-01/02/04/05, NFR-PERF-02, NFR-ARCH-03

> This decision came from Mostafa on 2026-12-01 (OQ-3 and OQ-6). The ADR itself stays Proposed until the team agrees. It settles the first half of ADR-002 (telemetry).

> **Decision 2026-12-08:** Mostafa, the owner, accepted this ADR on 2026-12-08, so the status is **Accepted**. The "stays Proposed until the team agrees" note above is superseded; TBD-RISK-01 is still open.

## Context

The PRD leaves the protocol and the cadence (OQ-6) and the relationship between sensors and image analysis (OQ-3) open. ADR-002 proposed HTTP POST, deferred MQTT and left the cadence TBD.

## The decision

1. **Sensors report periodically**, roughly every **5 to 15 minutes**, by **HTTP REST POST** to the Backend (`POST /api/v1/telemetry`, `I3`). The ESP32 deep-sleeps between one send and the next.
2. **No MQTT, no broker and no permanent connection** in the first release.
3. **Camera capture is event-driven**, not scheduled.
4. **Sensors are fully independent of image analysis** (OQ-3): no reading is linked to any detection or AI result. A reading is stored as its own record in `sensor_readings` and read as its own stream (`/fields/{id}/sensor-readings` and `/sensor-readings/latest`). There is no link column on `detections` and no join between the two tables.
5. **"Live monitoring" in the App** means the monitoring screen **polls the Backend every 10 to 15 seconds**. **No websockets.**
6. **Websockets and MQTT are deferred.** They become relevant only if live drone video enters scope, and OQ-8 keeps it out of the first release.
7. The **sensor-derived risk ratio** the PRD asks for is still TBD (TBD-RISK-01). This ADR sets no equation, no thresholds and no field shape.

This decision closes `POST /telemetry`, which carried `x-status: TBD` in the openapi.

## The options considered

- **Periodic HTTP REST POST** (chosen): simple firmware, debugging with curl, no new component. Deep sleep protects the battery.
- **MQTT with a broker** (rejected for the first release): needs a broker to run and secure, plus a permanent connection. Nothing in the PRD requires it.
- **Websockets for the App** (rejected for the first release): the sensor cadence is in minutes, so polling every 10 to 15 seconds is enough.

## Implementation details

- The payload is fixed (`TelemetryBatch`); see `01-integration/contracts/I3-telemetry.md` and D6.
- `X-Node-Key` comes from ADR-002 as it stands and is not a new decision.
- Storage: one row per reading in `sensor_readings`, with the unique constraint **composite on `(node_id, recorded_at)`**, not on `recorded_at` alone, so several nodes can send the same timestamp.
- No link to images: no column on `detections`, no join table, and no read-time join between `sensor_readings` and `detections`.

## Consequences

**Positive**
- No broker and no websocket server. The deployment stays one container (D13).
- The ESP32 firmware is simple.
- Separating the streams means a slow or failed sensor does not affect an AI result, and the reverse.

**Negative, and accepted**
- The dashboard is not truly real-time: it lags by up to 15 minutes (cadence) plus 10 to 15 seconds (polling).
- The risk ratio is not in the design today (TBD-RISK-01), so the dashboard shows raw readings until it is settled.
- The node is offline when no reading has arrived for more than 15 minutes (`NODE_OFFLINE_AFTER_MINUTES = 15`, FR-MON-02 and G40).
- Polling makes repeated requests to the Backend while the monitoring screen is open.

## Related ADRs

ADR-002 (part 1 was settled here), ADR-005 (FastAPI), ADR-008 (the camera).
