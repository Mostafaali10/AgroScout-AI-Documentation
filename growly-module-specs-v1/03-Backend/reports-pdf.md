# Reports (PDF)

> Brief for the Backend track. Written 2026-12-10 against commit `7c04ae1`. Owner: Nour.
> Contract: I10. Requirements: FR-REP-01 to FR-REP-05.

## What this file is for

A farm report is one endpoint that has to answer a question the user can hand to someone else:
"what happened on my farm this month". This file designs the request, the data it pulls, the PDF it
produces, and the honest answer when there is nothing to report.

## Questions it must answer

1. What is in the report, section by section, and which query feeds each section?
2. How does `period_days` behave outside 7, 30 and 90, and what does the endpoint return?
3. How does `include_sensor_data` behave this round, given the embedded track is deferred?
4. How does the PDF get built, with which library, and how is Arabic text handled?
5. What does the endpoint return when the range has no detections?
6. What are the page design, the maximum number of images, and the file name?

## Required sections

1. `## The report's contents`: the mandatory items, with the data behind each one.
2. `## Request and validation`: `field_id`, `period_days`, `include_sensor_data`, and the limits.
3. `## Queries`: the reads, and how they stay inside one farm.
4. `## Rendering`: the library, the fonts, and RTL handling for Arabic labels.
5. `## Empty ranges`: the `NO_DATA_IN_RANGE` answer and the copy it drives in the App.
6. `## Delivery`: the content type, the file name, and why nothing is stored.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/01-integration/contracts/I10-reports.md`: purpose (6), request
  (10), the period rule (17), response and file name (23), mandatory content (25), the error table
  (33), rules (42), TBDs (47).
- `02-System-Design-Document-SDD/03-api/openapi.yaml` line 1571: the reports path and its parameters.
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md`: the table (31) and the note on
  binary responses.
- `02-System-Design-Document-SDD/02-data/data-dictionary.md`: `detections` (120) and `fields` (67),
  the two tables a report reads, plus `sensor_readings` (168) for the deferred section.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-09-export-reports.md`:
  FR-REP-01 to FR-REP-05, which the contract implements.

## What you hand to the other tracks

- To Flutter: the content type, the file name pattern, the error codes, and how a failed report is
  retried.
- To the owner: one sample PDF, which is the cheapest way to agree the contents and the page design.
- To the AI track: nothing. A report carries detections that already exist, not a model summary.

## Done means

- [ ] Every section of the report has a query behind it, and the query is scoped to one farm.
- [ ] `period_days` rejects anything other than 7, 30 or 90, with the documented code.
- [ ] An empty range returns `NO_DATA_IN_RANGE` (422), never a blank PDF.
- [ ] Arabic labels render correctly in the PDF, checked on a real file.
- [ ] The file name matches I10 line 23 exactly.
- [ ] The sensor section is either omitted this round or marked as deferred in the file.

## Watch out

- The stub folder has no report file. `03-Module-Technical-Specifications/03-Backend/`
  `service-design.md` lists "report generation" under the Core API in one line and says nothing
  about contents. Do not carry over a scheduled email delivery or a dozen report types: no
  endpoint, table or requirement supports them.
- v1 is synchronous: one request, the PDF in the response (I10 rule 1). Do not design a job queue.
- `NO_DATA_IN_RANGE` is a documented state, not a bug. Do not return an empty PDF for it.
- The Worker role is refused this endpoint (403), per the role table in `auth-and-roles.md`.

## Open items, do not invent an answer

- The PDF generation library (I10 line 47).
- The maximum number of images in one report (I10 line 47).
- The page design (I10 line 47), which the owner decides once he sees a sample.
