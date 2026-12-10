# Mobile Project Directory Structure

## What you do in this file

**Owner:** Mahmoud · **Track:** Flutter · **Sprint 1**

**You do:**
- This folder is reference only. The structure is decided in `growly-module-specs-v1/02-Flutter/app-architecture.md`, question 4: the project structure and where a new feature goes.
- Keep the directory tree below as the starting point, and change it only if the pack file's layer decision requires it.
- Check the feature list against the PRD: auth, farms and fields, capture, results, reports, chat, settings. Anything with no FR behind it is out.
- Add no module for notifications: the transport is open (`OQ-09`), and the only designed surface is in-app (`ui-behaviour.md`).

**Read first:**
- `growly-module-specs-v1/02-Flutter/app-architecture.md`.
- `01-Product-Requirements-Document-PRD/04-Features/feature-catalog.md`.
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` line 13.
- `02-System-Design-Document-SDD/07-adr/ADR-007-flutter-mobile-stack.md`.

**Done when:**
- Every folder in the tree maps to an FR or is marked local-only.
- No module exists without a requirement behind it.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Standardized repository layout following Feature-First Clean Architecture.

## Directory Tree

`lib/core/` (network, storage, theme) and `lib/features/` (auth, farm_map, scouting, iot_dashboard, ai_chat).
