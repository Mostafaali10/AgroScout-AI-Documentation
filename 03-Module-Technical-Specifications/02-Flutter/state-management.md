# State Management Specification (BLoC)

## What you do in this file

**Owner:** Mahmoud · **Track:** Flutter · **Sprint 1**

**You do:**
- This folder is reference only. State is decided in `growly-module-specs-v1/02-Flutter/app-architecture.md`, question 3: which BLoC, what events, what states, and what happens to a screen when the app goes offline mid-request.
- Keep the Cubit and Bloc split below as a proposal, and let the pack file decide it against the offline queue.
- Write the one state that matters most for this app into the pack file: what a screen shows when the connection drops while a request is in flight (`ui-behaviour.md` line 13, the four states).
- Do not design per-screen states here. Each screen's states belong to its own pack file.

**Read first:**
- `growly-module-specs-v1/02-Flutter/app-architecture.md` and `growly-module-specs-v1/02-Flutter/ui-states-and-bilingual-copy.md`.
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` line 13.
- `02-System-Design-Document-SDD/04-flows/D5-offline-sync.md` and `D8-sync-state-machine.md`.

**Done when:**
- The state pattern is decided once, in the pack file, and every screen points at it.
- The offline mid-request state is written down.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Event and State definitions across mobile feature modules.

## BLoC Guidelines

Bloc/Cubit separation: Cubit for lightweight screen state, Bloc for complex event streams like sync queues and camera live stream.
