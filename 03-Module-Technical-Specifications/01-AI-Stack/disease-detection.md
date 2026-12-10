# Crop Disease Detection Model Specification

## What you do in this file

**Owner:** Omnia · **Track:** AI-Stack (Computer Vision) · **Sprint 1**

**You do:**
- This folder is reference only. The model and the class list are designed in `growly-module-specs-v1/01-AI-Stack/Computer-Vision/dataset-and-taxonomy.md`, and the training recipe in `growly-module-specs-v1/01-AI-Stack/Computer-Vision/training-pipeline.md`.
- Keep the 2026-12-08 note already at the top. The YOLOv11 topology and the 38 categories below stay a proposal under `OQ-04`.
- Turn the 38 categories into the class-list questions the pack file must answer (crop, pathogen, code name, Arabic and English name). Do not pick a class here.
- Check every number below against `01-Product-Requirements-Document-PRD/02-Scope/open-questions.md` line 34, and mark any number with no source as a proposal.
- If you think the model is settled, stop: `ADR-003` keeps it open inside a fixed contract, and closing it is Mostafa's decision.

**Read first:**
- `growly-module-specs-v1/01-AI-Stack/Computer-Vision/dataset-and-taxonomy.md` and `growly-module-specs-v1/01-AI-Stack/Computer-Vision/training-pipeline.md`.
- `01-Product-Requirements-Document-PRD/02-Scope/open-questions.md` line 34: `OQ-04`.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/disease-detection.md`: CAP-AI-01 to CAP-AI-05.
- `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md` line 21: `label` is an open string, there is no enum.

**Done when:**
- No number here reads as a decision.
- The class list exists only as `OQ-04` questions in the pack file.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

> **Note 2026-12-08:** the model and the crop taxonomy are **not settled**. `OQ-04` in `01-Product-Requirements-Document-PRD/02-Scope/open-questions.md` keeps the architecture, the class list, the datasets, the accuracy targets and the GPU hosting open, and `ADR-003` (accepted 2026-12-08) keeps the model open inside it. The YOLOv11 topology and the 38 categories below are a proposal written before the SDD, not a decision. The lines are kept as written.

Deep learning model architecture, backbone selections, and detection heads.

## Model Topology

YOLOv11 object detection with decoupled classification and bounding-box regression heads. Supports 38 disease categories including Early/Late Blight, Powdery Mildew, Leaf Rust, and Bacterial Spot.
