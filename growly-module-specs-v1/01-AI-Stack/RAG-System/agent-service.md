# Agent service (I5, ADR-009)

> Brief for the RAG System track. Written 2026-12-10 against commit `7c04ae1`. Owner: Mostafa, with Omnia.
> Contract: `01-integration/contracts/I5-ai-agent.md`. Decision: ADR-009 (accepted 2026-12-08).

## What this file is for

The chat advisor. A user asks about a disease, sometimes from a detection with its image attached,
and gets an answer ordered as symptoms, causes, impact, then prevention and treatment. This file
designs that service: what it receives, what it answers from, what it must never say, and how it
stays free.

## Questions it must answer

1. What does the service receive on each turn, and what does it keep between turns?
2. Which model and which retrieval, within the zero-budget rule? State the provider options and
   what each costs, and pick one for v1 or leave it as a named open decision with a date.
3. How is the answer grounded so it is not improvised: which knowledge sources, stored how, and
   how a source is cited back in `sources`.
4. What does the Agent do when it does not know, and when the question is outside agronomy?
5. How does the attached image and detection get used, and for how many turns does it stay attached?
## Required sections

1. `## Request and response`: the I5 shapes by reference, with the fields the service owns.
2. `## Context use`: farm context, history, recent detections, latest readings, and what is
   deliberately excluded (no email, no name, no account data).
3. `## Knowledge and retrieval`: the summary only; the detail is in
   `knowledge-library-and-ingestion.md` and `retrieval-and-grounding.md`.
4. `## Answer contract`: the required order of the reply, the language rule, and the refusal cases.
5. `## The attachment`: the image and detection, the retention rule, and the turn counter.
6. `## Failure and fallback`: the provider outage path, and the code the Backend returns.
7. `## Cost`: what the design costs per month, and what happens at the free-tier limit.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/01-integration/contracts/I5-ai-agent.md`: Purpose (7), what
  changed on 2026-12-03 (11), Request (15), Response (51), the image and its retention (69), how
  many turns carry the image (81), Rules (87), Errors (96), TBDs (102).
- `02-System-Design-Document-SDD/07-adr/ADR-009-ai-agent-llm.md`: the accepted decision, the zero
  budget, the no-GPU constraint, and the options that were rejected.
- `02-System-Design-Document-SDD/04-flows/D7-ai-agent.md`: the diagram's rules (line 42) and its
  open TBDs (line 53).
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-12-ai-agricultural-agent.md`:
  FR-AGT-01 to FR-AGT-05, including the advisory-only rule.
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 54: `AGENT_UNAVAILABLE` and the
  retry rule the App applies.
- `02-System-Design-Document-SDD/02-data/data-dictionary.md` line 188: `chat_messages`, the table
  the Backend stores the conversation in.

## What you hand to the other tracks

- To Backend: the reply shape, the `sources` and `confidence` semantics, and the conditions that
  produce `AGENT_UNAVAILABLE`.
- To Backend: the language field, so the answer arrives in the language of the request.
- To Flutter, through Backend: what a chat turn contains, so the App can render sources and the
  attached detection.

## Done means

- [ ] The request and response the service expects match I5 exactly, including the attachment block.
- [ ] The provider and retrieval choice is made, or is an open item with a named owner and date.
- [ ] The answer order (symptoms, causes, impact, prevention and treatment) is enforced, not hoped for.
- [ ] The refusal and uncertainty behaviour is written, with the words the user sees.
- [ ] The retention rule for the attached image matches I5 line 69.
- [ ] The cost of the design is stated, and it is zero or inside the free tier.

## Watch out

- `03-Module-Technical-Specifications/01-RAG-System/ai-agent-architecture.md` and
  `knowledge-base-design.md` are three-line stubs naming a fine-tuned LLM and a vector store, with
  no decision behind either.
- The Agent does not write the advisory notice. It is the Backend constant `DISCLAIMER_TEXT` in
  `ar` and `en` (I5 line 51). An Agent that returns its own notice has it ignored.
- Do not put farm data in a log or in a prompt that leaves the system.

## Open items, do not invent an answer

- The provider, the model and the retrieval library (ADR-009 TBDs).
- The retention window for the attached image (I5 line 69 and the TBDs at line 102).
- Whether `confidence` and `sources` can be produced at all by the chosen provider.
