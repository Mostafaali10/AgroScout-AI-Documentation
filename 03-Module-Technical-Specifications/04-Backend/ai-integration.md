# Backend AI Integration & Triton Client

## What you do in this file

**Owner:** Nour · **Track:** Backend · **Sprint 1**

**You do:**
- This folder is reference only. The Backend's side of inference is designed in `growly-module-specs-v1/03-Backend/detection-pipeline-and-worker.md`, and the agent call in `growly-module-specs-v1/03-Backend/ai-agent-proxy.md`.
- Mark the Triton gRPC client out: `ADR-003` puts the model in the same container behind `I4`, so there is no inference server to call.
- Carry the error mapping into the pack file: each AI error code becomes a `failure_code` on the detection, and the user sees it through `I2`, not as an HTTP error (`errors.md` line 72).
- Keep the health check and fallback idea as a question only, and let the pack file decide what the worker does when the model fails to load.

**Read first:**
- `growly-module-specs-v1/03-Backend/detection-pipeline-and-worker.md` and `growly-module-specs-v1/03-Backend/ai-agent-proxy.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-003-ai-inference.md` and `01-integration/contracts/I4-ai-inference.md`.
- `02-System-Design-Document-SDD/04-flows/D4-image-to-result.md` lines 48, 57, 66.
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 72.

**Done when:**
- No external inference server is named as part of the design.
- The error mapping table exists in the pack file.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

gRPC integration between FastAPI backend and Triton Inference Server.

## Inference Client

Asynchronous gRPC client connecting to Triton server with health-check fallback to local ONNX runtime.
