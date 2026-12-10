# Dataset and taxonomy

> Brief for the Computer Vision track. Written 2026-12-10 against commit `7c04ae1`. Owner: Omnia, reviewed by Mostafa.
> This is the file that closes OQ-04 in writing, or leaves it open with a plan. Nothing else in the
> AI track can be finished before this one is decided.

## What this file is for

The model cannot be trained, evaluated or served until four things are fixed: which crops, which
pathogens, which images, and which label strings the system passes around. This file fixes them,
because every other track depends on the answer through the `label` field.

## Questions it must answer

1. Which crops and which diseases are in v1? Give the class list, with the name used in code and
   the name a farmer reads in Arabic and in English.
2. Where do the images come from, under which licence, and how many per class after cleaning?
   Free and redistributable only: the project has zero budget (ADR-009) and the app is free.
3. How is the data split, and is the split made per image or per plant/field so the test set is not
   contaminated by near-duplicates?
4. What are the image constraints the App and the Backend must enforce: formats, maximum size,
   minimum resolution, aspect handling, EXIF stripping? These feed I1's `413` and `415`.
5. What does the model return when there is nothing wrong with the leaf? This is the question I2
   already asks: whether "no finding" means healthy (I2 TBDs, line 81).
## Required sections

1. `## Class list`: a table of `label_id`, English name, Arabic name, crop, and the PRD feature it serves.
2. `## Data sources and licences`: one row per source, with the licence and the count kept.
3. `## Split and cleaning`: how duplicates and near-duplicates were removed, and the split rule.
4. `## Image constraints`: the table that Flutter and Backend implement, with the numbers.
5. `## No-finding case`: what an empty `predictions` array means, what the App shows, and where
   the bilingual display names live and who owns them.

## Read first (paths at 7c04ae1)

- `01-Product-Requirements-Document-PRD/02-Scope/open-questions.md` line 34: OQ-04, the open
  question this file answers, and the columns that say who is waiting on it (AI, Agronomy).
- `01-Product-Requirements-Document-PRD/05-Functional-Requirements/disease-detection.md`:
  CAP-AI-01 to CAP-AI-05.
- `02-System-Design-Document-SDD/01-integration/contracts/I4-ai-inference.md` line 21: `label` is
  an open string, there is no enum in the contract, and `predictions` empty means no finding.
- `02-System-Design-Document-SDD/01-integration/contracts/I2-results-delivery.md` line 32: the
  completed example, where `example_label` is explicitly a placeholder and names are open under OQ-4.
- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md` line 12: the
  request table, where formats and maximum size are marked TBD.
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 31: `413 PAYLOAD_TOO_LARGE` and
  `415 UNSUPPORTED_MEDIA_TYPE`, the two codes your numbers produce.
- `02-System-Design-Document-SDD/06-cross-cutting/ui-behaviour.md` line 49: the screen decisions
  that show a detection, including how the label and the confidence are displayed.

## What you hand to the other tracks

- To Backend: the accepted formats, the maximum upload size, and the `label` string list. The
  Backend validates against it and stores `disease_label` from the top prediction.
- To Flutter: the same limits, so capture can reject an image before it is queued, and the
  bilingual display names with their ids.
- To Backend and Flutter both: what an empty `predictions` array means for the user.

## Done means

- [ ] Every class has a stable `label_id`, an English name and an Arabic name.
- [ ] Every data source has a licence and a kept count; none forbids redistribution.
- [ ] The split rule is written so a second person can reproduce the same split.
- [ ] The image constraints table has real numbers, confirmed by both other tracks.
- [ ] The no-finding case has one answer, agreed with Backend and Flutter.
- [ ] OQ-04 is either answered in this file or reduced to a named, dated open item.

## Watch out

- `03-Module-Technical-Specifications/02-Computer-Vision/disease-detection.md` states YOLOv11 with 38
  disease categories. That is a pre-SDD proposal, it contradicts OQ-04, and the count of 38 is not
  supported anywhere in the PRD. Start from the crops and diseases the PRD actually names.
- `03-Module-Technical-Specifications/02-Computer-Vision/dataset-specification.md` is a two-line stub, a
  topic list rather than a source. Do not copy accuracy figures from anywhere.

## Open items, do not invent an answer

- OQ-04 in full: model, class list, datasets, accuracy targets, GPU hosting.
- The maximum image size and the accepted formats (I1 line 12, and `errors.md` line 31).
- Whether "no finding" is shown as healthy (I2 line 81).
