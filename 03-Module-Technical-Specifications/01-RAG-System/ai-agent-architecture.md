# Agricultural AI Agent Architecture

## What you do in this file

**Owner:** Mostafa · **Track:** AI-Stack (RAG System) · **Sprint 1**

**You do:**
- This folder is reference only. The agent is designed in `growly-module-specs-v1/01-AI-Stack/RAG-System/agent-service.md`, and retrieval with citations in `growly-module-specs-v1/01-AI-Stack/RAG-System/retrieval-and-grounding.md`.
- Mark LangChain, LangGraph and ChromaDB as proposals that are out: `ADR-009` keeps the provider open and forbids a separate vector service.
- Carry the tool list below into the pack file as questions: which tools the PRD actually asks for (FR-AGT-01 to FR-AGT-05), and what each one reads.
- Keep the answer order (symptoms, causes, impact, prevention and treatment) as the one settled thing here: it comes from `FR-AGT-03`.

**Read first:**
- `growly-module-specs-v1/01-AI-Stack/RAG-System/agent-service.md` and `growly-module-specs-v1/01-AI-Stack/RAG-System/retrieval-and-grounding.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-009-ai-agent-llm.md`.
- `02-System-Design-Document-SDD/01-integration/contracts/I5-ai-agent.md` lines 7, 15, 51, 87.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/FR-12-ai-agricultural-agent.md`.

**Done when:**
- Every tool and library named here is traced to a PRD line or marked as an open decision.
- The answer order matches `FR-AGT-03`.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

LLM agent tool-use, RAG retrieval chain, and memory design.

## Architecture

LangChain/LangGraph agent equipped with custom tools: `query_sensor_history()`, `fetch_disease_info()`, `calculate_spray_dosage()`. Uses ChromaDB for vector retrieval.
