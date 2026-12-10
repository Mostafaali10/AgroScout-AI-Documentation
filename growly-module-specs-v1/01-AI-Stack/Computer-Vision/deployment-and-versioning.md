# Deployment and versioning

> Brief for the Computer Vision track. Written 2026-12-10 against commit `7c04ae1`. Owner: Mostafa.
> Depends on `training-pipeline.md` for the artifact and `ai-service-architecture.md` for the runtime.

## What this file is for

The model has to reach the container that serves it, be loadable on a machine with no GPU, and be
replaceable without the Backend or the App noticing. This file covers that path: packaging, loading,
versioning, rollback, and the environment variables the deployment already names.

## Questions it must answer

1. How does the model file get into the container, and how big is the image afterwards?
2. When is the model loaded: at start, lazily on the first request, or per request? What does the
   first request after a restart cost?
3. What is the environment variable for the model path, and what happens when it is missing or the
   file is corrupt?
4. How does a new model version get deployed, and how is the old one restored if it behaves badly?
5. What does the Backend see during a model swap, and what does the user see?
6. What is not automated in v1, stated plainly, so nobody plans around a pipeline that does not exist?

## Required sections

1. `## Packaging`: the image, the model file, the size, and the build step.
2. `## Loading`: when, how long, and the failure path.
3. `## Configuration`: the environment variables this component reads, with defaults.
4. `## Versioning and rollback`: how a version is published, recorded, and reverted.
5. `## Restarts`: what happens to an in-flight detection when the container restarts.
6. `## Not automated in v1`: the honest list.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md`: the shape (44), configuration and
  environment variables (52), the worker and restarts (58), the health check (62), the risks (66),
  the open TBDs (75).
- `02-System-Design-Document-SDD/07-adr/ADR-003-ai-inference.md`: one container, model behind the
  contract, a model change touches only `model_version`.
- `02-System-Design-Document-SDD/07-adr/ADR-009-ai-agent-llm.md`: the no-GPU and zero-budget
  constraints that bound this file as well.
- `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md` line 45: changing
  the model does not change the contract.
- `02-System-Design-Document-SDD/01-integration/contracts/I2-results-delivery.md` line 32: the
  `model_version` field the App can see in a completed detection.

## What you hand to the other tracks

- To Backend: the environment variable names and the startup behaviour, because the Backend and the
  service share one process and one container.
- To Backend: what a restart does to a `processing` record, which `deployment.md` line 58 already
  answers and this file must match.
- To the owner: the one-line answer to "what do we do if the new model is worse".

## Done means

- [ ] The image size and the model size are stated as measured.
- [ ] The loading strategy is chosen, and the first-request cost is stated.
- [ ] Every environment variable is listed with its default and its failure behaviour.
- [ ] Rollback is a named procedure, not "redeploy the old commit".
- [ ] The restart behaviour matches `deployment.md` line 58 exactly.
- [ ] The "not automated in v1" list exists and is short.

## Watch out

- `03-Module-Technical-Specifications/02-Computer-Vision/model-deployment.md` describes continuous
  training and a full MLOps loop. There is no such pipeline and no budget for one.
- Do not introduce a model registry, a feature store or a second container. Each needs an ADR and a
  free tier that covers it.
- The Object Store holds images, not models (ADR-007: Firebase Storage is not used).

## Open items, do not invent an answer

- CPU or GPU hosting for inference (CAP-AI-05, `deployment.md` line 75).
- The hosting provider: Render or Railway, not yet chosen (ADR-001, `deployment.md` line 44).
- The maximum model size the free tier allows, which nobody has measured yet.
