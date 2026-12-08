# ADR-009: AI Agent — LLM and Retrieval

Status: Accepted     Date: 2026-12-02 (updated 2026-12-08)     Owner: AI     Version: 0.2
PRD refs: FR-AGT-01..05, NFR-SAFE-01/02, NFR-USE-01

> This is a proposal, not a decision. The team is the one who approves it. The AI track (Mostafa and Omnia) is the one who picks the provider in the end.

> **Decision 2026-12-08:** Mostafa, the owner, accepted this ADR on 2026-12-08, so the status is **Accepted**. The "proposal, not a decision" note above is superseded; the provider, the model and the library choices listed under TBDs are still open.

## Context

The PRD asks for a conversational agricultural advisor (FR-AGT-01..05) that answers questions about leaf diseases and pests, and orders its answer: symptoms → causes → impact → prevention and treatment. The Agent returns `reply`, `confidence`, and `sources`; the Backend attaches the language-specific notice; the App-facing response carries the disclaimer. The PRD **does not say** which LLM or which retrieval method, and the SDD used to say "there is no ADR for the Agent", which breaks the document's own rule: no technology in the SDD without an ADR.

Two real constraints:

1. **Zero budget.** Mostafa set it (2026-12-02): everything in the project stays free, with no paid service and no paid library.
2. **No GPU in the deployment.** The shape in `06-cross-cutting/deployment.md` is one container on a free plan. A model that needs a GPU does not fit in it.

The contract (I5) is fixed and does not change with this decision: the Backend sends a question plus farm context to the Agent; the Agent returns reply, confidence and sources; the Backend attaches the language-specific disclaimer to the App response.

## The options

### A. Hosted LLM on a free plan with local RAG

- The AI Agent runs as a module inside the Backend (or a small service next to it) and talks to an LLM provider over HTTP with an API key in an environment variable. Some providers have free plans with daily or per-minute limits (for example Groq, Google AI Studio, or the free models on OpenRouter). The limits change, so they must be confirmed at implementation time.
- Retrieval (RAG) from the knowledge library the team is already collecting (PDFs on plant species and diseases, SCRUM-7 work): split into small chunks, turn them into embeddings with an open model that runs on CPU (`sentence-transformers`), and store the vectors in Postgres.
- **Gives:** good answer quality with no budget, nothing to install on anyone's machine, and a demo that runs from anywhere.
- **Costs:** a dependency on an external service and its limits. If the limit runs out or the provider goes down, the Agent returns `503 AGENT_UNAVAILABLE` (the path already exists in I5). It also depends on internet during the demo.

### B. An open model running locally (Ollama / vLLM)

- A small open model (7B, say) on a laptop with enough RAM, and the Backend talks to it over the local network.
- **Gives:** completely free, works offline, no limits and no data leaving the project.
- **Costs:** it will not run on a free hosting plan (RAM and CPU), so it will not be running in the real deployment. Answer quality is lower, and response speed on CPU is slow in the demo. Also, anyone on the team who wants to try it has to download the model (GBs).

### C. A paid API (OpenAI / Anthropic / others)

- The best quality and stability.
- **Rejected** by the budget constraint (2026-12-02). If the team finds funding later, that changes with a new ADR.

## Proposed decision (the recommendation)

1. **A for the demo and the deployment, and B as a local fallback.** Both behind one interface (`AgentClient` with one method: `answer(question, context) -> reply, confidence, sources`), so switching provider is a settings change, not a code change.
2. **RAG over the team's own library** (the plant and disease PDFs). Chunking and embeddings are in the AI track, and the vectors are in Postgres. If the library is small (thousands of chunks, not millions), computing similarity in Python is enough and does not need an extension like pgvector on the free Postgres.
3. **The notice is the Backend's, not the LLM's.** The Agent does not return a disclaimer at all (I5 rule 1, revised 2026-12-03). The Backend attaches `DISCLAIMER_TEXT[lang]` to every reply and every detection read, in the request language, and stores nothing. Meaning the Agent may forget, and the system will not.
4. **The `sources` come from the retrieved chunks** (file title plus page or section), so NFR-SAFE-02 has something real to show, not sources invented by the model.
5. **No account data in the context** (D7 rule 2): agricultural context only, meaning conversation history, the latest diagnoses and the latest readings.
6. **The prompt orders the answer** in the shape FR-AGT-03 asks for (symptoms, causes, impact, prevention and treatment) and returns `confidence` only if the model actually supports it, not a number made up.

## Consequences

**Positive**

- No budget and no GPU.
- The contract (I5) is not affected by the provider choice, so Flutter and the Backend are not waiting on the AI decision.
- The team's knowledge library became part of the system instead of a PDF sitting open in a folder.

**Negative, and accepted**

- Free plan limits change, and the demo can break if the limit runs out. Mitigation: the local fallback (B) plus `503 AGENT_UNAVAILABLE` as a defined path.
- Answer quality will not match a paid API. Acceptable for a graduation project, and it is measured by RAG quality more than by the model itself.
- The library has to be collected and cleaned before RAG is useful, and that is SCRUM-7 work that is still running.

## TBDs this opens

The exact provider, the model, the embeddings model, the library size, the chunking method (chunk size), and the number of messages N sent as history.

## Related ADRs

ADR-001 (the Backend hosting the Agent), ADR-003 (the AI Service next to it), ADR-005 (FastAPI).
