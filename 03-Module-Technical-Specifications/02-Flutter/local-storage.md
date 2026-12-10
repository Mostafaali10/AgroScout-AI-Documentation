# Local Storage & Caching Specification

## What you do in this file

**Owner:** Mahmoud · **Track:** Flutter · **Sprint 1**

**You do:**
- This folder is reference only. The local database is designed in `growly-module-specs-v1/02-Flutter/offline-sync-and-local-db.md`.
- Keep the 2026-12-08 note already at the top, and do not soften it: the store is `sqflite` (`ADR-007`), and Hive and Isar are out.
- Replace the storage design below with the two things the pack file needs from this file: the local tables, and which columns mirror the server and which are local only.
- Keep Flutter Secure Storage for tokens as a proposal, and check it against the auth design in `growly-module-specs-v1/02-Flutter/auth-and-session.md` (question 1).

**Read first:**
- `growly-module-specs-v1/02-Flutter/offline-sync-and-local-db.md` and `growly-module-specs-v1/02-Flutter/auth-and-session.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-007-flutter-mobile-stack.md`.
- `02-System-Design-Document-SDD/04-flows/D5-offline-sync.md` and `D8-sync-state-machine.md`.
- `02-System-Design-Document-SDD/00-overview/overview.md` line 57: the local DB container.

**Done when:**
- Nothing here reads as a decision for Hive or Isar.
- The local table list exists, with server mirrors marked as such.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

> **Note 2026-12-08:** the offline storage is settled as **`sqflite`**, not Hive and not Isar. `ADR-007` (accepted 2026-12-08) closes it, and the SDD carries it in `00-overview/overview.md` and in `00-overview/scope-and-drivers.md` (D-22). The Hive and Isar lines below are a proposal written before the SDD and are kept as written; where they disagree with the SDD, the SDD wins.

Hive and Isar embedded databases for high-speed offline operations.

## Storage Design

Isar NoSQL database for structured offline scouting missions and sensor telemetry; Flutter Secure Storage for tokens.
