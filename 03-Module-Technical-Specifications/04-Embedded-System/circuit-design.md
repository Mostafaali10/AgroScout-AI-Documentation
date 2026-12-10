# Circuit Design & PCB Layout Specifications

## What you do in this file

**Owner:** Khadeja · **Track:** Embedded · **Sprint 1**

**You do:**
- This track is deferred, and no pack file carries this folder.
- Keep it as reference for the node build only, and mark the rover motor and driver parts out of scope (the rover is out, `I6`, `ADR-008`).
- Check the sensor rail and the decoupling against the sensors `I3` lists: three core readings plus three optional ones.
- Do not present this as a design the team builds from this round. Nothing here is reviewed, and no requirement asks for a PCB.

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/01-integration/contracts/I3-telemetry.md`.
- `02-System-Design-Document-SDD/00-overview/scope-and-drivers.md` lines 34 and 39.
- `02-System-Design-Document-SDD/07-adr/ADR-002-telemetry-camera-drone.md`: the part that still stands.

**Done when:**
- Every section is marked in scope (node) or out (rover).
- No unreviewed design is presented as approved.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Power rails, decoupling capacitors, surge protection, and ground planes.

## PCB Guidelines

4-layer FR4 PCB with separated analog ground plane for precision capacitive soil sensor readouts; reverse-polarity diode protection.
