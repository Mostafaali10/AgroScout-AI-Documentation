# Communication Protocols (LoRaWAN, 4G-LTE & Wi-Fi)

## What you do in this file

**Owner:** Khadeja · **Track:** Embedded · **Sprint 1**

**You do:**
- This track is deferred, and the protocol is already decided and it is not what this file says: an HTTP REST POST from the node every 5 to 15 minutes, deep sleep between sends, no MQTT, no broker, no permanent connection (`02-System-Design-Document-SDD/07-adr/ADR-006-telemetry-http-rest.md`, `I3`).
- Mark the Wi-Fi mesh, LTE-M and LoRaWAN failover chain out as a proposal: no requirement asks for it, and the zero-budget rule rules out a cellular module in v1.
- Keep what binds: the node needs network access at the moment it sends, and a failed send is retried on the next cycle (`I3` errors table).
- Keep the node key fact: `X-Node-Key` comes from the node, and QR pairing of nodes is in v1 (`FR-MON-06`).

**Read first:**
- `growly-module-specs-v1/README.md`, "Deferred out of this round".
- `02-System-Design-Document-SDD/01-integration/contracts/I3-telemetry.md`: the whole file, especially "The decision in short".
- `02-System-Design-Document-SDD/07-adr/ADR-006-telemetry-http-rest.md`.
- `02-System-Design-Document-SDD/00-overview/scope-and-drivers.md` lines 58 and 90.

**Done when:**
- The file names HTTP REST as the protocol and no other bearer as decided.
- The failure rule matches the `I3` errors table.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Multi-bearer failover logic between Wi-Fi, LTE-M, and LoRaWAN.

## Failover Logic

Primary: Farm Wi-Fi mesh. Secondary: Quectel BG95 4G LTE-M. Tertiary: LoRaWAN 868MHz for emergency low-bandwidth heartbeats.
