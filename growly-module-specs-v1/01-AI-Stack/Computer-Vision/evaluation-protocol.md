# Evaluation protocol

> Brief for the Computer Vision track. Written 2026-12-10 against commit `7c04ae1`. Owner: Omnia, with Mostafa.
> This file decides how a model is judged before it is allowed into the product.

## What this file is for

The project has never measured anything, and the old stubs carry numbers that were never produced.
This file fixes what is measured, on which data, with which metric, and what result would stop a
model from shipping. It is also the file a reviewer reads to decide whether an accuracy claim is
believable.

## Questions it must answer

1. Which metrics, and why those: detection metrics per class, not one global number.
2. On which data: the held-out split from `dataset-and-taxonomy.md`, and never on the training data.
3. What is the acceptance bar for v1, who agrees it, and what happens if the model misses it?
4. How is a confidence score calibrated enough to be shown to a user as a percentage, if it is
   shown at all?
5. What are the known failure modes, stated plainly: which crops, which lighting, which angles.
6. What does the report look like, so two runs can be compared side by side?

## Required sections

1. `## Metrics`: each metric, its definition, and the code path that computes it.
2. `## The evaluation set`: how it was built, its size, and the proof it never entered training.
3. `## Acceptance bar`: the number to beat, agreed with the owner, or explicitly "not yet agreed".
4. `## Per-class results`: the table that has to be filled for every run.
5. `## Failure modes`: what the model does badly, written for the Backend and Flutter teams.
6. `## Report format`: the file that gets attached to a Jira task when a model is proposed.

## Read first (paths at 7c04ae1)

- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/disease-detection.md`:
  the capability statements and whatever accuracy language the PRD uses.
- `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md` line 21: the
  response fields, including `confidence` and `predictions` sorted by confidence.
- `02-System-Design-Document-SDD/01-integration/contracts/I2-results-delivery.md` line 32: the
  detection detail the App shows, where a confidence becomes a visible number.
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` line 49: how a result and its
  confidence are presented on the detection screen.
- `02-System-Design-Document-SDD/08-traceability/matrix.md` line 159: F12, the traceability rows
  that this evaluation is evidence for.

## What you hand to the other tracks

- To Flutter: what a confidence value means, and whether it may be shown as a percentage.
- To Backend: which `failure_code` a low-confidence or empty result should produce, if any. If the
  answer is "none, an empty prediction is a valid result", say so, because it changes the UI state.
- To the owner: one page that says whether this model is good enough for the demo.

## Done means

- [ ] Every metric has a definition and the code that computes it.
- [ ] The evaluation set is proven separate from the training set, with the split file named.
- [ ] The acceptance bar is either agreed with the owner or written as an open item with an owner.
- [ ] The per-class table is filled for the current run, including the classes that do badly.
- [ ] The failure modes are written in plain language a non-AI teammate can use.

## Watch out

- `03-Module-Technical-Specifications/02-Computer-Vision/model-evaluation.md` states mAP@0.5:0.95 of
  88.4%, top-1 precision of 96.2% and a false-positive rate under 2.1%. No run ever produced those
  numbers. They must not appear in any document the team shares.
- Do not present a single accuracy number as the result. The PRD asks for detection, so per-class
  behaviour is the honest measure.
- Do not tune on the test set and report the tuned number as the result.

## Open items, do not invent an answer

- OQ-04: with no fixed class list, there is no fixed metric set either.
- Whether an accuracy target is a PRD requirement or a wish.
- Whether "no finding" counts as a correct answer for a healthy leaf (I2 line 81).
