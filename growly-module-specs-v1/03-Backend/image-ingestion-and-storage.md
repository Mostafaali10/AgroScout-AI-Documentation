# Image ingestion and storage

> Brief for the Backend track. Written 2026-12-10 against commit `7c04ae1`. Owner: Nour.
> Contract: I1. Requirements: FR-CAM-01 to FR-CAM-03, FR-SYNC-04, NFR-REL-02. Flow: D4.

## What this file is for

The upload endpoint is the only write path that can lose a user's work. This file designs it: the
idempotency rule, where the bytes go, how the record is created before inference runs, and what
happens on a retry after a failure.

## Questions it must answer

1. How does the endpoint answer `202` before inference runs, and what row exists at that moment?
2. How is `client_uuid` used to make a retry safe, and what happens on a conflict with a different
   field?
3. Where is the image stored, under what key, and what happens if the Object Store write fails after
   the row is created?
4. What validation happens before the bytes are accepted: format, size, decodability?
5. How is the image served back to the App, and how is access controlled?
6. What happens to the image when the detection is deleted, or when a record is retried?

## Required sections

1. `## Request handling`: the order of validation, from token to bytes.
2. `## Idempotency`: the unique index, the two success codes, and the conflict case.
3. `## Storage`: the key scheme, the bucket, and the failure path.
4. `## Serving the image`: the endpoint, the authorisation check, and caching.
5. `## Lifecycle`: retention, deletion, and what a retry reuses.
6. `## Limits`: the format and size rules, and where they come from.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md`: request (12),
  success (25), errors (47), rules (63), TBDs (69).
- `02-System-Design-Document-SDD/04-flows/D4-image-to-result.md`: the steps (48) and the failures
  (57), the flow this endpoint starts.
- `02-System-Design-Document-SDD/03-api/openapi.yaml`: the upload (868) and the image endpoint (991).
- `02-System-Design-Document-SDD/02-data/data-dictionary.md` line 120: the `detections` table,
  including `image_key` and `client_uuid`.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` line 44: the Object Store, and why
  the container filesystem cannot hold images.

## What you hand to the other tracks

- To Flutter: the exact success codes (`202` new, `200` existing) and the error table, so the queue
  can decide between retrying and marking an item failed.
- To the AI track: the stored image and its key, which is the input to I4.
- To the worker: the record it picks up, and the guarantee that the bytes are already there.

## Done means

- [ ] The row and the stored bytes are consistent in every failure order, and the file says how.
- [ ] A retry with the same `client_uuid` creates nothing new, and the response says which case it is.
- [ ] The key scheme is stated, and it makes a second write for the same UUID impossible.
- [ ] The image endpoint enforces farm membership before it returns bytes.
- [ ] The validation order is written, so a bad image is rejected before it reaches storage.
- [ ] The retention rule for an image is stated, with who can trigger a delete.

## Watch out

- `03-Module-Technical-Specifications/04-Backend/file-storage.md` and `image-processing.md` are
  three-line stubs. They name no key scheme and no provider.
- Firebase Storage is not used (ADR-007 item 3). Images go to the Object Store.
- A retry of a failed record restarts inference on the stored image; the image sent with the retry
  is ignored (I1 rule 3).

## Open items, do not invent an answer

- The maximum image size and the accepted formats (I1 line 69), which the AI track also needs.
- The Object Store provider, left open by ADR-001.
- The retention of stored images, which no document fixes.
