# Background Jobs & Task Scheduling

## What you do in this file

**Owner:** Nour · **Track:** Backend · **Sprint 1**

**You do:**
- This folder is reference only. The worker is designed in `growly-module-specs-v1/03-Backend/detection-pipeline-and-worker.md`, and the report job in `growly-module-specs-v1/03-Backend/reports-pdf.md`.
- Mark Celery and the Redis broker out: one container, no broker, and the worker restarts with the app (`deployment.md` line 58).
- Reduce the task list below to the jobs that exist in the SDD: the detection job (`D4`), the PDF report (`I10`), and telemetry ingest (`I3`, deferred this round). `sync_weather_forecast` and `cleanup_stale_telemetry` have no requirement behind them.
- Carry the restart question into the pack file: what happens to a record that was mid-inference when the container restarted.

**Read first:**
- `growly-module-specs-v1/03-Backend/detection-pipeline-and-worker.md` and `growly-module-specs-v1/03-Backend/reports-pdf.md`.
- `02-System-Design-Document-SDD/04-flows/D4-image-to-result.md` lines 48, 57, 66.
- `02-System-Design-Document-SDD/06-cross-cutting/deployment.md` line 58.
- `02-System-Design-Document-SDD/01-integration/contracts/I10-reports.md` and `I3-telemetry.md`.

**Done when:**
- Every job named here traces to a flow or a contract.
- No broker is named as part of the design.

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Celery distributed task queue powered by Redis broker.

## Background Tasks

Tasks: `run_ai_diagnosis`, `sync_weather_forecast`, `generate_weekly_pdf_report`, `cleanup_stale_telemetry`.
