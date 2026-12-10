# Offline-First Synchronization Engine

## What you do in this file

**Owner:** Mahmoud · **Track:** Flutter · **Sprint 1**

**You do:**
- This folder is reference only. The queue and the sync design are in `growly-module-specs-v1/02-Flutter/offline-sync-and-local-db.md`.
- Follow the state machine, do not invent one: the transitions are in `D8-sync-state-machine.md` line 44, and the `Uploading` to `Completed` shortcut was removed on purpose (line 59).
- Mark the background scheduler as a proposal. The pack file decides what triggers an attempt: a connectivity change, the app coming to the foreground, a timer, or the user.
- Carry the retry rules from `I1` line 63 and the per-code retry column in `errors.md` line 31 into the pack file, so a retry cannot duplicate an upload.

**Read first:**
- `growly-module-specs-v1/02-Flutter/offline-sync-and-local-db.md`.
- `02-System-Design-Document-SDD/04-flows/D5-offline-sync.md` lines 8 and 56.
- `02-System-Design-Document-SDD/04-flows/D8-sync-state-machine.md` lines 44, 59, 74, 82.
- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md` line 63.

**Done when:**
- Every state named here exists in `D8`.
- Nothing promises a state the flow does not have.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Queue management, dirty-flag tracking, and conflict resolution.

## Sync Protocol

Background sync worker running via `workmanager`; watches network status and flushes pending image/log queues upon reconnection.
