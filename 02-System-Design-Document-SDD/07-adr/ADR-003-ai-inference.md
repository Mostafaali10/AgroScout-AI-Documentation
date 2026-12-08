# ADR-003: AI Inference
Status: Accepted     Date: 2026-12-01 (updated 2026-12-08)     Owner: AI     Version: 0.2
PRD refs: OQ-4, CAP-AI-01..05, FR-SYNC-05, FR-MON-04

> This is a proposal, not a decision. The team is what approves it.

> **Decision 2026-12-08:** Mostafa, the owner, accepted this ADR on 2026-12-08, so the status is **Accepted**. The "proposal, not a decision" note above is superseded by this acceptance; the model choice (OQ-4) is still open inside it.

## Context

The PRD confirms that inference runs on the Backend (CAP-AI-01), not on the phone. The final model (YOLOv8 is the candidate), the taxonomy, the datasets, the accuracy figures and the GPU location are all still TBD (CAP-AI-05, OQ-4). The team has two AI engineers comparing models. The Backend has to deal with something fixed whatever the model turns out to be.

## Options

**A. Server-side only, one endpoint with a fixed contract (image in, class plus bbox plus confidence out), with the model changing behind the contract**
- The Backend and Flutter are unaffected by a model change. The AI team compares freely.
- The contract (I4) has to be written before the model is finished.

**B. Decide the model first (YOLOv8) and build the contract around it**
- Faster at the start.
- If the model changes, the contract and the Backend may have to change. That also turns OQ-4 into an implicit decision.

**C. On-device inference on the phone**
- Against the PRD (CAP-AI-01, FR-SYNC-05). Rejected.

## The decision (accepted 2026-12-08)

**Option A.**

1. Inference runs on the server only. No model on the phone.
2. **One endpoint**: an image in, `label` plus `confidence` plus `bbox` out (`contracts/I4-ai-inference.md`). bbox may be null.
3. **The model is open**: YOLOv8 (the PRD candidate), YOLOv11, or another. The AI team compares them on **mAP** over the same validation split and decides. That decision is recorded in its own ADR after measurement. This ADR **does not choose** the model.
4. The Backend treats `label` as an open string and `model_version` as a string. There is no disease enum in the API (OQ-4).
5. **Hosting (v1 decision)**: the AI Service is a module in the same container (D13). If it is split out later it becomes an internal `POST /infer` with the same contract. CPU or GPU is still TBD.

## Consequences

**Positive**
- The contract is fixed, so Flutter and the Backend can work before the model is ready; the AI Service can be mocked.
- Changing the model changes only `model_version`.

**Negative, and accepted**
- Inference on CPU inside the container may be slow. Its time has to be measured with the chosen model before the hosting choice is closed.
- The model file lives in the container image or is downloaded at startup. Its size affects cold start.
- `bbox` being nullable means the UI has to handle a missing box (CAP-AI-03, "if supported").
- "Healthy" as a class, or "no finding" as empty predictions, is a taxonomy decision (OQ-4).

## Related ADRs

ADR-001 (the container), ADR-002 (the images coming in).
