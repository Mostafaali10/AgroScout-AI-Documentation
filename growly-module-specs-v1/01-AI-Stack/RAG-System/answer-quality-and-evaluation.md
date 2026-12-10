# Answer quality and evaluation

> Brief for the RAG System track. Written 2026-12-10 against commit `7c04ae1`. Owner: Mostafa, with Omnia.
> Decision: ADR-009 (accepted 2026-12-08). Contract: I5.

## What this file is for

Nobody on the team is an agronomist, so "the answers look good" is not a measurement. This file
decides how the agent's answers are judged: the criteria, the question set they are judged on, how
retrieval is scored apart from the model, and the pass bar for v1.

## Questions it must answer

1. What makes an answer good here, in what order of importance, and who decides that list?
2. What is the evaluation set: how many questions, written by whom, from the library or from real
   farm questions, and with an expected answer or only an expected source?
3. How is retrieval scored on its own (did the right chunk come back, in the top k), so a bad
   answer can be blamed on the library rather than the model?
4. How is grounding scored: is every claim in the answer supported by a retrieved chunk, and how is
   that checked without reading every answer by hand?
5. What is the pass bar for v1, and what happens to the release if it is missed?
6. What can this evaluation never prove, given that no certified agronomist reviews the answers?

## Required sections

1. `## What a good answer is`: the criteria, in order, with the weight of each.
2. `## The question set`: size, sources, ownership, and how it grows.
3. `## Retrieval metrics`: the top-k hit rate and the empty-result case.
4. `## Answer metrics`: grounding, the FR-AGT-03 order, uncertainty wording, and language.
5. `## The run`: when it runs, who reads it, and what is recorded.
6. `## Limits`: what this cannot prove, stated plainly for the report and the demo.

## Read first (paths at 7c04ae1)

- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-12-ai-agricultural-agent.md`:
  FR-AGT-03 for the answer structure (line 27) and its verification (line 34), FR-AGT-05 for the
  uncertainty rule (line 41) and its verification (line 44).
- `02-System-Design-Document-SDD/01-integration/contracts/I5-ai-agent.md`: the response fields
  (lines 51 and 59 to 63), the notice rule (line 65), and the rule that the agent asserts no
  certainty (line 88).
- `02-System-Design-Document-SDD/07-adr/ADR-009-ai-agent-llm.md`: answer quality "is measured by
  RAG quality more than by the model itself" (line 60), the library that has to be collected first
  (line 61), and the open TBDs (line 65).
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 54: `AGENT_UNAVAILABLE`, which is
  not a quality failure and must not be counted as one.
- `02-System-Design-Document-SDD/02-data/data-dictionary.md` line 202: `sources` and `confidence`
  as stored, the two fields a quality review reads back.

## What you hand to the other tracks

- To this track: the score, which decides whether a prompt or library change is kept or reverted.
- To the owner: one table of questions with pass or fail, the only honest quality claim the project
  can make.
- To the Backend: nothing. Evaluation runs offline and never touches a live conversation.

## Done means

- [ ] The criteria are listed in priority order, with the rule for a tie.
- [ ] The question set has a size, an owner, and a rule for adding a question after a bad answer.
- [ ] Retrieval and the model are scored separately, so a failure points at one of them.
- [ ] Grounding is checked by a method another person can repeat, not by impression.
- [ ] The pass bar is a number, and the file says what happens when it is missed.
- [ ] The limits are written for the report: what this evaluation cannot prove.

## Watch out

- `03-Module-Technical-Specifications/02-Computer-Vision/model-evaluation.md` carries invented numbers
  (mAP@0.5:0.95 88.4%, top-1 96.2%, false positives under 2.1%). No measurement exists behind them.
  Do not carry that style into an answer-quality claim.
- `03-Module-Technical-Specifications/02-Computer-Vision/explainable-ai.md` assumes a certified agronomist
  reviews outputs. There is no agronomist on the team, so say what the review actually is.
- A provider outage is `AGENT_UNAVAILABLE` (I5 line 90), not a wrong answer. Keep it out of the
  quality score.

## Open items, do not invent an answer

- The pass bar: no document sets a quality target for the agent anywhere in the PRD or the SDD.
- Who writes the expected answers, since no agronomist is available.
- Whether the question set is written in Arabic, English, or both (the chat answers in both).
