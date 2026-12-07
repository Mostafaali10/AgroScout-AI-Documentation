# ADR-002: Telemetry, Camera and Drone Imagery
Status: **Superseded (partly)**: the telemetry half by ADR-006, the camera half by ADR-008     Date: 2026-12-01 (updated 2026-12-02)     Owner: Embedded + Backend     Version: 0.2
PRD refs: OQ-1, OQ-2, OQ-6, CAP-IOT-01/02/05, FR-MON-01/03/05, NFR-PERF-01/02, NFR-ARCH-03, FR-CAM-01..03

> **Superseded banner (2026-12-02):** both decisions in this file were settled in other ADRs, so do not build on them as live decisions. What still stands: the JSON shape of the telemetry payload (the schema itself, not the protocol), and that the node needs a key. What was removed: MQTT as an open option (ADR-006 settled it in favour of HTTP REST), and the drone as a path through the App (ADR-008 left the drone path TBD). **The rest is proposal history, kept for context only.**

> This is a proposal, not a decision. The team is what approves it. The decision has two linked parts: telemetry (OQ-6), and camera and drone (OQ-1 and OQ-2).

> **Update 2026-12-01:** part 1 (telemetry) was settled in **ADR-006**: HTTP REST POST every 5 to 15 minutes, no MQTT, and the cadence is no longer TBD. Part 2 (camera) was settled in **ADR-008**: the phone camera is primary. **The drone is still TBD** (I7), and drone images will not necessarily be uploaded from the App: the path and the GPS source are both open. The schema below still stands. The rest of this file is the history of the original proposal.

## Context

- The ESP32 Node (C++/Arduino) has to send temperature, humidity and soil moisture, plus optional readings. The PRD leaves the protocol and cadence TBD (HTTP or MQTT).
- Camera: ESP32-CAM, the phone, or a RPi Zero 2 W (the team's estimate is about 8,000 EGP). The PRD does not decide.
- Drone: how the images arrive and where the GPS comes from are unconfirmed, and flight control is out of scope (OQ-8).

## Options

### Part 1: Telemetry

**A. HTTP POST from the ESP32 with a JSON schema independent of the protocol**
- Simplest for firmware and debugging (curl is enough). No broker. The same endpoint style as the rest of the API.
- Battery use is higher than MQTT in some cases, and there is no real push to the node, which the PRD does not need.

**B. MQTT from day one**
- Lighter on network and battery when the connection is persistent, and it brings publish and subscribe.
- Needs a broker, a new component to run and secure, more libraries and configuration on the ESP32, and harder debugging. Nothing in the PRD needs push to the node.

**C. HTTP batch with deep sleep**: not a separate option. It is the cadence (every N minutes) on top of option A, and it is set by measurement (NFR-PERF-02).

### Part 2: Camera and drone

**A. The phone camera in v1, with drone images uploaded as files from the App**
- Highest quality, GPS ready, zero hardware (NFR-PERF-01). Drone images come in over the same I1, with GPS from EXIF where present and null otherwise.
- It does not emulate a drone camera. There is no stream.

**B. ESP32-CAM as the image source**: cheap and it exercises the whole pipeline, but its quality and lighting are poor and it has no GPS, so it needs a module.

**C. RPi Zero 2 W plus Camera Module 3**: closest to a drone camera and autofocus. It costs money (about 8,000 EGP, an estimate) and power, and needs a budget decision.

## Proposed decision (recommendation)

1. **Telemetry**: HTTP POST with a schema independent of the protocol. **MQTT deferred**, revisited if battery or latency becomes a measured problem. The cadence **was settled later: 5 to 15 minutes (ADR-006)**.
2. **Camera**: the phone camera and still images, not video, in v1.
3. **Drone**: the original proposal was files from the App. That is on hold: the drone path is TBD, see ADR-008.
4. ESP32-CAM and RPi are revisited after the pipeline is exercised (OQ-1).

### The proposed schema (protocol-agnostic)

`POST /api/v1/telemetry` with the header `X-Node-Key`:

```json
{
  "schema_version": "1.0",
  "readings": [
    {
      "recorded_at": "2026-12-01T09:00:00Z",
      "temperature_c": 24.5,
      "humidity_pct": 61.2,
      "soil_moisture_pct": 38.0,
      "battery_v": 3.9,
      "leaf_wetness": null,
      "soil_temp_c": null
    }
  ]
}
```

- Every measurement field is nullable, so a node missing a sensor still works (CAP-IOT-02).
- `readings` is an array: a batch or a single reading. It has nothing to do with the transport. If MQTT is chosen later, the same JSON is the payload.
- `recorded_at` is optional, for a node with no clock.
- `soil_moisture_pct` is a calibrated value. Calibration belongs to the Embedded track.

## Consequences

**Positive**
- The Embedded track can start firmware on day one with a simple HTTP client and no broker.
- Any later change of protocol changes only the transport.
- The whole pipeline (image to AI to bbox) is exercised with no hardware budget.

**Negative, and accepted**
- The node's offline threshold was later fixed by FR-MON-02 and G40: it is offline after no reading for more than 15 minutes (`NODE_OFFLINE_AFTER_MINUTES = 15`).
- HTTP may stress the battery; that is settled by measurement, not assumption.
- The drone (I7) stays TBD with no contract. I6 was settled in ADR-008.

## Related ADRs

ADR-001 (the Backend that receives it), ADR-003 (uploaded images go to the AI Service).
