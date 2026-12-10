# Model Deployment & Continuous Learning (MLOps)

## What you do in this file

**Owner:** Mostafa · **Track:** AI-Stack (Computer Vision) · **Sprint 1**

**You do:**
- This folder is reference only. The deployment path is designed in `growly-module-specs-v1/01-AI-Stack/Computer-Vision/deployment-and-versioning.md`.
- Mark MLflow, DVC and Evidently drift monitoring as out of v1. The pack file has to say plainly what is not automated, and nothing is.
- Answer the four questions there instead: how the model file enters the container, when it loads, the path variable, and how a version is rolled back (`deployment.md` lines 52, 58, 62).
- Keep the versioning rule: a model change touches only `model_version` (`I4` line 45).

**Read first:**
- `growly-module-specs-v1/01-AI-Stack/Computer-Vision/deployment-and-versioning.md`.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` lines 44, 52, 58, 62, 66, 75.
- `02-System-Design-Document-SDD/07-adr/ADR-003-ai-inference.md` and `ADR-009-ai-agent-llm.md`.

**Done when:**
- No pipeline here is presented as existing.
- The rollback rule is written down in the pack file.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Automated CI/CD for models, drift detection, and shadow deployments.

## MLOps Pipeline

MLflow for experiment tracking, DVC for dataset versioning, Evidently AI for monitoring prediction drift on incoming field photos.
