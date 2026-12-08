# D6: Telemetry
Status: Draft    Owner: Embedded    Version: 0.3
Updated 2026-12-01 (OQ-3/6) and 2026-12-03 (lane colours, and the note text moved to English like the rest of the diagram)
PRD refs: CAP-IOT-01/02/04/05, FR-MON-01/02/05, NFR-PERF-02, NFR-ARCH-03
Integrations: I3, I2

## The question this diagram answers

How does a reading get from the ESP32 Node to the dashboard?

> **I3 is settled (OQ-3 and OQ-6, 2026-12-01).** HTTP REST POST every 5 to 15 minutes, and the ESP32 deep-sleeps between one send and the next. No MQTT, no broker, no permanent connection. Details in `01-integration/contracts/I3-telemetry.md` and ADR-006 (Accepted 2026-12-08).

```mermaid
%%{init: {'theme':'base','themeVariables':{'actorBkg':'#FFFFFF','actorBorder':'#4A4A4A','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','labelBoxBkgColor':'#FFF6D8','labelBoxBorderColor':'#B58B00','labelTextColor':'#111111','noteBkgColor':'#FFF6D8','noteBorderColor':'#B58B00','noteTextColor':'#111111','activationBkgColor':'#FFFFFF','activationBorderColor':'#4A4A4A','background':'#FFFFFF','edgeLabelBackground':'#FFFFFF','sequenceNumberColor':'#111111'}}}%%
sequenceDiagram
  box rgb(235, 221, 247) Embedded
    participant Node as ESP32 Node
  end
  box rgb(221, 243, 225) Backend
    participant Backend
    participant Database
  end
  box rgb(220, 235, 255) Flutter
    participant App
  end

  Node->>Node: wake up (every 5-15 min), read sensors
  Node->>Backend: I3 POST /telemetry (X-Node-Key, readings)
  Backend->>Database: resolve node by key hash
  Backend->>Database: insert readings, update last_seen
  Backend-->>Node: 201 stored
  Node->>Node: deep sleep
  loop every 10-15 s while monitoring screen is open
    App->>Backend: I2 GET latest sensor readings
    Backend-->>App: readings + node status
  end
  Note over Backend,App: sensor risk ratio (TBD-RISK-01): not calculated in v1 - no equation, no thresholds
```

**Legend**: every arrow is solid (Resolved). Colour: purple = Embedded (the ESP32 Node), green = Backend (the Backend and the Database), blue = Flutter (the App). Polling is what "live monitoring" means here. No websockets. Lane count: 4, against a maximum of 5.

PRD refs: above. Owner: Embedded.

## The payload (proposed in ADR-002)

```json
{
  "schema_version": "1.0",
  "readings": [
    { "recorded_at": "2026-12-01T09:00:00Z", "temperature_c": 24.5, "humidity_pct": 61.2, "soil_moisture_pct": 38.0, "battery_v": 3.9, "leaf_wetness": null, "soil_temp_c": null }
  ]
}
```

## Rules

1. The three core readings (temperature, humidity, soil moisture) and the optional ones (battery, leaf wetness, soil temperature) are all nullable. A sensor that failed on one reading does not block the others (CAP-IOT-02).
2. `readings` is an array so the node can send a batch or a single reading. The cadence is every 5 to 15 minutes (OQ-6).
3. `recorded_at` is optional. If the node has no clock, the Backend uses the receive time.
4. A duplicate reading (same `node_id` and `recorded_at`) is counted as a duplicate and not stored again.
5. The Backend updates `last_seen_at`, which drives online and offline (FR-MON-02). A node is offline when no reading has arrived for more than 15 minutes (`NODE_OFFLINE_AFTER_MINUTES = 15`); the threshold is fixed in v1.
6. When the node cannot send, the operating instruction is to allow pending readings to upload before re-pairing (G64).
7. Sensors are fully independent of images (OQ-3): no reading is linked to any detection. Readings are stored and read as their own stream.
8. The camera is event-driven and the sensors are periodic.
9. The sensor-derived risk ratio the PRD asks for (OQ-03) is still TBD-RISK-01: no equation, no thresholds, and no field in the API or on the dashboard yet.

## Open TBDs

The node's network connection type (not set in the PRD), and the sensor-derived risk ratio (TBD-RISK-01).

## Related ADRs

ADR-006 (the decision), ADR-002 (the original proposal).
