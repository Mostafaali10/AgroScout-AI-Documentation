# Edge Camera Integration & Optical Setup

## What you do in this file

**Owner:** Khadeja · **Track:** Embedded · **Sprint 1**

**You do:**
- This track is deferred, and in v1 there is no edge camera box: `02-System-Design-Document-SDD/01-integration/contracts/I6-field-camera.md` opens by saying the camera is a screen inside the App.
- Mark the 16mm lens, the pan-tilt mount and the IR-cut filter as out of scope for v1.
- Keep this file only as material for the deferred drone path (`I7`, `OQ-02`), where the GPS source is still open.
- Do not design an image path that bypasses `I1`: any source must supply the same fields `I6` lists.

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/01-integration/contracts/I6-field-camera.md`: the whole file.
- `02-System-Design-Document-SDD/01-integration/integration-table.md` line 19: the I7 row, which is still TBD and has no contract file.
- `02-System-Design-Document-SDD/07-adr/ADR-008-camera-mobile-primary.md`.

**Done when:**
- The file states that v1 captures from the phone.
- Every edge-camera line is marked out of scope.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Lens focal length, aperture tuning, and mechanical pan-tilt mount.

## Optical Setup

16mm telephoto C-mount lens with motorized IR-cut filter for accurate daylight color balance without leaf discoloration.
