# Inference contract (I4)

> Brief for the Computer Vision track. Written 2026-12-10 against commit `7c04ae1`. Owner: Mostafa.
> The contract itself is `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md`
> and it is owned by AI. This file is the design behind it.

## What this file is for

I4 is short and deliberately thin: one image in, a label, a confidence and a box out, with three
error codes. This file turns that shape into something implementable: the exact JSON, the
guarantees on each field, what the Backend may assume, and what it must do when a call fails.

## Questions it must answer

1. The exact request and response body, field by field, with types and nullability.
2. What the box coordinates mean: the scale, the origin, and what a null box means.
3. What `predictions` being empty means, and what `predictions` being long means (is there a cap?).
4. The three error codes, the condition that produces each, and the HTTP or exception form it takes.
5. The timeout and what the caller does when it fires.
6. What `model_version` looks like, and whether two different versions may run at once.

## Required sections

1. `## Request`: fields, types, required or not, with a JSON example.
2. `## Response`: the same, with the success example and the empty-result example.
3. `## Errors`: a table of code, condition, and the Backend's resulting `failure_code`.
4. `## Guarantees`: ordering of `predictions`, normalization of `bbox`, the meaning of `null`.
5. `## Timing`: the timeout, and whether calls may be retried, and with what.
6. `## Versioning`: the `model_version` format and the rule for changing it.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md`: the whole file, 53
  lines. Purpose (6), Shape (10), Request (14), Response success (21), Response error (37),
  Rules (45), TBDs (51).
- `02-System-Design-Document-SDD/01-integration/integration-table.md` line 17: the I4 row, with
  owner, status and the PRD refs.
- `02-System-Design-Document-SDD/04-flows/D4-image-to-result.md` line 48: where the call sits
  between upload and result, and line 57 for the failures it must survive.
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 72: the AI errors inside a
  detection, which is how a failure reaches the user.
- `02-System-Design-Document-SDD/02-data/data-dictionary.md` line 120: the `detections` table, and
  which fields the response fills.
- `02-System-Design-Document-SDD/03-api/openapi.yaml` line 952: `GET /detections/{detection_id}`,
  the shape the Backend returns to the App after this contract runs.

## What you hand to the other tracks

- To Backend: the response fields that map to `detections.disease_label`, `confidence`,
  `predictions` and `model_version`, and the mapping from each error code to `failure_code`.
- To Backend: the timeout, so the worker can decide how long a record may sit in `processing`.
- To Flutter, through Backend: whether an empty `predictions` array reaches the screen as a valid
  result or as a failure. This changes what the App shows.

## Done means

- [ ] The request and response examples validate against the fields table.
- [ ] Every field has a type, and every nullable field says when it is null.
- [ ] `bbox` has a stated scale and origin, and the null case is defined.
- [ ] Each error code has a trigger and a stated Backend consequence.
- [ ] The timeout has a number, or an explicit open item with an owner.
- [ ] `model_version` has a format and a rule for when it changes.

## Watch out

- `03-Module-Technical-Specifications/04-Backend/ai-integration.md` describes a Triton client.
  That is not the decision: ADR-003 puts the model in the same container behind this contract.
- Do not add fields to the response for the UI's convenience. The App reads `disease_label`,
  `confidence` and the disclaimer through I2, not through I4.
- Do not turn `label` into an enum. The contract keeps it an open string on purpose, so a model
  change does not break the API.

## Open items, do not invent an answer

- The internal protocol: a function call or an internal `POST /infer` (I4 line 10).
- The timeout (I4 line 51).
- CPU or GPU, and where the service is hosted (CAP-AI-05, and `deployment.md` line 66).
- OQ-04 for the label strings themselves.
