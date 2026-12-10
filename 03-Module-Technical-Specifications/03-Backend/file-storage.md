# Object Storage & Asset Management

## What you do in this file

**Owner:** Nour · **Track:** Backend · **Sprint 1**

**You do:**
- This folder is reference only. Storage is designed in `growly-module-specs-v1/03-Backend/image-ingestion-and-storage.md`.
- Keep the object store provider open: `ADR-001` leaves it undecided, and the container filesystem cannot hold images (`deployment.md` line 44).
- Check the presigned direct upload against `I1`: the App uploads to the Backend, so a presigned PUT straight to the store is a contract change, not an implementation detail.
- Carry the failure case into the pack file: what happens when the store write fails after the detection row is created.

**Read first:**
- `growly-module-specs-v1/03-Backend/image-ingestion-and-storage.md`.
- `02-System-Design-Document-SDD/01-integration/contracts/I1-image-ingestion.md` lines 12, 25, 47, 63, 69.
- `02-System-Design-Document-SDD/03-api/openapi.yaml` lines 868 and 991.
- `02-System-Design-Document-SDD/07-adr/ADR-001-backend-shape.md` and `06-cross-cutting/deployment.md` line 44.

**Done when:**
- The provider is listed as open.
- No upload path here contradicts `I1`.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

MinIO / AWS S3 presigned URLs, bucket policies, and lifecycle rules.

## Storage Architecture

Client-direct uploads using S3 presigned PUT URLs, reducing cloud API bandwidth consumption.
