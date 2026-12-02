# Diagram Gallery

Status: Draft    Owner: Backend lead    Version: 0.2
Updated: 2026-12-03 (first release: an index of the diagrams, the colours, and what is not in the SDD yet; then the camera inside the App box in D1 and D2 and the element limit became 12)
PRD refs: the whole PRD (`01-Product-Requirements-Document-PRD`)

## What this is

One page holding every diagram in the SDD and where it lives, so you find what you are looking for without opening nine files.

**The diagram lives in the section it explains, and there is no second copy of it here, on purpose.** If this page displayed a copy of each diagram, every edit would have to be made twice and one of the two would get forgotten, which is exactly what made the old diagrams go stale. So this page is an index: it tells you where a diagram is and takes you to it.

## The diagrams (9)

| # | Diagram | Type | What it answers | Size | Where it lives |
| :-- | :-- | :-- | :-- | :-- | :-- |
| D1 | System Context (C4 L1) | flowchart | Who uses the system and what it talks to from outside | 7 outside the boundary + 3 inside | [context.md](context.md) |
| D2 | Containers (C4 L2) | flowchart | The large parts inside the system, and how they map to I1-I10 | 12 elements (limit 12) | [overview.md](overview.md) |
| D3 | ERD | erDiagram | The shape of the data and how the tables relate | 10 tables, 11 relationships | [erd.md](../02-data/erd.md) |
| D4 | Image → Result | sequence | The image path from capture to result | 6 lanes | [D4-image-to-result.md](../04-flows/D4-image-to-result.md) |
| D5 | Offline Sync | sequence | What happens when the network drops and comes back | 5 lanes | [D5-offline-sync.md](../04-flows/D5-offline-sync.md) |
| D6 | Telemetry | sequence | From the ESP32 node to the dashboard | 4 lanes | [D6-telemetry.md](../04-flows/D6-telemetry.md) |
| D7 | AI Agent | sequence | The chat question path and the disclaimer | 5 lanes | [D7-ai-agent.md](../04-flows/D7-ai-agent.md) |
| D8 | Sync Lifecycle | stateDiagram | The five states and the transitions between them | 5 states, 9 transitions | [D8-sync-state-machine.md](../04-flows/D8-sync-state-machine.md) |
| D13 | Deployment | flowchart | What runs where | 7 elements | [deployment.md](../06-cross-cutting/deployment.md) |

The numbering has a gap (D9-D12) on purpose: those are diagrams inside the tracks and are not written yet, and the reason is at the bottom of this page.

## The colours

| Colour | Code | What it means |
| :-- | :-- | :-- |
| Blue | `#DCEBFF` | Flutter: the App, the Local DB and the camera (the camera is inside the App) |
| Green | `#DDF3E1` | Backend: the Backend, the Database and the Object Store, and the data in the ERD |
| Orange | `#FFE8CC` | AI: the AI Service and the AI Agent |
| Purple | `#EBDDF7` | Embedded: the ESP32 Node |
| Grey | `#EEEEEE` | People and external systems |
| Red | `#FBE3E3` | A failure state (D8 only) |

The colour is written inside the diagram itself: the flowcharts with `classDef`, the sequence diagrams with `box` around the lanes, the state diagram with `classDef`, and the ERD with `themeVariables`. All of them use the same values as above, so any new diagram takes the same six.

## How to edit a diagram

1. Open its file from the table above, from GitHub or from the copy you have.
2. Edit the code inside the diagram, the part between its opening line and its closing line. It is plain text, not an image.
3. Commit. GitHub re-renders it on its own.

There is no export step and no image file being updated. The image for slides is exported from the same block when it is needed.

## Diagrams that existed as PNG and are not in the SDD yet (7)

| Diagram | What it is | Why it is not in the SDD |
| :-- | :-- | :-- |
| D3B — Class Diagram | The same tables as UML classes | Duplicates D3: one model in two diagrams drifts apart over time, and the ERD is the only version |
| UC — Use Case | The 5 use cases (UC-01..UC-05, all five with specifications in `08-Use-Cases/use-case-specifications/`) | These belong to the PRD: the catalogue and the specifications are in `08-Use-Cases/`, and the SDD does not draw requirements |
| ACT — Detection Activity | The image path as an activity with 9 actions and 3 decisions | Exactly the D4 + D8 path |
| D9 — Flutter Layers | Presentation / Domain / Data + the sync queue | Not written, by decision (in `../README.md`): owned by the Flutter track |
| D10 — AI Pipeline | dataset → training → evaluation → weights → inference | Owned by the AI track, and depends on OQ-4 |
| D11 — Firmware Cycle | wake → read → POST → sleep | Owned by the Embedded track, and depends on OQ-6 |
| D12 — Backend Components | routers / services / repositories + the worker | Owned by the Backend track |

D9-D12 are not left out by neglect: each one is drawn by its track owner once the contracts settle. When they are written, their place is in the diagram table above.

## Drawing rules

- A solid arrow = Confirmed in the PRD or Resolved by a decision. A dashed arrow = TBD.
- Every diagram is under 25 elements, and the containers in one diagram are 12 at most (D2 is the one that reaches it, and the reason is in `../06-cross-cutting/deployment.md`). A sequence diagram is between 5 and 7 lanes.
- Under every diagram there is a **Legend** line explaining the colours and the arrows.
- The names are as they are in the "Fixed names" section of `../README.md`.
