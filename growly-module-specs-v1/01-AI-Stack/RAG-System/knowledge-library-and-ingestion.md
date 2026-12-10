# Knowledge library and ingestion

> Brief for the RAG System track. Written 2026-12-10 against commit `7c04ae1`. Owner: Mostafa, with Omnia.
> Decision: ADR-009 (accepted 2026-12-08). Contract: I5.

## What this file is for

The agent can only be as good as what it reads. This file designs the library behind it: which
documents go in, how they are split, which embedding model turns them into vectors on a CPU with no
budget, where the vectors live, and how the library is refreshed when a document is corrected.

## Questions it must answer

1. Which documents are in the library, who collects them, and what makes one acceptable: language,
   license, publication date, agronomic authority?
2. How is a PDF cleaned and split into chunks: chunk size, overlap, and the metadata each chunk
   carries (document title, page, section)?
3. Which embedding model runs on CPU for free, what is its dimension, and how long does a full
   ingest take?
4. Where do the vectors live and in what schema, given ADR-009 puts them in Postgres and needs
   no pgvector at this size?
5. How does a new or corrected document enter the library, and how is an outdated chunk removed?
6. What happens to every chunk when the embedding model changes?

## Required sections

1. `## The library`: sources, ownership, acceptance rules, and what is refused.
2. `## Cleaning and chunking`: the split rule, the overlap, and the metadata per chunk.
3. `## Embeddings`: model, dimension, CPU time, and the English/Arabic question.
4. `## Storage`: the table, its columns, and the similarity query.
5. `## Refresh`: add, correct, delete, and re-embed.
6. `## Size and failure`: what breaks first at ten times the current library.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/07-adr/ADR-009-ai-agent-llm.md`: option A and its RAG paragraph
  (line 25), decision 2 (line 43: chunks, embeddings, vectors in Postgres, Python similarity is
  enough), decision 4 (line 45: sources come from the retrieved chunks), and the TBDs (line 65:
  the embedding model, the library size, the chunk size).
- `02-System-Design-Document-SDD/01-integration/contracts/I5-ai-agent.md`: the context block the
  Backend sends (line 15), the rule that context is agronomic only (line 47), and the TBD that
  names the RAG approach as open (line 102).
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` line 44: one container on a free
  plan, which is why a separate vector service is not available.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-12-ai-agricultural-agent.md`:
  FR-AGT-01 (line 16) and FR-AGT-03 (line 27), the questions the library has to be able to answer.
- `02-System-Design-Document-SDD/02-data/data-dictionary.md` line 202: `sources` is `jsonb` on
  `chat_messages`, and your chunks are what fills it.

## What you hand to the other tracks

- To this track: the chunk shape and metadata, which `retrieval-and-grounding.md` turns into a
  `sources` entry. Nothing here is queried by the Backend; ingestion runs offline.
- To the owner: the library's size and coverage, which decides whether the agent can answer a
  question at all.

## Done means

- [ ] The library's contents and acceptance rule are written, with who owns collection.
- [ ] Chunk size, overlap and metadata are numbers, not "small".
- [ ] The embedding model is named, and it runs on CPU inside the free tier.
- [ ] The storage schema and the similarity query are written, and they need no extension.
- [ ] A refresh path exists for a corrected document, including removing the old chunks.
- [ ] The file says what happens when the embedding model is replaced.

## Watch out

- `03-Module-Technical-Specifications/01-RAG-System/knowledge-base-design.md` claims 12,000 papers
  in ChromaDB with BGE-M3 and hybrid BM25. No decision supports that, and the library is still
  being collected (SCRUM-7, ADR-009 line 61).
- Do not add a vector database service. ADR-009 line 43 says similarity in Python is enough at this
  size, and `deployment.md` line 44 gives one container.
- Farm data is not library data. Detections, readings and history arrive in the request context
  (I5 line 47), not from retrieval.

## Open items, do not invent an answer

- The embedding model, the library size and the chunk size (ADR-009 line 65).
- Whether the library carries Arabic documents. The chat answers in both languages (I5), and no
  document says what language the sources are in, or who reviews a document before it enters.
