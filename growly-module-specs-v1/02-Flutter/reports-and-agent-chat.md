# Reports and the agent chat

> Brief for the Flutter track. Written 2026-12-10 against commit `7c04ae1`. Owner: Noureen.
> Contracts: I10 (reports) and I5 (agent, through the Backend). Requirements: FR-REP-01 to
> FR-REP-05, FR-AGT-01 to FR-AGT-05.

## What this file is for

Two screens that ask the Backend for something expensive and then show it: a PDF report the user
saves and shares, and a conversation with the AI Agent that may start from a detection ("Ask
Agro"). Both have rules about what the app does and does not own.

## Questions it must answer

1. What does the report request contain, and what does the app do with the bytes it gets back?
2. Which failures are user errors (no data in the range) and which are system errors?
3. How does "Ask Agro" open a conversation with the detection and its image attached?
4. What does a chat turn show, and where do `sources` and `confidence` appear, if at all?
5. Who writes the advisory notice, and why the app must not add its own?
6. What does the chat do offline, and what happens when the Agent is unavailable?

## Required sections

1. `## Report request`: the body, the period options, and the field or whole farm choice.
2. `## Handling the PDF`: saving, opening, sharing, and what happens on a repeat request.
3. `## Report errors`: `NO_DATA_IN_RANGE`, `REPORT_FAILED`, `403`, and what the user can do next.
4. `## Ask Agro`: the button, the payload it causes, and the conversation it opens.
5. `## Chat screen`: the message list, the composer, the attached detection card, sources.
6. `## Offline and failure`: what is disabled offline and what the user sees.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/01-integration/contracts/I10-reports.md`: request (line 10),
  response (23), errors (29), rules (42), TBDs (47).
- `02-System-Design-Document-SDD/01-integration/contracts/I5-ai-agent.md`: what the Backend sends
  to the Agent (line 15), the reply (51), the image rules (69), errors (96).
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-09-export-reports.md`:
  FR-REP-01 to FR-REP-05.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-12-ai-agricultural-agent.md`:
  FR-AGT-01 to FR-AGT-05, including the advisory-only rule.
- `02-System-Design-Document-SDD/03-api/openapi.yaml`: reports (1571) and the chat endpoints
  (1482, 1510, 1544).
- `02-System-Design-Document-SDD/04-flows/D7-ai-agent.md` line 42: the rules the flow imposes on
  the client.

## What you hand to the other tracks

- To Backend: the report request the app sends and the filename handling it expects.
- To Backend: what the chat screen needs in a reply, so the Backend's proxy passes it through
  unchanged.
- To the AI track: which parts of the reply the user actually sees, which decides whether
  `sources` is worth producing.

## Done means

- [ ] The report request matches I10 field by field, and the period options are only 7, 30 and 90.
- [ ] The app never composes the advisory notice; it displays what the Backend sends.
- [ ] Ask Agro is designed as a real path: which endpoint, what is attached, what the user sees.
- [ ] `AGENT_UNAVAILABLE` and `REPORT_FAILED` have a retry path and a message.
- [ ] The chat's offline behaviour is stated (it needs a connection; say so on screen).
- [ ] The PDF is shareable through the platform share sheet, as FR-REP-05 asks.

## Watch out

- `03-Module-Technical-Specifications/02-Flutter/screen-specifications.md` says nothing useful
  here. The screen decisions are in `06-cross-cutting/ui-behaviour.md` line 49.
- The Agent does not own the notice. `DISCLAIMER_TEXT` is a Backend constant in `ar` and `en`
  (I5 line 51), and an Agent that returns its own notice has it ignored.
- No custom date range on a report: I10 accepts 7, 30 or 90 days only.

## Open items, do not invent an answer

- The PDF library and the page design (I10 line 47).
- The maximum number of images in one report (I10 line 47).
- Whether `sources` and `confidence` can be produced by the chosen provider (ADR-009 TBDs).
