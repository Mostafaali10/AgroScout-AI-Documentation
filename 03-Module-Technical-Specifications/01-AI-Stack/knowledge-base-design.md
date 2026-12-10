# Agronomic Knowledge Base Design

## What you do in this file

**Owner:** Mostafa · **Track:** AI-Stack (RAG System) · **Sprint 1**

**You do:**
- This folder is reference only. The library is designed in `growly-module-specs-v1/01-AI-Stack/RAG-System/knowledge-library-and-ingestion.md`.
- Mark four lines below as out: 12,000 curated papers, BGE-M3 embeddings, ChromaDB, and hybrid BM25. `ADR-009` puts chunks and vectors in Postgres, uses CPU embeddings, and needs no vector service.
- Write the ingestion questions the pack file asks for as questions here (chunk size, overlap, metadata per chunk, re-ingest), with no numbers.
- Leave the language question open: no document says whether the library carries Arabic documents, and the chat answers in both languages (`I5`).

**Read first:**
- `growly-module-specs-v1/01-AI-Stack/RAG-System/knowledge-library-and-ingestion.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-009-ai-agent-llm.md` lines 25, 43, 45, 65.
- `02-System-Design-Document-SDD/01-integration/contracts/I5-ai-agent.md` lines 15, 47, 102.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-12-ai-agricultural-agent.md` lines 16 and 27.

**Done when:**
- No vector service or embedding model is named as decided here.
- The library questions exist in the pack file, with no invented numbers.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Chunking, embedding models, and vector database schema.

## Knowledge Store

Over 12,000 curated agronomic papers and crop treatment manuals indexed via BGE-M3 embeddings in ChromaDB with hybrid BM25 + dense vector search.
