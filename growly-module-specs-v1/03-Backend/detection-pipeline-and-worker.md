# Detection pipeline and worker

> Brief for the Backend track. Written 2026-12-10 against commit `7c04ae1`. Owner: Nour.
> Contracts: I1, I2, I4. Flow: D4. State machine: D8.

## What this file is for

Between the upload and the answer there is a job. This file designs it: what the worker picks up,
how it calls the AI Service, what it writes back, and what it does when the container restarts in
the middle. It is the part most likely to leave a record stuck forever.

## Questions it must answer

1. How does the worker find work: polling the table, a signal, or a startup sweep?
2. What is the exact sequence for one detection, from `processing` to `completed` or `failed`?
3. What does the worker write on success, and which fields come from the top prediction?
4. How does an AI error code become a `failure_code`, and what does the App then see?
5. What happens if the container dies mid-inference, and how does the rerun stay safe?
6. Is a retry automatic, and if so how many times before a record is marked `failed`?

## Required sections

1. `## Picking up work`: the query, the ordering, and the concurrency limit.
2. `## One detection, step by step`: the numbered sequence with the write at each step.
3. `## Writing the result`: the fields, the copy from the top prediction, and `model_version`.
4. `## Failures`: the mapping from the three AI codes to `failure_code`, and the user-visible result.
5. `## Restart safety`: the startup sweep and why a rerun cannot duplicate.
6. `## Timing`: the timeout, the retry count, and what a stuck record looks like.

## Read first (paths at 7c04ae1)

- `02-System-Design-Document-SDD/04-flows/D4-image-to-result.md`: the steps (48), the failures (57),
  and the open TBDs (66).
- `02-System-Design-Document-SDD/04-flows/D8-sync-state-machine.md`: the transition table (44) and
  the note on the removed shortcut (59).
- `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md`: request (14),
  response (21), errors (37), rules (45).
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 72: how an AI failure appears
  inside a detection rather than as an HTTP error.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` line 58: the restart behaviour the
  worker must implement.

## What you hand to the other tracks

- To the AI track: when the call happens, what the worker sends, and how it treats each error.
- To Flutter: what `processing` means in time, so the app can tell "still working" from "stuck".
- To the owner: the one number that matters in a demo, which is how long a photo takes to answer.

## Done means

- [ ] The pickup query and its ordering are written, and the concurrency limit is stated.
- [ ] Every write in the sequence is named, including the one that clears `failure_code`.
- [ ] Each AI error code maps to a `failure_code` and to a screen state.
- [ ] A restart mid-inference cannot lose a record or produce a duplicate result.
- [ ] The retry count and the timeout are numbers, or open items with owners.
- [ ] The file matches D8 and does not introduce a state the App does not know.

## Watch out

- `03-Module-Technical-Specifications/03-Backend/background-jobs.md` is a three-line stub naming a
  scheduler that was never designed.
- There is no broker and no queue service (ADR-006, `deployment.md` line 44). The worker runs in
  the same process and finds work in the database.
- Do not write the disclaimer into the row. It is attached at response time from `DISCLAIMER_TEXT`.

## Open items, do not invent an answer

- The inference timeout (I4 line 51).
- The polling interval for the detection result, which the App and the Backend own together
  (I2 line 81).
- Whether a failed detection can be retried by the user from the App, which no endpoint covers yet.
