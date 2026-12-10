# Navigation & Routing Architecture

## What you do in this file

**Owner:** Mahmoud · **Track:** Flutter · **Sprint 1**

**You do:**
- This folder is reference only. Routing is part of the app architecture, designed in `growly-module-specs-v1/02-Flutter/app-architecture.md`, and the auth guard in `growly-module-specs-v1/02-Flutter/auth-and-session.md`.
- Add the routing question to the pack file: which router, what the guard reads, and what a deep link does when there is no session.
- Do not pick a router here. No document names one, and a router is a stack choice the pack file records as a decision.
- Keep the screens this file implies in step with `ui-behaviour.md` line 49, where the screen decisions live.

**Read first:**
- `growly-module-specs-v1/02-Flutter/app-architecture.md` and `growly-module-specs-v1/02-Flutter/auth-and-session.md`.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-00-authentication.md`.
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` lines 13 and 49.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-05-settings-and-profile.md`.

**Done when:**
- The router choice is recorded as an open decision in the pack file.
- No router is named as settled here.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Declarative routing with GoRouter supporting deep-links and auth guards.

## Routing Strategy

GoRouter implementation with stateful shell navigation for bottom bar and nested routes for farm parcel drill-downs.
