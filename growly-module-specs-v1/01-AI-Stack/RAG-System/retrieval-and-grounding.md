# Retrieval and grounding

> Brief for the RAG System track. Written 2026-12-10 against commit `7c04ae1`. Owner: Mostafa, with Omnia.
> Decision: ADR-009 (accepted 2026-12-08). Contract: I5.

## What this file is for

A question comes in, the library is searched, an answer comes out with sources behind it. This file
designs the middle: the query, the chunks, the prompt, the citation, and the refusal.

## Questions it must answer

1. What is the retrieval query for one chat turn, given the question, the history and the attached
   detection?
2. How many chunks are retrieved, how are they ranked, and what is the relevance cutoff below
   which the agent says it has no source?
3. How is the prompt assembled so the model answers in the order FR-AGT-03 asks for (symptoms,
   causes, impact, then prevention and treatment) without inventing anything?
4. How does a retrieved chunk become one entry in `sources` (`{title, reference}`), and what goes in
   `reference`: page, section, or both?
5. What does the agent do when the question is outside agronomy, when retrieval is empty, or
   when the question contradicts the retrieved text?
6. How does the attached image and detection change the answer path, and what does `confidence`
   mean when the model supports it?

## Required sections

1. `## The retrieval query`: what is embedded, and what is passed as plain text.
2. `## Ranking and cutoff`: the k, the ordering, and the "no source" threshold.
3. `## Prompt assembly`: system prompt, chunks, context block, attachment, and language.
4. `## Citations`: one entry per used chunk, and the rule against citing an unused one.
5. `## Refusal and uncertainty`: the words the user sees, and the cases that trigger them.
6. `## The attachment path`: the image, the detection result, and how many turns it stays.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/01-integration/contracts/I5-ai-agent.md`: the request and its
  `context` (line 15), agronomic-only context (line 47), the response fields (lines 51 and 59 to
  63), the notice that is not the agent's (line 65), the image rules (lines 69 to 77), the turn
  rule (line 81), and the rules (lines 87 to 92).
- `02-System-Design-Document-SDD/04-flows/D7-ai-agent.md`: the rules (line 42), Ask Agro (line 48),
  and the open TBDs (line 53).
- `02-System-Design-Document-SDD/07-adr/ADR-009-ai-agent-llm.md`: RAG over the team library (line
  25), the `AgentClient` interface (line 42), sources from the chunks and not from the model (line
  45), no account data in the context (line 46), and the answer order in the prompt (line 47).
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-12-ai-agricultural-agent.md`:
  FR-AGT-03 for the answer structure (line 27) and FR-AGT-05 for uncertainty (line 41).
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 54: `AGENT_UNAVAILABLE`, the one
  error this component produces.
- `02-System-Design-Document-SDD/02-data/data-dictionary.md` line 202: `sources` and `confidence`
  are stored on `chat_messages` as written by the Backend, so the shapes must agree.

## What you hand to the other tracks

- To this track: the prompt, which `answer-quality-and-evaluation.md` measures.
- To the Backend: what a `sources` entry contains, so `chat_messages.sources` stores it as sent.
- To the owner: the questions the library cannot answer: his library backlog.

## Done means

- [ ] The query is defined for a plain question and for a turn with a detection attached.
- [ ] The k and the cutoff are numbers, and the cutoff has a stated way of being measured.
- [ ] The prompt orders the answer as FR-AGT-03 requires, including when a section has no chunk.
- [ ] Every `sources` entry points to a chunk that was actually used, with page or section.
- [ ] The refusal wording exists, and it does not assert a diagnosis (FR-AGT-05).
- [ ] The attachment path matches I5: one image, 1024 px long edge, sent on its turn.

## Watch out

- The notice is the Backend's, not the agent's (I5 line 65). The agent returning one has it ignored.
- `confidence` and `sources` are optional, "if supported" (I5 lines 62 and 63). Never invent one.
- No account data reaches the prompt: no email, no name, no user id (D7 line 45, I5 line 47).
- `03-Module-Technical-Specifications/01-RAG-System/ai-agent-architecture.md` describes a fine-tuned
  LLM; the decision is a hosted free model behind one interface (ADR-009 line 42).

## Open items, do not invent an answer

- The provider and the model (ADR-009 line 65).
- The number of history messages N (I5 line 102), and whether the image is re-sent every turn
  (I5 line 83).
