# Dataset Specification & Schema

## What you do in this file

**Owner:** Omnia · **Track:** AI-Stack (Computer Vision) · **Sprint 1**

**You do:**
- This folder is reference only. The dataset design is written in `growly-module-specs-v1/01-AI-Stack/Computer-Vision/dataset-and-taxonomy.md`, and this file is its raw material.
- Build the source table that pack file asks for: dataset name, licence, images you actually hold, and who collected it. Keep free and redistributable sources only (`ADR-009`).
- Check the PlantVillage count (54,306 images) against the source you downloaded before repeating it.
- Mark the 25,000 in-field images as unverified until someone can point at the files from SCRUM-7.
- Carry the annotation question (boxes, masks, or classification only) into the pack file as an `OQ-04` question.

**Read first:**
- `growly-module-specs-v1/01-AI-Stack/Computer-Vision/dataset-and-taxonomy.md`.
- `01-Product-Requirements-Document-PRD/02-Scope/open-questions.md` line 34: `OQ-04`.
- `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md` line 21 and `I2-results-delivery.md` line 32.
- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md` line 12.

**Done when:**
- Every dataset line here has a licence and a count you can verify, or is marked TBD.
- The split rule is written as an open question in the pack file, not as a decision here.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Structure, annotations, and sourcing for training and validation datasets.

## Data Sources

- PlantVillage dataset baseline (54,306 images across 14 crops and 26 diseases).
- In-field proprietary dataset: 25,000 field-captured images under variable sunlight, dust, and shadow conditions.
- Annotation format: YOLO format bounding boxes and COCO segmentation masks.
