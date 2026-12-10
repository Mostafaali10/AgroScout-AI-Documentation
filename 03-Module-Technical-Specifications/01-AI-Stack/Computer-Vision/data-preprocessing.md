# Data Preprocessing & Augmentation Pipeline

## What you do in this file

**Owner:** Omnia · **Track:** AI-Stack (Computer Vision) · **Sprint 1**

**You do:**
- This folder is reference only. The pipeline is designed in `growly-module-specs-v1/01-AI-Stack/Computer-Vision/training-pipeline.md` (question 3, what is pinned) and the image limits in `growly-module-specs-v1/01-AI-Stack/Computer-Vision/dataset-and-taxonomy.md` (question 4).
- Turn the augmentation list below into the pinned-settings list the pack file asks for, one line per setting with its value.
- Treat the 640x640 resize as a proposal: `01-.../contracts/I1-image-ingestion.md` line 12 leaves the accepted formats and the maximum size TBD, so the App cannot enforce this number yet.
- Add nothing that needs paid compute. `ADR-009` sets a zero budget and the training runs on hardware the team already has.

**Read first:**
- `growly-module-specs-v1/01-AI-Stack/Computer-Vision/training-pipeline.md` and `growly-module-specs-v1/01-AI-Stack/Computer-Vision/dataset-and-taxonomy.md`.
- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md` line 12.
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 31: `413` and `415`.
- `02-System-Design-Document-SDD/07-adr/ADR-009-ai-agent-llm.md`.

**Done when:**
- Every augmentation and resize here appears in the pack file's pinned list, or is marked TBD.
- No image limit here is written as a rule the App must apply.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Image normalization, color space transforms, and albumentations augmentations.

## Pipeline Stages

- Resizing to 640x640 with letterboxing to preserve aspect ratio.
- Albumentations: Random sun flare, shadows, motion blur, CLAHE (Contrast Limited Adaptive Histogram Equalization).
- AutoAugment policy optimized for foliar disease texture retention.
