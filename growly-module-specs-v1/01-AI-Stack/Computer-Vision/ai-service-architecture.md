# AI Service architecture

> Brief for the Computer Vision track. Written 2026-12-10 against commit `7c04ae1`. Owner: Mostafa, with Omnia.
> This file is a design, not a summary. Design starts from the contracts, not from
> `03-Module-Technical-Specifications/02-Computer-Vision/`, which is pre-SDD reference material.

## What this file is for

One component, one job: an image goes in, a class, a confidence and a bounding box come out. This
file fixes the boundary of that component so the Backend can build against it and the model can be
replaced behind it without either side changing.

## Questions it must answer

1. What exactly does the AI Service own, and what does it explicitly not own (the queue, the
   detection row, the disclaimer, the chat, the storage of images)?
2. Where does it run? ADR-003 (accepted 2026-12-08) puts it in the same container and process as
   the Backend for v1. Say what that means for startup time, memory and the model file, and what
   would change if it were split into its own service later.
3. What is the call between the Backend worker and the service: a function call, or an internal
   HTTP call? I4 says the shape is identical either way. Pick one for v1 and say why.
4. What does `model_version` mean, who sets it, and where it appears in every response.
## Required sections

1. `## Responsibility and boundary`: a table of what it does and does not do.
2. `## Runtime`: process, container, memory, model loading, cold start, CPU only for v1.
3. `## Interface`: the I4 shape by reference, not by copy. Name the fields it owns.
4. `## Failure modes`: which error it returns for which condition, mapped to the three codes.
5. `## Versioning`: what a model change touches, and what it must never touch.
6. `## Not in this file`: point to `inference-contract.md` for I4 and
   `deployment-and-versioning.md` for packaging.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/07-adr/ADR-003-ai-inference.md`: the accepted decision and the
  two rejected options. Read the 2026-12-08 acceptance note at the top.
- `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md`: Purpose (line 6),
  Shape (line 10), Request (line 14), Response success (line 21), Response error (line 37),
  Rules (line 45), TBDs (line 51).
- `02-System-Design-Document-SDD/04-flows/D4-image-to-result.md`: steps (line 48) and failures
  (line 57), which is where this service sits in the real flow.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md`: the shape (line 44), the worker
  and restarts (line 58), the health check (line 62), the risks (line 66).
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/disease-detection.md`:
  CAP-AI-01 to CAP-AI-05, the capability statements this component exists to satisfy.
- `01-Product-Requirements-Document-PRD/02-Scope/open-questions.md` line 34: OQ-04, the one open
  question that sits inside this design.

## What you hand to the other tracks

- To Backend: the exact I4 request and response shape, the three error codes and what the Backend
  must write into `detections.status` and `failure_code` for each, and the timeout you need.
- To Backend: how long a call may take, so the worker's retry and the App's polling both hold.
- To Flutter, indirectly: nothing direct. The phone never calls this service.

## Done means

- [ ] The boundary table is filled, and every row that says "not here" names who owns it instead.
- [ ] The I4 fields are listed with the side that produces them, and no field is added or renamed.
- [ ] Each of `UNSUPPORTED_IMAGE`, `MODEL_ERROR`, `TIMEOUT` has a stated trigger and a stated result.
- [ ] The runtime section names the memory, the model size and the startup path, or says which of
      them is still unknown and why.
- [ ] `model_version` has a format and an owner.
- [ ] Every open point carries an OQ or TBD id from the documents.

## Watch out

- `03-Module-Technical-Specifications/ai-system-overview.md` describes a dual-tier
  vision pipeline with ConvNeXt-Base ensembles on cloud GPUs. There is no GPU in the deployment
  shape and the budget is zero. Do not carry that over.
- `03-Module-Technical-Specifications/02-Computer-Vision/inference-pipeline.md` and `model-deployment.md`
  talk about Triton and MLOps tooling. ADR-003 puts one model in one container behind one contract.
- Do not describe the Agent here. I5 and ADR-009 own it, and it is a separate file.

## Open items, do not invent an answer

- OQ-04: model, taxonomy, datasets, accuracy targets, GPU hosting.
- The timeout for one inference call (I4 TBDs, line 51).
- Whether the internal protocol is a function call or an internal `POST /infer` (I4 line 10).
