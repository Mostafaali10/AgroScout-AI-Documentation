# Offline-First Synchronization Engine

> **Module**: Technical Specifications | **Status**: Reference only (pre-SDD, see the folder README)

Queue management, dirty-flag tracking, and conflict resolution.

## Sync Protocol

Background sync worker running via `workmanager`; watches network status and flushes pending image/log queues upon reconnection.
