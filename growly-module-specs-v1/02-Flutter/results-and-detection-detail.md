# Results and detection detail

> Brief for the Flutter track. Written 2026-12-10 against commit `7c04ae1`. Owner: Noureen.
> Contract: I2. Requirements: FR-MON-01 to FR-MON-04, FR-HIST-01 to FR-HIST-03, FR-MAP-02/03,
> FR-DASH-02/03.

## What this file is for

What happens after the upload: how the app learns that the result is ready, what it shows on the
detection screen, and how the same result appears on the dashboard and on the map. Everything here
is a read; the app never computes a diagnosis.

## Questions it must answer

1. What does the app poll, how often, and when does it stop? The monitoring screen polls every 10
   to 15 seconds; the detection result interval is still open (I2 line 81).
2. What are the three server statuses, and what does each look like on screen?
3. What is shown in the detection detail: image, label, confidence, capture time, GPS, the nearby
   sensor readings, and the disclaimer. Which of them can be null?
4. Where does the disclaimer come from, and why does the app never store it?
5. How do markers work, and what happens to a detection with no GPS?
6. What does the dashboard need, and how does it stay consistent with the monitoring screen?

## Required sections

1. `## Polling`: which screens poll what, the interval, and the stop condition.
2. `## Status handling`: `processing`, `completed`, `failed`, and the two app-only states.
3. `## Detection detail`: the field list, nullability, and the layout rule from `ui-behaviour.md`.
4. `## The disclaimer`: where it is displayed and the rule that it is never persisted.
5. `## Map markers`: which detections appear, and the detail sheet.
6. `## Dashboard`: the blocks and the order they load in.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/01-integration/contracts/I2-results-delivery.md`: the decision
  (line 11), endpoints (21), the three examples (32, 59, 65), rules (71), TBDs (81).
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-03-live-monitoring.md` and
  `FR-04-history-and-details.md`: the requirements behind the two screens.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-01-dashboard.md`: what the
  dashboard shows, and what it deliberately does not (no severity).
- `02-System-Design-Document-SDD/03-api/openapi.yaml`: `/detections/{detection_id}` (952), the
  image endpoint (991), the farm detections list (1013), map markers (1080), dashboard (1110),
  latest readings (1308).
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` line 49: the screen decisions
  for monitoring, history and detection detail.

## What you hand to the other tracks

- To Backend: the exact fields the screens read, and which ones they can render when null.
- To Backend: how often the app will poll each endpoint, so rate limits and caching can be sized.
- To the AI track: what a confidence value is used for on screen, so the evaluation protocol can
  say whether a percentage is honest.

## Done means

- [ ] Every I2 endpoint used by the app is listed with the screen that calls it.
- [ ] The polling intervals are stated, including the one still open, with an owner.
- [ ] The status handling covers all three server statuses and both app-only states.
- [ ] The disclaimer is displayed from the response and never stored.
- [ ] The no-GPS case is handled on the map and in history, as I2 rule 2 requires.
- [ ] The dashboard shows no severity, priority or alert score (2026-12-03 decision).

## Watch out

- The old stub `03-Module-Technical-Specifications/02-Flutter/screen-specifications.md` is a
  three-line placeholder. The screen decisions live in `06-cross-cutting/ui-behaviour.md`.
- Do not compute a risk ratio or a severity from sensor readings. TBD-RISK-01 has no formula and
  no field in the API.
- The nearby readings are not a stored link: they come from the request (I2 rule 7), so the app
  must not cache them as if they belonged to the detection.

## Open items, do not invent an answer

- The polling interval for a detection result outside the monitoring screen (I2 line 81).
- Whether "no finding" is shown as healthy (I2 line 81, OQ-04).
- OQ-09: the notification event list, which decides whether the app ever shows a push.
