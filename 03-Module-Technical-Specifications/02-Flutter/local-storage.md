# Local Storage & Caching Specification

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

> **Note 2026-12-08:** the offline storage is settled as **`sqflite`**, not Hive and not Isar. `ADR-007` (accepted 2026-12-08) closes it, and the SDD carries it in `00-overview/overview.md` and in `00-overview/scope-and-drivers.md` (D-22). The Hive and Isar lines below are a proposal written before the SDD and are kept as written; where they disagree with the SDD, the SDD wins.

Hive and Isar embedded databases for high-speed offline operations.

## Storage Design

Isar NoSQL database for structured offline scouting missions and sensor telemetry; Flutter Secure Storage for tokens.
