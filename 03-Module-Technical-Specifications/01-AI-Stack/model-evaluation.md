# Model Evaluation & Validation Protocol

## What you do in this file

**Owner:** Omnia · **Track:** AI-Stack (Computer Vision) · **Sprint 1**

**You do:**
- This folder is reference only. The protocol is written in `growly-module-specs-v1/01-AI-Stack/Computer-Vision/evaluation-protocol.md`.
- Mark the three numbers below (mAP@0.5:0.95 88.4%, top-1 96.2%, false positives under 2.1%) as unmeasured: no run produced them, and both READMEs name this file for that reason.
- Replace the single global number with the per-class metrics the pack file asks for, each on the held-out split.
- Leave the acceptance bar open. No PRD or SDD line sets an accuracy target, so it goes to the pack file's open items with Mostafa's name on it.

**Read first:**
- `growly-module-specs-v1/01-AI-Stack/Computer-Vision/evaluation-protocol.md`.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/disease-detection.md`.
- `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md` line 21 and `I2-results-delivery.md` line 32.
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` line 49.
- `02-System-Design-Document-SDD/08-traceability/matrix.md` line 159.

**Done when:**
- Every number here is labelled measured or unmeasured.
- No accuracy target is presented as agreed.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Validation benchmarks, confusion matrices, and precision-recall trade-offs.

## Evaluation Metrics

- Mean Average Precision (mAP@0.5:0.95): 88.4%
- Top-1 Classification Precision: 96.2%
- False positive rate on healthy leaves: < 2.1%
