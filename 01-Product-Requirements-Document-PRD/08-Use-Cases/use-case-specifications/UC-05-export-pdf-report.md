# Use Case Specification: UC-05 Exporting Shareable PDF Agronomic Report

> **Status**: Draft – Derived from Source File  
> **Module**: PRD / Use Case Specifications  
> **Source Reference**: `Source File.docx` (§2, §3 F9, §5)  
> **Added**: 2026-12-03. The catalogue listed UC-05 with no specification file. This file is built only from what the PRD already establishes: the catalogue row, `FR-REP-01..05`, `US-09.1..09.3`, `FEAT-09`, and the role matrix in `03-Users-and-Roles/user-roles.md`. Where the PRD does not settle something, it is listed as an open point in §5 instead of being filled in.

---

## 1. Actors
- **Primary Actor**: Farm Manager (the role named in the UC-05 catalogue row) `(Source: §3 F9)`.
- **Other permitted roles**: Farm Owner and Agronomist. The role matrix grants "Export PDF Inspection Reports" to Owner, Manager and Agronomist, and withholds it from Worker `(Source: §3 F9)`.
- **Supporting Systems**: Reporting Engine (compiles the report), native mobile OS share sheet, device local storage.
- **Open point OQ-UC05-01**: the catalogue names Farm Manager as the only primary actor, while `US-09.1` is written from the Agronomist's side and `US-09.3` from the Farm Manager's. Which role is primary for this use case?

---

## 2. Preconditions
- The user is authenticated and their role permits export: Owner, Manager or Agronomist, not Worker `(Source: §3 F9)`.
- A farm is selected as the active farm, and that farm has at least one registered field `(Source: §3 F10)`.
- The selected report scope contains at least one stored inspection with the mandatory content of FR-REP-02: image, disease label, capture date/time and, where available, GPS coordinates.
- The app can reach the Backend. The report is compiled from stored inspection data, not from the device.

---

## 3. Main Success Scenario (Nominal Flow)
1. The user opens the Reports destination from the app navigation `(Source: §3 F1; US-01.2)`.
2. The user selects the report scope: the whole active farm, or one registered field `(Source: §3 F9; FR-REP-04)`.
3. The user sets the period the report covers. FR-REP-03 refers to "the period the report covers", but the PRD does not say how that period is entered — **open point OQ-UC05-02**.
4. The user triggers report generation `(Source: §3 F9; FR-REP-01)`.
5. The system compiles the findings inside the selected scope: high-resolution detection images, identified disease labels, capture dates and timestamps, and GPS coordinates `(Source: §3 F9; FR-REP-02)`.
6. Where sensor nodes are linked to the inspected area, the report embeds the ambient air temperature, air humidity and soil moisture readings recorded in that field over the covered period. The readings are read from the field's telemetry stream when the report is generated, and no reading is bound to an individual detection `(Source: §3 F9; FR-REP-03; Decision: 2026-12-01, OQ-03)`.
7. The system produces a formatted, printable PDF document `(Source: §3 F9; FR-REP-01)`.
8. The PDF reaches the app, which saves it to local device storage and offers the native OS share sheet so the user can send it through messaging apps, email or cloud drives `(Source: §3 F9; FR-REP-05)`.

---

## 4. Alternative & Exception Flows
- **4a. Field with no sensor readings in the covered period**: the report is produced without the telemetry section `(FR-REP-03)`.
- **4b. Worker attempts to export**: the export action is not available to the Worker role `(Source: §3 F9; role matrix)`.
- **4c. No detections in the selected scope and period**: the Backend returns `NO_DATA_IN_RANGE` (422), and no report is produced for that period (I10-reports.md; errors.md; ui-behaviour.md).
- **4d. No connectivity**: report generation is synchronous and requires a connection; offline report generation is not supported (I10-reports.md).
- **4e. Large or slow report**: the PRD sets no page limit, no image-count limit and no generation timeout — **open point OQ-UC05-05**.

---

## 5. Open Points (for the PRD owner)

| ID | Question | What the PRD already fixes |
| :--- | :--- | :--- |
| **OQ-UC05-01** | Which role is the primary actor: Farm Manager alone, or all three of Owner / Manager / Agronomist? | Role matrix grants export to Owner, Manager and Agronomist and denies Worker; the catalogue row names Farm Manager; `US-09.1` is written for the Agronomist |
| **OQ-UC05-02** | How does the user set the period the report covers — presets, free date range, or a default such as the current season? | FR-REP-03 presumes a covered period exists; FR-REP-04 fixes only the farm/field scope |
| **OQ-UC05-03** | What happens when the selected scope has no detections in the period? | Nothing in FR-REP-01..05. Resolution: I10-reports.md, errors.md and ui-behaviour.md specify `NO_DATA_IN_RANGE` (422) and no report |
| **OQ-UC05-04** | Can a report be requested with no connectivity, and is the request queued until the connection returns? | FR-REP-05 covers saving and sharing a file that has already been produced. Resolution: I10-reports.md specifies synchronous generation and no offline report |
| **OQ-UC05-05** | Maximum images per report, maximum page count, and maximum acceptable generation time? | FR-REP-02 asks for high-resolution images and sets no cap |
| **OQ-UC05-06** | Language of the generated PDF — Arabic, English, or both? | Nothing in the PRD |

These six entries do not block the use case: the nominal flow above runs with any answer. OQ-UC05-03 and OQ-UC05-04 have resolution references to the existing SDD contract; the remaining four should be settled before the specification is marked final.
