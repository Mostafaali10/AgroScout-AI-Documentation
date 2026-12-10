# Camera Hardware & Frame Capture Integration

## What you do in this file

**Owner:** Noureen · **Track:** Flutter · **Sprint 1**

**You do:**
- This folder is reference only. Capture is designed in `growly-module-specs-v1/02-Flutter/capture-and-upload.md`.
- Mark the "custom bounding box overlay for leaf targeting" line as out: nothing in the PRD or the SDD asks for an overlay, and `I6` keeps capture to a still photo with no live stream.
- Carry the capture fields into the pack file exactly as `I1` line 12 lists them: image bytes, `client_uuid`, `captured_at`, `lat`, `lon`, `source`, and `mission_id` when the photo belongs to a mission.
- Note the plugin choice as open: the pack file decides it, on the Flutter stack in `ADR-007`.

**Read first:**
- `growly-module-specs-v1/02-Flutter/capture-and-upload.md`.
- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md` lines 12, 25, 47, 63, 69.
- `02-System-Design-Document-SDD/01-integration/contracts/I6-field-camera.md`: the whole file.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-11-camera-image-location-submission.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-008-camera-mobile-primary.md`.

**Done when:**
- No overlay or live-stream feature is described as part of the capture path.
- The field list in the pack file matches `I1` line 12 field for field.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Camera2/AVFoundation APIs, autofocus, resolution settings, and flash control.

## Camera Configuration

`camera` plugin tuned for 1080p capture with continuous autofocus and custom bounding box overlay for leaf targeting.
