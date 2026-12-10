# Image Processing Pipeline & Metadata Extraction

## What you do in this file

**Owner:** Nour · **Track:** Backend · **Sprint 1**

**You do:**
- This folder is reference only. Validation and storage are designed in `growly-module-specs-v1/03-Backend/image-ingestion-and-storage.md`.
- Check the EXIF GPS extraction against the contract: `I1` line 12 carries `lat` and `lon` in the request, so the Backend reads them from the payload. EXIF matters only on the drone path (`OQ-02`), which is out this round.
- Carry the validation list into the pack file: format, size, decodability, and the two codes `415` and `413` (`errors.md` line 31).
- Keep thumbnails as an open question: no document asks for them, and no endpoint serves one.

**Read first:**
- `growly-module-specs-v1/03-Backend/image-ingestion-and-storage.md`.
- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md` lines 12, 47, 69.
- `02-System-Design-Document-SDD/06-cross-cutting/errors.md` line 31.
- `02-System-Design-Document-SDD/03-api/openapi.yaml` line 991.

**Done when:**
- No field here is read from EXIF.
- Every validation step maps to a contract rule or is marked open.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Pillow and OpenCV preprocessing, EXIF GPS extraction, and thumbnail generation.

## Image Processing

Pillow pipeline extracting EXIF GPS coordinates, generating 256x256 thumbnails, and storing raw files in MinIO S3 buckets.
