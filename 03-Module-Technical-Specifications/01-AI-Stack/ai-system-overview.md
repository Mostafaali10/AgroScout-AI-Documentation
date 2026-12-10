# AI System Architecture Overview

## What you do in this file

**Owner:** Mostafa · **Track:** AI-Stack (shared, Computer Vision and RAG) · **Sprint 1**

**You do:**
- This folder is reference only. Read `growly-module-specs-v1/README.md` first: the design is written in the pack, not here.
- Split this page into two pointers: the vision half is designed in `growly-module-specs-v1/01-AI-Stack/Computer-Vision/ai-service-architecture.md`, the agent half in `growly-module-specs-v1/01-AI-Stack/RAG-System/agent-service.md`.
- Mark the ConvNeXt-Base cloud ensemble line as a proposal that the deployment rules out: one container and no GPU in `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` line 44, and a zero budget in `ADR-009`.
- Keep the three blocks (vision, fusion, LLM agent) as the coverage checklist you tick against the ten AI pack files.
- Send the fusion item to `Computer-Vision/sensor-fusion.md` in this folder: it is deferred under `TBD-RISK-01`.

**Read first:**
- `growly-module-specs-v1/README.md`: "Who delivers what to whom" and "Assumptions in the old stubs that contradict settled decisions".
- `02-System-Design-Document-SDD/00-overview/overview.md` line 57: the containers.
- `02-System-Design-Document-SDD/07-adr/ADR-003-ai-inference.md`: one container, the model behind the contract.
- `02-System-Design-Document-SDD/07-adr/ADR-009-ai-agent-llm.md`: zero budget and no GPU.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` line 44.

**Done when:**
- Every section on this page names the pack file that owns it.
- No line here claims a GPU, a second service or a vector database.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Architectural overview of vision models, sensor fusion networks, and LLM agronomic agents.

## AI Vision Pipeline

Dual-tier vision architecture utilizing lightweight YOLOv8n / YOLOv11n for real-time mobile/edge detection, and high-capacity ConvNeXt-Base ensembles on cloud GPU clusters for secondary verification.

## Multimodal RAG Agent

Agronomic diagnostic assistant powered by fine-tuned open-source LLMs coupled with vector embeddings of plant pathology manuals.
