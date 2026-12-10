# Power Management, Battery & Solar Charging

## What you do in this file

**Owner:** Khadeja · **Track:** Embedded · **Sprint 1**

**You do:**
- This track is deferred, and no pack file carries this folder.
- Keep the deep-sleep part: it is what `I3` relies on, since the node sleeps between sends.
- Mark the LiFePO4 pack, the MPPT controller and the 50W panel as a proposal: nothing in the SDD fixes a power design, and the rover that would need it is out of scope.
- If the node build needs a power figure, write it as an open question with the sensor list from `I3` behind it.

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/01-integration/contracts/I3-telemetry.md`: "The decision in short".
- `02-System-Design-Document-SDD/00-overview/scope-and-drivers.md` line 34.

**Done when:**
- The deep-sleep behaviour matches `I3`.
- No power design is presented as decided.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

MPPT solar charge controller, LiFePO4 battery pack, and deep-sleep profiling.

## Power Architecture

12V 20Ah LiFePO4 battery pack coupled with 50W monocrystalline solar panel and CN3795 MPPT solar charge controller.
