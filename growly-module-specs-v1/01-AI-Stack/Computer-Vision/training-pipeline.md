# Training pipeline

> Brief for the Computer Vision track. Written 2026-12-10 against commit `7c04ae1`. Owner: Omnia.
> Depends on `dataset-and-taxonomy.md`: the class list and the split come from there.

## What this file is for

A training run that someone else can repeat and get the same model from. The project has two AI
engineers, a fixed deadline, and no budget, so the pipeline has to run on hardware they already
have and produce a versioned artifact the Backend can serve.

## Questions it must answer

1. What does one training run consist of, step by step, from the frozen dataset to a file that can
   be served?
2. Where does it run, and how long does one run take there? Say the machine and the time honestly;
   the zero-budget rule (ADR-009) rules out paid GPU time.
3. What is pinned so two runs give the same result: seed, split file, library versions,
   augmentation settings, image size, epochs, and the config file itself?
4. What is the artifact: name, format, where it is stored, and how `model_version` is derived from it.
5. What does a second engineer need in order to rerun it, in one command?

## Required sections

1. `## Run steps`: numbered, from a clean machine to the artifact.
2. `## Configuration`: every value that changes a run, in one table, with its default.
3. `## Where it runs`: the machine, the expected duration, and the cost (zero).
4. `## Artifact and version`: the naming rule and where the file lives.
5. `## Reproducibility check`: how you prove two runs match.
6. `## Handover to serving`: what `deployment-and-versioning.md` needs from this file.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/07-adr/ADR-003-ai-inference.md`: the model stays open behind the
  contract, which is why the artifact and the version are the only things the rest of the system sees.
- `02-System-Design-Document-SDD/07-adr/ADR-009-ai-agent-llm.md`: the zero-budget constraint and
  the "no GPU in the deployment" note; both bound where training can happen.
- `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md` line 21: the
  response carries `model_version`, so the training artifact has to produce it.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` line 44: one container, and line
  52 lists the model files path among the environment variables.
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/disease-detection.md`:
  CAP-AI-01 to CAP-AI-05, especially the accuracy expectations, if any are stated.

## What you hand to the other tracks

- To Backend: the artifact format, its size, and how it is loaded at container start.
- To Backend: the `model_version` string format, so the value in the API can be traced back to a run.
- To the evaluation file: the exact config used, so the numbers reported belong to a named run.

## Done means

- [ ] A clean machine can reproduce the run from the written steps, with no undocumented step.
- [ ] Every value that changes the output is in the configuration table.
- [ ] The artifact has a name, a location and a size, and `model_version` is derived from it by a
      rule, not by hand.
- [ ] The duration and the hardware are stated as measured, not estimated.
- [ ] Nothing in the file depends on a paid service or a GPU that the deployment does not have.

## Watch out

- `03-Module-Technical-Specifications/02-Computer-Vision/model-training.md` is a 13-line stub naming a
  training setup that was never run. It is a topic, not a design.
- `03-Module-Technical-Specifications/02-Computer-Vision/model-deployment.md` describes continuous
  training and MLOps. v1 has one container and a hand-made artifact; anything more needs an ADR.
- Do not invent a dataset size, an epoch count or an accuracy target. Those come from
  `dataset-and-taxonomy.md` and from the owner.

## Open items, do not invent an answer

- OQ-04: the model itself, and therefore the training recipe.
- Where training runs, given the zero-budget rule (ADR-009).
- Whether the accuracy expectations in the PRD are a target or a wish (no number is agreed).
