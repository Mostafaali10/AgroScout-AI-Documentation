# Diagram Gallery

Status: Draft    Owner: Backend lead    Version: 0.4
Updated: 2026-12-03 (an index of the diagrams, the colours and the width table; then the camera inside the App box in D1 and D2 and the element limit became 12; then the dark-mode pass; then the two process sections removed: the list of old PNG diagrams that are not in the SDD, and the drawing rules, which the README already carries)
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

## Light mode and dark mode (2026-12-03)

GitHub renders a Mermaid block with its own theme, and in dark mode that theme paints light text straight onto the page background. Because these diagrams carry fixed light fills, they went unreadable there: dark labels on a dark page, with nothing behind the labels that sit outside a shape.

Every diagram now opens with an init directive that fixes the palette instead of inheriting it:

```
%%{init: {'theme':'base','themeVariables':{...}}}%%
```

- `theme: 'base'` stops GitHub's light or dark theme from choosing the colours.
- the theme variables pin the text, the lines, the edge-label background and the background to fixed values: dark text (`#111111`), dark edges (`#333333`), white edge labels, white background.
- in the four sequence diagrams the actor now sits inside the first track box, so no label is drawn on the page background. The track boxes carry the fill, which is why nothing is left floating.

What this cannot do: a Mermaid block cannot paint the whole canvas of a sequence diagram (the `background` variable is ignored there, and `themeCSS` is stripped), so the thin strip between two track boxes stays the page colour. No text is drawn in those strips, so nothing becomes unreadable, and the diagram reads as light panels on either page colour.

## Width on GitHub

GitHub scales the SVG to the container, so a wide diagram shrinks rather than overflowing on a desktop window. Measured natural widths at 1x:

| Diagram | Natural width | Note |
| :-- | :-- | :-- |
| D1 | 1365 | |
| D2 | 1905 | the widest: 12 elements in a left-to-right flow |
| D3 | 1196 | |
| D4 | 1749 | 6 lanes |
| D5 | 1375 | 5 lanes |
| D6 | 1290 | 4 lanes |
| D7 | 1462 | 5 lanes |
| D8 | 653 | |
| D13 | 945 | |

Below a window about 1000px wide (GitHub on a phone, or a split window) a diagram wider than the container is scaled further, and that is where an edge can look clipped. Narrowing D2 and D4 means changing the layout (fewer ranks, shorter messages), which is a design change rather than a colour fix, so it is listed as an open item instead of being done silently here.
