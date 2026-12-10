# Model Training Pipeline & Hyperparameters

## What you do in this file

**Owner:** Omnia · **Track:** AI-Stack (Computer Vision) · **Sprint 1**

**You do:**
- This folder is reference only. The training run is designed in `growly-module-specs-v1/01-AI-Stack/Computer-Vision/training-pipeline.md`.
- Replace the 4x NVIDIA A100 line with the machine the team actually has, or mark the line "not available".
- Treat the optimizer, the batch size and the loss below as candidates. The pack file pins them and says how long one run takes on the real machine.
- Put the one-command rerun the pack file asks for on the pack file's list, not here.
- Keep `model_version` in view: the artifact is the only thing the rest of the system sees (`ADR-003`, `I4` line 21).

**Read first:**
- `growly-module-specs-v1/01-AI-Stack/Computer-Vision/training-pipeline.md`.
- `02-System-Design-Document-SDD/07-adr/ADR-009-ai-agent-llm.md` and `ADR-003-ai-inference.md`.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` lines 44 and 52.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/disease-detection.md`: CAP-AI-01 to CAP-AI-05.

**Done when:**
- No line here claims hardware the team does not have.
- The settings list matches the pack file's pinned list one for one.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Training environment, loss functions, learning rate schedules, and optimization.

## Training Setup

- Optimizer: AdamW with cosine annealing learning rate schedule.
- Batch size: 32 per GPU; trained on 4x NVIDIA A100 SXM4 80GB.
- Loss: Complete IoU (CIoU) loss for boxes, Focal Loss for class imbalance.
