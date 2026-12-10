# Explainable AI (XAI) & Saliency Maps

## What you do in this file

**Owner:** Omnia · **Track:** AI-Stack (Computer Vision) · **Sprint 1**

**You do:**
- No pack file carries this topic. Confirm that before writing: the PRD and the SDD have no requirement for saliency maps, and no agronomist reviews outputs.
- Keep Grad-CAM here as a proposal, and mark the "certified agronomist" line as wrong: nobody on this team reviews outputs.
- If explainability is wanted, it enters through the inference response and needs a PRD requirement first. Raise it with Mostafa as a change request.
- The nearest pack file is `growly-module-specs-v1/01-AI-Stack/Computer-Vision/evaluation-protocol.md`, which decides what a reviewer can actually check. Do not add a metric there without an agreed bar.

**Read first:**
- `growly-module-specs-v1/README.md`, the table of assumptions that contradict settled decisions.
- `growly-module-specs-v1/01-AI-Stack/Computer-Vision/evaluation-protocol.md`.
- `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md` lines 21 and 45: the response fields are fixed.

**Done when:**
- This file claims no requirement that does not exist.
- Any explainability ask is written as an open question with an owner.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Grad-CAM and attention map generation for agronomist verification.

## Interpretability

Grad-CAM heatmaps generated alongside predictions to highlight the specific leaf lesions driving classification, providing transparency to certified agronomists.
