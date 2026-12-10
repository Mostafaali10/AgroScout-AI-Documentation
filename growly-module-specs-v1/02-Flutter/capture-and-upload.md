# Capture and upload

> Brief for the Flutter track. Written 2026-12-10 against commit `7c04ae1`. Owner: Noureen.
> Contract: I1. Requirements: FR-CAM-01 to FR-CAM-03, FR-SYNC-01 to FR-SYNC-05. Flow: D4.

## What this file is for

The moment the product exists for the user: standing in a field, pointing the phone at a leaf,
taking the photo, and knowing it will get to the Backend even with no signal. This file designs
that path end to end inside the app.

## Questions it must answer

1. What exactly does the app capture and send: image bytes, `client_uuid`, `captured_at`, `lat`
   and `lon` when available, `source`, and `mission_id` when it belongs to a mission (I1 line 12)?
2. Where does the image live before it is uploaded, and how is it cleaned up after?
3. What compression and resizing does the app apply, and what are the limits it enforces before
   the upload is even attempted?
4. What are the five states the user sees (pending, uploading, processing, completed, failed), and
   which of them are the app's own and which come from the server?
5. What happens when the same photo is uploaded twice, or when the field was deleted meanwhile?
6. What does the user see when the GPS is unavailable (FR-CAM-02)?

## Required sections

1. `## Capture flow`: camera, field selector, permission handling, the no-field case.
2. `## Payload`: the multipart request, field by field, against I1.
3. `## Local storage of the image`: where the file sits, its size, and its retention.
4. `## States and transitions`: the app's own states, pointing at D8 for the full machine.
5. `## Failure handling`: the I1 error table, one row at a time.
6. `## GPS and metadata`: what is stored, what is stripped, and what is sent.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md`: Request (line
  12), Success (25), Errors (47), Rules (63), TBDs (69).
- `02-System-Design-Document-SDD/04-flows/D4-image-to-result.md`: the steps (line 48) and the
  failures (line 57).
- `02-System-Design-Document-SDD/04-flows/D8-sync-state-machine.md`: the transition table (line 44)
  and why the shortcut was removed (line 59).
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-11-camera-image-location-submission.md`:
  FR-CAM-01 to FR-CAM-03.
- `02-System-Design-Document-SDD/07-adr/ADR-008-camera-mobile-primary.md`: the phone is the primary
  camera and there is no live stream.

## What you hand to the other tracks

- To Backend: the exact multipart fields, the image formats, and the maximum size the app will
  send, so the server's limits and the app's limits are the same number.
- To Backend: how the app retries, so the `client_uuid` rule in I1 rule 1 holds end to end.
- To the AI track: the image the app sends is the image the model sees; no second copy is made.

## Done means

- [ ] Every field in the I1 request table has a source in the app, and none is missing.
- [ ] `client_uuid` is generated once at capture and reused on every retry, including after a
      restart.
- [ ] The five states match D8 exactly, including which two are app-only.
- [ ] Each row of the I1 error table has a stated app behaviour.
- [ ] The no-GPS path is designed, not left as a crash.
- [ ] The image cleanup rule is stated: when the local file is deleted.

## Watch out

- `03-Module-Technical-Specifications/03-Flutter/camera-integration.md` describes frame capture
  and a camera feed. There is no live stream: the camera takes a photo and the result comes back
  (ADR-008, FEAT-03).
- The drone `source` value exists in I1 but the drone path is TBD (OQ-02, I7). Send `phone` only.
- Do not invent the image size limit. It is an open item shared with the AI track and the Backend.

## Open items, do not invent an answer

- The maximum image size and the accepted formats (I1 line 69).
- The polling interval after upload, which belongs to `results-and-detection-detail.md`.
- OQ-02: whether a drone file ever enters through this same endpoint.
