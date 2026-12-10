# Flutter Application Architecture

## What you do in this file

**Owner:** Mahmoud · **Track:** Flutter · **Sprint 1**

**You do:**
- This folder is reference only. The app architecture is designed in `growly-module-specs-v1/02-Flutter/app-architecture.md`: the layers, where the API client and the local database sit, and how a screen gets its state.
- Read the three siblings before writing the pack file: `navigation.md`, `project-structure.md` and `state-management.md` in this folder are all inputs to that one design.
- Mark GetIt and the strict Clean Architecture split as a proposal. The pack file decides the layers, and it has to make the offline queue in `D5-offline-sync.md` possible.
- Add the routing decision to the pack file as a question: nothing in the SDD fixes a router, and the auth guard comes from `FR-00`.

**Read first:**
- `growly-module-specs-v1/02-Flutter/app-architecture.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-007-flutter-mobile-stack.md`.
- `02-System-Design-Document-SDD/04-flows/D5-offline-sync.md` lines 8 and 56, and `D8-sync-state-machine.md` lines 44 and 74.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-06-offline-mode-and-synchronization.md`.
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` line 13.

**Done when:**
- The pack file answers the four questions this file and its three siblings raise.
- No layer or state pattern here is presented as decided.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Clean Architecture implementation using BLoC pattern and dependency injection.

## Layered Structure

Divided into Presentation (Widgets/Blocs), Domain (UseCases/Entities), and Data (DataSources/Models/Repositories) with GetIt service locator.
