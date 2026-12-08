# r7 — 2026-12-07 — ready to replace

This folder is the complete AgroScout AI document set at revision **r7 (2026-12-03)**, the last organised revision in the project Drive folder `1fv2dIRFObnqFa_IWvQoQhPh2XpOut7Yu`.

Every file is byte-for-byte the one that ships in `PRD-r7.zip`, `SDD-r7.zip` and `06-UX-UI-Design-Documentation-r7.zip` in that folder. Nothing was reformatted, re-exported or edited. The only change is the three top-level folder names, so they match the repository.

## Folder mapping

| In this folder | Inside the zips | In the repository |
| :-- | :-- | :-- |
| `01-Product-Requirements-Document-PRD/` | `PRD/` | `01-Product-Requirements-Document-PRD/` |
| `02-System-Design-Document-SDD/` | `SDD/` | `02-System-Design-Document-SDD/` |
| `06-UX-UI-Design-Documentation/` | `06-UX-UI-Design-Documentation/` | `06-UX-UI-Design-Documentation/` |

## File count

| Folder | Files |
| :-- | --: |
| `01-Product-Requirements-Document-PRD/` | 38 |
| `02-System-Design-Document-SDD/` | 38 |
| `06-UX-UI-Design-Documentation/` | 25 |
| top level (`README.md`, `CHANGELOG-r7.md`) | 2 |
| **total** | **103** |

That is the 102 files of the r7 set plus this README. By type: 102 `.md` and 1 `openapi.yaml` (`02-System-Design-Document-SDD/03-api/openapi.yaml`). No images, no PDFs inside the document trees. `CHANGELOG-r7.md` at the top is the changelog that shipped inside `PRD-r7.zip`; it is identical to `CHANGELOG.md` in the r7 Drive folder.

## This replaces those three folders wholesale

r7 is not an addition on top of the current tree. Against GitHub `main` at `a4d670d` (the r5 state), r7 **adds 5 files** and **changes the content of 61 existing ones**: 20 in the PRD, 24 in the SDD, 17 in the UX folder (those 17 are the files that carried the `Status: Approved Baseline` line removed in G63).

Replace the three folders as a unit. Do not merge file by file onto the old ones, and do not copy only the new files.

The 5 files that r7 adds and `main` does not have:

- `01-Product-Requirements-Document-PRD/08-Use-Cases/use-case-specifications/UC-05-export-pdf-report.md`
- `01-Product-Requirements-Document-PRD/11-decisions/decisions-log-r7.md`
- `02-System-Design-Document-SDD/01-integration/contracts/I11-notifications.md`
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md`
- `06-UX-UI-Design-Documentation/README.md`

In the other direction, no file in `main` is missing from r7 in these three folders, so nothing has to be deleted after the replacement.

## What r7 does not contain

- `05-tracks/` and `01-integration/contracts/I7-drone.md` arrived in **r8**, not r7. `I11-notifications.md` is here.
- `01-Product-Requirements-Document-PRD/11-decisions/` holds `decisions-log-r7.md` only. The cross-check script and its output are not part of the zip.

## The rest of the tree is untouched

`03-Module-Technical-Specifications/`, `04-Project-Management-Plan/`, `05-Testing-Production-Documentation/`, `07-Research-References/`, `08-Shared-Templates/`, the root files (`README.md`, `DOCUMENTATION-INDEX.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE`, `Source File.docx`) and `.github/` are not in this folder and are not changed by it.

Two things to keep in mind about that untouched part:

- `03-Module-Technical-Specifications/` still describes itself as an approved baseline and carries model names, class counts and accuracy numbers that contradict open decision **C4 / OQ-4**. It was outside r7's scope.
- In r7 the nine ADRs in the SDD were all `Status: Proposed` (**C3**). On 2026-12-08 the owner accepted seven of them (ADR-001, 003, 005, 006, 007, 008, 009); ADR-002 and ADR-004 stay partly Superseded. `OQ-2` (drone path and its GPS source) and `C4 / OQ-4` (model, taxonomy, dataset) are still open in this revision.
