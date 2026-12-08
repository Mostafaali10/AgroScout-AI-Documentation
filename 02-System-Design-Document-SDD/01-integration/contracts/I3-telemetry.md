# I3: ESP32 Node → Backend (Telemetry)
Status: Draft    Owner: Embedded    Version: 0.1.0 (contract)
PRD refs: CAP-IOT-01/02/05, FR-MON-01/02/05, NFR-PERF-02, NFR-ARCH-03

## Purpose

The ESP32 Node sends its sensor readings to the Backend. The decision: OQ-6 for the protocol and cadence, and OQ-3 that readings are independent of images (2026-12-01), ADR-006 (Accepted 2026-12-08). The full source is `03-api/openapi.yaml` (`POST /telemetry`).

Provider: Backend. Consumer: ESP32 Node.

## The decision in short

- **HTTP REST POST** only. No MQTT, no broker, no permanent connection.
- Roughly every **5 to 15 minutes**. The ESP32 **deep-sleeps** between one send and the next.
- The App reads the readings from the Backend by polling (I2). No websockets.
- Readings are fully independent of images: no reading is bound to any detection or AI result.

## Request

`POST /api/v1/telemetry`, `Content-Type: application/json`, header `X-Node-Key: <node key>` (the header comes from ADR-002, which is Superseded (partly); the node key is one of the parts that still stands).

```json
{
  "schema_version": "1.0",
  "readings": [
    { "recorded_at": "2026-12-01T09:00:00Z", "temperature_c": 24.5, "humidity_pct": 61.2, "soil_moisture_pct": 38.0, "battery_v": 3.9, "leaf_wetness": null, "soil_temp_c": null }
  ]
}
```

| Field | Type | Required | Note |
| :-- | :-- | :-: | :-- |
| schema_version | string | yes | Currently `1.0` |
| readings | array (one or more) | yes | One reading or a batch |
| recorded_at | ISO-8601 UTC | no | If the node has no clock, the Backend uses the receive time |
| temperature_c, humidity_pct, soil_moisture_pct | number or null | no | The three core readings. Each is nullable (CAP-IOT-02) |
| battery_v, leaf_wetness, soil_temp_c | number or null | no | Optional |

## Success

`201 Created`:

```json
{ "stored": 1, "duplicates": 0 }
```

A duplicate reading (same node, same `recorded_at`) is counted in `duplicates` and is not stored again.

## Errors

```json
{ "error": { "code": "UNAUTHENTICATED", "message": "invalid node key", "details": [], "request_id": "req_01" } }
```

| HTTP | What the node does |
| :-- | :-- |
| 401 | Stop sending. The key is wrong or the node was revoked |
| 422 | Drop this reading (it carries a bad value) |
| 5xx / no response | Try again on the next cycle. Allow pending readings to upload before re-pairing (G64) |

## Independence from images (OQ-3)

1. Sensors are fully independent of image analysis. No reading is bound to any detection or AI result.
2. The Backend stores every reading as its own record in `sensor_readings`, and reads them as their own stream by `node_id` and time.
3. There is no link column on `detections`, no join table, and no join between `sensor_readings` and `detections` at read time.
4. The camera is event-driven and the sensors are periodic. The two never synchronise and do not need to.

## TBDs

The node's network connection type, and the sensor-derived risk ratio (TBD-RISK-01: no equation and no thresholds).

## Known limitations (v1)

- Buffered readings are attributed at upload time, not at recording time. `sensor_readings.field_id` is fixed when the Backend accepts the reading, so a reading buffered on the node before a re-pair is stored against the field the node is paired to when it finally uploads.
- v1 accepts this. The mitigation is an operating instruction, not an enforced check: a node holding un-uploaded readings must be allowed to upload before it is re-paired. The Backend cannot observe a node's buffer, so nothing in the product warns the user.
