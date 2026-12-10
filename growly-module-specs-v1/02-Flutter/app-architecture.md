# App architecture

> Brief for the Flutter track. Written 2026-12-10 against commit `7c04ae1`. Owner: Mahmoud.
> Design starts from the SDD contracts, not from
> `03-Module-Technical-Specifications/02-Flutter/`, which is pre-SDD reference material.

## What this file is for

The app already has screens built on mock data (SCRUM-5 and SCRUM-6, both done). This file decides
how those screens are organised now that the data is real: the layers, where the API lives, where
the local database lives, how state is held, and what each layer may call.

## Questions it must answer

1. What are the layers, and which direction may a dependency point?
2. Where does the sync queue sit relative to the API client and the local database?
3. How does a screen get its state: which BLoC, what events, what states, and what happens to a
   screen when the app goes offline mid-request?
4. What is the project structure, and where does a new feature go?
5. How does the app know it is offline, and who owns that flag (the shell, per
   `ui-behaviour.md` line 13)?
6. What is explicitly not in this file: the API contract, the sync state machine, the screens.

## Required sections

1. `## Layers`: presentation, domain, data, and the rule that ties them.
2. `## Project structure`: the folder tree with one line per folder.
3. `## State management`: BLoC conventions, one example feature, and the naming rule.
4. `## Offline-first shape`: where the local database and the queue sit in the diagram.
5. `## Dependency rules`: what may import what, in one table.
6. `## Boundaries`: which sibling file owns which concern.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/07-adr/ADR-007-flutter-mobile-stack.md`: the accepted decision.
  Maps are `flutter_map` with OpenStreetMap, local storage is `sqflite`, Firebase is an optional
  fallback only.
- `02-System-Design-Document-SDD/04-flows/D5-offline-sync.md`: the flow (line 8) and its rules
  (line 56). This is the shape the architecture has to make possible.
- `02-System-Design-Document-SDD/04-flows/D8-sync-state-machine.md`: the transition table (line 44)
  and the notes (line 74).
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-06-offline-mode-and-synchronization.md`:
  FR-SYNC-01 to FR-SYNC-05.
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` line 13: the four states, and
  the shell S32 that carries connection state and the pending counter on every screen.
- `02-System-Design-Document-SDD/00-overview/overview.md` line 57: the containers, where the App
  and its Local DB are drawn.

## What you hand to the other tracks

- To Backend: nothing direct. This is internal to the app.
- To the Flutter track itself: the rule every later file follows, so the four design files do not
  each invent their own structure.

## Done means

- [ ] The layer diagram exists and every arrow has a direction.
- [ ] The folder tree covers every feature the PRD names, including the deferred ones marked.
- [ ] The BLoC convention is shown with one real feature from the app, not a toy example.
- [ ] The local database and the queue have a named place in the diagram.
- [ ] The dependency table answers "may the data layer call the API client" and similar questions.
- [ ] Nothing in the file contradicts ADR-007 or D5.

## Watch out

- `03-Module-Technical-Specifications/02-Flutter/local-storage.md` says Hive and Isar. The decision
  is `sqflite` (ADR-007, accepted 2026-12-08). Do not design around Hive.
- `03-Module-Technical-Specifications/02-Flutter/state-management.md` and `project-structure.md` are
  three-line stubs. They name BLoC, which matches Sprint 0, but they contain no design.
- Firebase is a fallback for auth and push only. Firebase Storage is not used (ADR-007 item 3).

## Open items, do not invent an answer

- OQ-09: notifications are a decided capability with an undecided transport, so no push code is
  designed yet (I11).
- Whether the app uses Firebase auth at all, which ADR-007 leaves as a fallback.
