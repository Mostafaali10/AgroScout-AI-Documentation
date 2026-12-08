# ADR-008: Primary Camera is the Mobile Phone, Drone Camera Deferred
Status: Accepted     Date: 2026-12-01 (updated 2026-12-08)     Owner: Flutter + Backend + Embedded     Version: 0.2
PRD refs: OQ-1, OQ-2, FR-CAM-01..03, FR-MON-03, NFR-PERF-01

> This decision came from Mostafa on 2026-12-01 (OQ-1, and part of OQ-2). The ADR itself stays Proposed until the team agrees. It partly settles the second half of ADR-002.

> **Decision 2026-12-08:** Mostafa, the owner, accepted this ADR on 2026-12-08, so the status is **Accepted**. The "stays Proposed until the team agrees" note above is superseded; the drone path (OQ-2, I7) is still TBD.

## The decision

1. **The primary camera is the phone camera.**
2. The **location is recorded at the moment of capture** and bound to the affected plant (`lat` and `lon` on the detection).
3. The **model must stay source-agnostic**, so it works later on a drone camera.
4. **The drone camera path is deferred: TBD.**
5. The phone image path is **App to Backend to App**. The App uploads the image to the Backend (I1) and then **reads the result back from the Backend** (I2). Images are never sent App to App.
6. **No live stream** (2026-12-03). The camera takes a photo, the photo is processed, and the result comes back. There is no video feed and no continuous preview anywhere in the product, so no streaming transport is needed and FR-MON-03 no longer reads as if one were coming.

## The drone (OQ-2): why it is still TBD

A drone that captures on its own needs **its own GPS source**, from EXIF in the image or from the drone's telemetry log, **not the phone's GPS**. That is why its path and location remain open. I7 stays TBD.

## Interpretation note (for review)

Inference runs on the Backend only (CAP-AI-01), so the App does not know at capture time whether there is a disease. The reading recorded here is therefore that "the moment" means the moment the image was captured for analysis, and the GPS is recorded then and bound to the detection once a disease comes back. If that is not the intent, this note is what changes.

## Consequences

**Positive**
- Zero hardware, and GPS is ready on the phone (NFR-PERF-01).
- The whole pipeline is exercised on real images.

**Negative, and accepted**
- There is no drone path until it is decided. `source = drone_file` in I1 is reserved only.
- Any camera other than the phone is not covered by this decision.

## Related ADRs

ADR-002 (part 2), ADR-006 (telemetry: sensors independent of images), ADR-003 (the AI).
