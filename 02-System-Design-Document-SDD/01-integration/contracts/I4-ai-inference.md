# I4: Backend → AI Service (Inference)
Status: Draft    Owner: AI    Version: 0.1.0 (contract)
PRD refs: CAP-AI-01, CAP-AI-02, CAP-AI-03, CAP-AI-05, OQ-4

## Purpose

One endpoint: an image goes in, a class, a confidence and a bbox come out. The capability is Confirmed. The model and the internal protocol are TBD.

## Shape

The Backend (its worker) is the only consumer. The v1 decision (ADR-003, accepted 2026-12-08) is that the AI Service runs inside the same container, so the "protocol" can be a function call with this same shape. If it is split out later it becomes an internal `POST /infer`. The contract holds either way.

### Request

| Field | Type | Note |
| :-- | :-- | :-- |
| image | bytes + content type | The same stored image |
| request_id | string | For log correlation |

### Response (success)

```json
{
  "model_version": "TBD",
  "image": { "width": 1280, "height": 960 },
  "predictions": [
    { "label": "example_label", "confidence": 0.87, "bbox": [0.21, 0.30, 0.64, 0.72] }
  ]
}
```

- `bbox` is `[x_min, y_min, x_max, y_max]` scaled from 0 to 1 (CAP-AI-03). Null is allowed when the model does not support it.
- `predictions` is sorted by confidence, highest first. Empty means no finding.
- `label` is an open string (OQ-4). There is no enum in the contract.

### Response (error)

```json
{ "error": { "code": "UNSUPPORTED_IMAGE", "message": "image could not be decoded" } }
```

The codes: `UNSUPPORTED_IMAGE`, `MODEL_ERROR`, `TIMEOUT`. The Backend turns each of them into `detections.status = failed` with a `failure_code`.

## Rules

1. Inference is asynchronous with the upload: the Backend answers 202 before it calls the AI Service.
2. The timeout is TBD.
3. Changing the model (YOLOv8, YOLOv11 or another) does not change this contract. Only `model_version` changes.

## TBDs

The model and the taxonomy (OQ-4), the internal protocol, the timeout, CPU or GPU.
