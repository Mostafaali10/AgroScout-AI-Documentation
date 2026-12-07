# I2: Backend → App (Results delivery)
Status: Draft    Owner: Backend    Version: 0.3.0 (contract)
Updated: 2026-12-03 (nearby readings in the detection detail, FR-HIST-01; the disclaimer is served in the request language from the two-language Backend constant, NFR-USE-01)
PRD refs: FR-MON-04, FR-MAP-02/03, FR-HIST-01..03, CAP-AI-04, FR-SYNC-03, FR-DASH-02/03, NFR-SAFE-01

## Purpose

The App learns the status of every image and receives the result and the map markers. The content is Confirmed. Delivery was settled on 2026-12-01: **the App reads from the Backend by polling**.

## The current decision in this contract

The contract defines **pull endpoints only**, and the App is the one asking. The decision (ADR-006):

- The live monitoring screen polls the Backend **every 10 to 15 seconds**. **No websockets.**
- The result is read from the Backend (App to Backend to App). Images are never sent App to App.
- Websockets and MQTT are deferred, and become relevant only if live drone video enters scope (OQ-8 keeps it out of the first release).
- Firebase push is an optional fallback only (ADR-007). If enabled it sends a signal and the App makes the same GET.
- The polling interval for the detection result itself, outside the monitoring screen, is still TBD (Flutter + Backend).

## Endpoints

| Endpoint | Returns | PRD |
| :-- | :-- | :-- |
| `GET /api/v1/detections/{id}` | status + result + `nearby_readings` (readings of the same field in a window around `captured_at`) | FR-SYNC-03, FR-MON-04, FR-HIST-01 |
| `GET /api/v1/farms/{farm_id}/map-markers` | markers for detections that carry GPS | FR-MAP-02 |
| `GET /api/v1/farms/{farm_id}/dashboard` | the latest detections and the latest sensor readings | FR-DASH-02/03 |
| `GET /api/v1/fields/{field_id}/sensor-readings/latest` | the latest reading per node (what live monitoring polls every 10 to 15 seconds) | FR-MON-01/02 |

> **TBD-RISK-01 (placeholder):** the PRD asks for a sensor-derived risk ratio on the dashboard, and it is not calculated in v1. There is no endpoint and no field for it in this contract today; shape and scale are open. Details in `00-overview/scope-and-drivers.md`.

## Example: success (completed)

```json
{
  "id": "0b9f6c4e-5f0c-4c1e-9d55-6a1d1d0a7a01",
  "status": "completed",
  "disease_label": "example_label",
  "confidence": 0.87,
  "predictions": [
    { "label": "example_label", "confidence": 0.87, "bbox": [0.21, 0.30, 0.64, 0.72] }
  ],
  "model_version": "TBD",
  "failure_code": null,
  "disclaimer": "هذه النتيجة إرشاد استشاري وليست تشخيصاً زراعياً مضموناً.",
  "completed_at": "2026-12-01T09:30:20Z"
}
```

`example_label` is a placeholder. Disease names are open (OQ-4). The `disclaimer` value is **not a stored column and not a placeholder**: it is `DISCLAIMER_TEXT[lang]` in the Backend, a single constant held in Arabic and English, attached to the response in the language of the request (`Accept-Language`, default `ar`). The product is bilingual since 2026-12-03 (NFR-USE-01), so the same completed detection reads:

```json
{ "disclaimer_ar": "هذه النتيجة إرشاد استشاري وليست تشخيصاً زراعياً مضموناً.",
  "disclaimer_en": "This result is advisory guidance, not a guaranteed agronomic diagnosis." }
```

Only one of the two is in the response body, chosen by the request language. Both come from the same constant, so they cannot drift apart.

## Example: marker

```json
{ "detection_id": "0b9f6c4e-5f0c-4c1e-9d55-6a1d1d0a7a01", "field_id": "5a2f2a4e-8f0b-4a3c-9a54-0e1d6f1c2b33", "lat": 29.0661, "lon": 31.0994, "disease_label": "example_label", "confidence": 0.87, "captured_at": "2026-12-01T09:30:12Z" }
```

## Example: failure

```json
{ "id": "0b9f6c4e-5f0c-4c1e-9d55-6a1d1d0a7a01", "status": "failed", "failure_code": "INFERENCE_FAILED", "predictions": [] }
```

## Rules

1. `status` on the server is one of `processing`, `completed`, `failed`. The two states `pending_upload` and `uploading` are produced in the App only.
2. An image with no GPS does not appear in map-markers, but it does appear in History.
3. The App shows no diagnosis unless `status` is `completed` (FR-SYNC-05).
4. **`disclaimer` is attached by the Backend, not stored with the detection** (2026-12-03, NFR-SAFE-01 + NFR-USE-01). Every response that carries a completed detection carries the constant in the request language, so the App displays it without composing any text of its own and without holding a copy that could age. It is `null` while `processing` or `failed`. A user who switches language sees the notice switch with the rest of the interface, which a stored text could not do.
5. The MapMarker does **not** carry `disclaimer`: a marker is a summary, and tapping it opens the detection detail that holds the text (AC-02.3).
6. The `200` that returns `completed` on a retry (I1) means the result exists, but the item in the App still passes through `processing` first (D8).
7. **Nearby readings are not a stored link** (2026-12-03, FR-HIST-01). `GET /detections/{id}` returns `nearby_readings`: readings whose stored `field_id` matches the detection's field and whose `recorded_at` falls inside the window `[from, to]`, defaulting to `captured_at` ± 30 minutes. The query runs at request time on `(field_id, recorded_at)`. Each reading's `field_id` is copied from the node's current field association when the Backend ingests it and does not change if the node is later re-paired; no column links a reading to a detection (ADR-006, OQ-3). With no readings in the window it returns an empty array, not `null`, and the App shows the section empty.

## TBDs

The polling interval for the detection result. Whether "no finding" means healthy (OQ-4).
