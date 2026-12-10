# Offline sync and the local database

> Brief for the Flutter track. Written 2026-12-10 against commit `7c04ae1`. Owner: Mahmoud.
> Requirements: FR-SYNC-01 to FR-SYNC-05. Flows: D5 and D8. Decision: ADR-007 (`sqflite`).

## What this file is for

A farmer in a field with no signal is the normal case, not the exception. This file designs the
local database and the queue that makes capture work offline and guarantees nothing is lost or
duplicated when the network comes back.

## Questions it must answer

1. What tables exist locally, what columns, and which of them mirror the server and which are
   local-only?
2. What is the exact state machine of one queued item, from capture to a completed result?
3. What triggers an upload attempt: connectivity change, app foreground, a timer, or the user?
4. How are retries scheduled, how many, and what stops them?
5. What does the user see while items are pending, and where is that counter shown?
6. What happens on sign-out, on reinstall, and when the same photo is uploaded twice?

## Required sections

1. `## Local schema`: the tables, their columns, and the indexes that make the queue queries cheap.
2. `## State machine`: the D8 transition table, restated for the app with the triggers.
3. `## Upload scheduling`: what starts an attempt and what backs off.
4. `## Idempotency`: how `client_uuid` prevents a duplicate, including after a crash.
5. `## The pending counter`: where it lives in the UI (shell S32) and what it counts.
6. `## Lifecycle`: sign-out, reinstall, storage full, and photo deletion.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/04-flows/D5-offline-sync.md`: the flow (line 8) and the rules
  (line 56).
- `02-System-Design-Document-SDD/04-flows/D8-sync-state-machine.md`: the transition table (line 44),
  why the `Uploading` to `Completed` shortcut was removed (line 59), the notes (line 74), and the
  test the traceability matrix expects (line 82).
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-06-offline-mode-and-synchronization.md`:
  FR-SYNC-01 to FR-SYNC-05.
- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md` line 63: the rules
  that make a retry safe.
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` line 13: the offline state and
  the shell that carries the pending counter.
- `02-System-Design-Document-SDD/07-adr/ADR-007-flutter-mobile-stack.md`: `sqflite`, and why Hive
  is out.

## What you hand to the other tracks

- To Backend: the retry behaviour the queue produces, so `client_uuid` uniqueness is enough.
- To Backend: the maximum age an item may sit queued, if any, which affects when a record appears
  in history.
- To the Flutter track: the local schema every feature reads from, so no feature invents its own
  cache.

## Done means

- [ ] The local schema has tables, columns and indexes, not a paragraph.
- [ ] The state machine has every transition D8 has, with a trigger for each.
- [ ] Retry counts and backoff are numbers.
- [ ] A crash mid-upload cannot produce a duplicate or a lost photo, and the file says how.
- [ ] Sign-out behaviour matches FR-AUTH-04 exactly.
- [ ] The pending counter's definition matches what the dashboard and the shell show.

## Watch out

- `03-Module-Technical-Specifications/02-Flutter/offline-sync.md` is a three-line stub naming a
  sync protocol that was never designed. D5 and D8 are the design.
- Hive and Isar are out (ADR-007). Do not carry the stub's storage choice over.
- The server has only three statuses. `pending_upload` and `uploading` are the app's own, and
  nothing in the API may be added for them (I2 rule 1).

## Open items, do not invent an answer

- Whether queued photos survive a sign-out, which FR-AUTH-04 states and this file must restate
  precisely.
- The retention of a completed detection's image on the device, which the PRD does not fix.
- OQ-09: whether a queued upload ever produces a notification.
