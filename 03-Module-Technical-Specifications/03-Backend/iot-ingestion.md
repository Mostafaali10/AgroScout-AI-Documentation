# IoT Ingestion Engine & MQTT Consumer

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

EMQX broker integration, message deduplication, and bulk batch inserts.

## Ingestion Flow

Async MQTT consumer buffering sensor readings into Redis batches before bulk executing SQL `INSERT INTO iot_telemetry`.
