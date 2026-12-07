# D4: Image → Result
Status: Draft    Owner: Flutter + Backend + AI    Version: 0.4
Updated 2026-12-01 (OQ-1/2/3), 2026-12-02 (disclaimer on the detection) and 2026-12-03 (lane colours)
PRD refs: FR-CAM-01..03, FR-SYNC-03/05, FR-MON-04, CAP-AI-01..04, NFR-REL-01/02
Integrations: I1, I2, I4

## The question this diagram answers

Who does what, in what order, from the moment of capture to the moment the result appears?

```mermaid
%%{init: {'theme':'base','themeVariables':{'actorBkg':'#FFFFFF','actorBorder':'#4A4A4A','actorTextColor':'#111111','signalColor':'#333333','signalTextColor':'#111111','labelBoxBkgColor':'#FFF6D8','labelBoxBorderColor':'#B58B00','labelTextColor':'#111111','noteBkgColor':'#FFF6D8','noteBorderColor':'#B58B00','noteTextColor':'#111111','activationBkgColor':'#FFFFFF','activationBorderColor':'#4A4A4A','background':'#FFFFFF','edgeLabelBackground':'#FFFFFF','sequenceNumberColor':'#111111'}}}%%
sequenceDiagram
  box rgb(220, 235, 255) Flutter
  actor Worker
    participant App
  end
  box rgb(221, 243, 225) Backend
    participant Backend
    participant ObjectStore as Object Store
    participant Database
  end
  box rgb(255, 232, 204) AI
    participant AIService as AI Service
  end

  Worker->>App: capture photo (GPS captured at that moment + time)
  App->>App: save to Local DB (pending_upload, client_uuid)
  App->>Backend: I1 POST /fields/{id}/detections (uploading)
  Backend->>Database: find by client_uuid
  Backend->>ObjectStore: store image (key from client_uuid)
  Backend->>Database: insert detection (processing)
  Backend-->>App: 202 + detection (processing)
  Backend->>AIService: I4 infer(image) in background
  AIService-->>Backend: predictions (label, confidence, bbox)
  Backend->>Database: update (completed, predictions)
  App->>Backend: I2 GET /detections/{id} (polling)
  Backend-->>App: completed + result
  App->>App: update Local DB, show result + disclaimer
  Note over App,Backend: failure: status failed, App retries with the same client_uuid
```

**Legend**: solid arrow = Confirmed. The states in brackets are the D8 states. Colour: blue = Flutter (the App), green = Backend (the Backend, the Database and the Object Store), orange = AI (the AI Service). Polling on I2 is the decision (2026-12-01). The image goes App to Backend, and the result is read back from the Backend.

PRD refs: above. Owner: Flutter + Backend + AI. Lane count: 6, against a maximum of 7.

## The steps

1. The App writes the image and its metadata to the Local DB **before** anything is sent (NFR-REL-01). Status `pending_upload`.
2. The App uploads the image (I1). Status `uploading`.
3. The Backend looks for the `client_uuid`. If it exists it returns the existing record (200) and creates nothing. If not, it stores the image, creates the record as `processing` and answers `202`.
4. The worker inside the Backend calls the AI Service (I4) after that answer, so the upload never hangs on inference.
5. The result is stored in `detections` (`predictions`, `disease_label`, `confidence`, `model_version`) with status `completed`. The Backend attaches the single `disclaimer` response field from `DISCLAIMER_TEXT` in the request language when it returns a completed detection; the disclaimer is not stored and has no database CHECK constraint. **No link exists between a detection and any sensor reading**: the sensor stream is fully independent of images (OQ-3, ADR-006).
6. The App fetches the result (I2). The response's `disclaimer` field carries the language-specific value, so the App displays it on the detection detail screen as returned (NFR-SAFE-01). There is no second copy of the text in the App, so a change to the text happens in one place.

## Failures

| Case | What happens |
| :-- | :-- |
| No network at upload time | The App stays `pending_upload`. See D5 |
| The Backend dies after storing and the App gets no answer | The App retries with the same `client_uuid`, and the Backend returns the record. Nothing is duplicated |
| The AI Service fails or times out | `status = failed` with a `failure_code`. The App re-sends the POST with the same `client_uuid`, and the Backend reruns inference on the stored image |
| An image with no GPS | It is stored and appears in History, and does not appear on the map |

## Open TBDs

The polling interval for the detection result, the inference timeout, the maximum image size, the model (OQ-4).

## Related ADRs

ADR-001, ADR-003.
