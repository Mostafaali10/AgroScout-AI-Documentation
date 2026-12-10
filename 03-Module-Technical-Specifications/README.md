# Module Technical Specifications: how this folder relates to the SDD

## What you do in this file

**Owner:** Mostafa · **Track:** all four tracks (documentation) · **Sprint 1**

**You do:**
- One block only: this file explains the folder, and every `.md` file in it now opens with its own brief.
- Keep the three rules below unchanged. They are still the rule for the folder.
- Add no second copy of the design here. The design work is written in `growly-module-specs-v1/`, and this folder is reference only.
- Keep the conflicts table: it is the list of claims that contradict settled decisions, and each row now has a brief in the file that owns it.

**Read first:**
- `growly-module-specs-v1/README.md`: the whole file.
- `02-System-Design-Document-SDD/00-overview/scope-and-drivers.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-003-ai-inference.md` and `ADR-007-flutter-mobile-stack.md`.

**Done when:**
- A reader knows from this file alone that every file here opens with its owner's brief, and where the design work is written.
- No row of the conflicts table is left without a file that owns it.

**Status**: reference material, not a specification. Written 2026-12-08.

Every file in this folder carried the line `Status: Approved Baseline`. **That line was the folder's own claim.** No approval from the product owner, the team, or any review exists for it, and none was ever recorded. It is replaced in every file with `Reference only`, so nobody reads it as a decision.

## The rule

1. **The PRD and the SDD are the only sources for what the system does.** A stack choice, a library, a schema or a number in this folder carries no weight against either of them.
2. **Where this folder and the settled decisions disagree, the decisions win and the file here is wrong.** No reconciliation was attempted file by file, because this folder was written before the SDD was settled.
3. **Nothing here was deleted.** The original lines stay, so the work behind them is still readable.

## Conflicts found on 2026-12-08

| File | What it says | What the project decided |
| :-- | :-- | :-- |
| `01-AI-Stack/Computer-Vision/disease-detection.md` | YOLOv11 with 38 disease categories | The model and the taxonomy are open under `OQ-04`; no architecture and no class list is chosen. `ADR-003` (accepted 2026-12-08) keeps the model open inside it |
| `02-Flutter/local-storage.md` | Hive and Isar for the offline store | The local storage is `sqflite` (`ADR-007`, accepted 2026-12-08). `drift` and Hive are not taken |

## What to do with it

Keep the folder as reference for structure and coverage. Do not delete it: the module breakdowns still save work. If someone wants to update a file to match the SDD, that is a new task with the SDD open beside it, and the "Approved Baseline" line does not come back until the product owner actually approves it.
