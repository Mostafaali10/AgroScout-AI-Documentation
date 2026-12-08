# I6: Field Camera → Backend (Image Source)

> The camera is a **screen inside the App**, not a separate device: the image leaves the phone and goes to the Backend, and nothing in this contract describes a camera box of its own. D1 and D2 draw it that way.
Status: Draft    Owner: Flutter + Backend    Version: 0.1.0 (contract)
PRD refs: OQ-1, OQ-2, FR-CAM-01..03, FR-MON-03

## Purpose

This fixes the image source and how an image reaches the Backend. The decision: OQ-1 (2026-12-01), ADR-008 (Accepted 2026-12-08).

## The decision in short

- The primary camera is the **phone camera** (part of the App).
- The **location is recorded at the moment of capture** and bound to the detection.
- The model is **source-agnostic**: any image source must supply the same fields.
- The drone camera is **TBD** (I7).
- **The phone camera takes a still, and there is no live stream** (2026-12-03). No video feed, no continuous preview, and no websocket or stream endpoint is added by this contract. The App captures, the image goes to the Backend, the result comes back.

## The image path (phone)

**App to Backend to App**, never App to App:

1. The App captures the image and stores it in the Local DB with its GPS (D4, D5).
2. The App uploads it to the Backend over **I1** (`POST /fields/{field_id}/detections`, `source = phone`).
3. The Backend processes it (I4).
4. The App reads the result from the Backend over **I2** (polling).

There is no new endpoint. I6 uses I1 and I2 exactly as they are.

## Fields every image source must supply

| Field | Note |
| :-- | :-- |
| image | JPEG (maximum size TBD) |
| client_uuid | Generated at the moment of capture |
| captured_at | The capture time |
| lat, lon | Nullable. For the phone they are recorded at the moment of capture |
| source | `phone` for the phone. `drone_file` is reserved and the drone path is TBD |

## What this contract does not cover

- **The drone (I7)**: a drone that captures on its own needs its own GPS source (EXIF or a telemetry log), not the phone's GPS. That is why it is TBD.
- Any camera other than the phone is not covered by this decision.
