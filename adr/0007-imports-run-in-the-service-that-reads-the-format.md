# 0007. Imports run in the service that reads the format

- **Status:** Accepted
- **Date:** 2026-12-08
- **Initiative:** Control Mapping

## Context
The first real frameworks have to be loaded: an OSCAL control catalog (NIST SP 800-53, about 1,000
controls and 1,600 parameters) into the control library, and a structured regulation into the
regulatory data. An import could run in the inner API that owns the tables, in the admin console
service that the console calls, or in a service of the service layer. Figure 10.1 gives the
Regulatory ingestion service the job of acquiring regulatory files and the Catalog service the job
of OSCAL publishing. SQS, SNS and S3 are not in the sandbox yet. The design is in
[Importing control catalogs and regulations](../systems/control-mapping/imports.md).

## Decision
- **An import runs in the service-layer service that reads its source format**, and writes only
  through the inner APIs' existing endpoints:
  - OSCAL catalogs: **catalog-service** (`POST /api/v1/catalog-imports`), through the Control API.
  - Regulation files: **regulatory-ingestion-service** (`POST /api/v1/regulation-imports`), through
    the Regulatory API.
- **Inner APIs stay format-agnostic.** They get no import endpoints; they own their tables and
  rules only.
- **Imports are idempotent**: items are matched by their references, unchanged rows are not
  written, and an import never deletes. Running an import again completes one that failed half way.
- **Synchronous for now.** The parse and write steps are one service class, so that the
  asynchronous pipeline (S3 for the original file, an event, a queue listener) can call it later
  without changing the import rules.

## Consequences
- OSCAL is read and written in one component, which also serves Project 2's catalog ingestion.
- catalog-service, still a starter app, needs its workflows, image, a Control API client and a
  sandbox entry before the catalog import can be built.
- Figure 10.1 gains an edge from the Catalog service to the Control API.
- No transaction across the many HTTP calls of one import: a failure leaves a partial import that a
  second run completes. If imports are too slow, parallel calls come first, a bulk endpoint in an
  inner API last.
- The admin console can offer an upload later by passing the file to these endpoints.

## Alternatives considered
- Import endpoints in the inner APIs: one transaction and no new client, but every source format
  would grow the APIs that own the data.
- Imports in admin-console-service: next to the upload button, but the service is shaped around
  screens ([ADR 0002](0002-shared-admin-console.md)) and Project 2 needs catalogs without the console.
- One importer for everything in regulatory-ingestion-service: one place, but it mixes the control
  library with regulatory files and adds a call to the Control API.
