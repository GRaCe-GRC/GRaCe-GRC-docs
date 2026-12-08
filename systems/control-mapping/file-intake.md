# Regulatory file intake

How a regulatory file's original gets into GRaCe-GRC and is announced to the rest of the system:
steps 1 and 2 of the [processing flow](README.md#processing-flow). The intake stories
GRaCe-GRC/.github#106 to #112 are built from this note.

## Decisions

| Topic | Decision |
|---|---|
| Format | **PDF only** at first. Other formats (XML, HTML, DOCX) are later stories. |
| Acquisition | **Upload first** from the admin console. Fetching from the file's `sourceUrl` comes later and reuses the same store and announce steps. |
| Owner of the steps | The **regulatory ingestion service** validates, stores in S3, records the metadata through the Regulatory API and publishes the event. The admin console service only passes the upload and download through. |
| Size limit | **50 MB** per file (`50MB` file, `51MB` request) on every hop. |
| Storage | One bucket, `grace-grc-regulatory-files` in the sandbox (configurable), key `files/{fileId}/{sha256}.pdf`, versioning on. |
| Same content again | **No-op** (`204`), apart from retrying an announce that failed. |
| Different content for a file that already has content | **Rejected** (`409`). A new version of a regulation is a new file row. |
| Metadata | New columns on `files`: object key, content type, size, SHA-256, original file name, acquisition method, who stored it and when, and `ingestion_status` (`AWAITING_CONTENT`, `STORED`, `INGESTED`). |
| Event | `RegulationIngested` on the SNS topic `regulation-ingested`, delivered to the SQS queue `regulatory-engine-regulation-ingested` (with a dead-letter queue). At least once; consumers are idempotent on (`fileId`, `sha256`). |
| Local AWS | LocalStack 4.14.0 for S3, SNS and SQS in the sandbox ([ADR 0008](../../adr/0008-localstack-in-the-sandbox.md)). |
| AWS access | AWS SDK for Java v2, endpoint from `AWS_ENDPOINT_URL`, no credentials in the repositories ([ADR 0009](../../adr/0009-aws-sdk-for-java-v2.md)). |

## Upload flow

**Figure 10.4: Uploading a regulatory file**

<!-- mermaid-source: assets/diagrams/control-mapping/fig-10-4-file-upload-sequence.mmd -->
```mermaid
---
title: "Uploading a regulatory file"
---
sequenceDiagram
  autonumber
  actor R as Reviewer
  participant UI as Admin console UI
  participant ACS as Admin console service
  participant ING as Regulatory ingestion service
  participant S3 as S3 bucket
  participant API as Regulatory API
  participant SNS as SNS topic regulation-ingested

  R->>UI: Choose a PDF on the file page
  UI->>ACS: POST /api/dashboard/files/{id}/content (multipart: file)
  ACS->>ING: POST /api/v1/files/{id}/content (multipart: file, storedBy)
  ING->>ING: Check size, content type and %PDF- header, compute SHA-256
  ING->>API: GET /api/v1/files/{id}
  API-->>ING: 200, file with ingestionStatus and sha256

  alt Same SHA-256 already stored
    opt ingestionStatus is STORED
      ING->>SNS: Publish RegulationIngested again
      ING->>API: PUT /api/v1/files/{id}/ingestion-status (INGESTED)
    end
    ING-->>ACS: 204, nothing changed
  else Another SHA-256 already stored
    ING-->>ACS: 409, the file already has other content
  else No content yet (AWAITING_CONTENT)
    ING->>S3: PutObject files/{id}/{sha256}.pdf
    S3-->>ING: 200
    ING->>API: PUT /api/v1/files/{id}/content (objectKey, contentType, sizeBytes, sha256, originalFileName, acquisitionMethod, storedBy)
    API-->>ING: 200, ingestionStatus STORED
    ING->>SNS: Publish RegulationIngested
    SNS-->>ING: MessageId
    ING->>API: PUT /api/v1/files/{id}/ingestion-status (INGESTED)
    API-->>ING: 200, ingestionStatus INGESTED
    ING-->>ACS: 201, Location /api/v1/files/{id}/content
  end
  ACS-->>UI: 204
  UI->>ACS: GET /api/dashboard (reload)

  Note over ING,SNS: SNS delivers to the SQS queue regulatory-engine-regulation-ingested (at least once)
```
<!-- /mermaid-source -->

Files: [SVG](../../assets/diagrams/control-mapping/fig-10-4-file-upload-sequence.svg) · [PNG](../../assets/diagrams/control-mapping/fig-10-4-file-upload-sequence.png) · [Mermaid source](../../assets/diagrams/control-mapping/fig-10-4-file-upload-sequence.mmd)

The file row exists before the upload: it is created with `POST /api/dashboard/files` as today
(title, version, publication date) and starts in `AWAITING_CONTENT`. The upload adds its original.
This keeps the call path of the other writes: admin console UI → admin console service →
regulatory ingestion service → Regulatory API, with S3 and SNS reached only by the ingestion service
(Figure 10.1: `ing --> s3`, `ing --> sqs`).

### Who does what

| Step | Service | Notes |
|---|---|---|
| Size limit | every hop | nginx in `admin-console-ui`, Spring multipart in admin-console-service and the ingestion service |
| PDF checks, SHA-256 | regulatory ingestion service | Computed while reading the part; the part is buffered to disk by Spring, not held in memory |
| Same or different content | regulatory ingestion service | Compares the new SHA-256 with the file's `sha256` from the Regulatory API |
| Store the original | regulatory ingestion service | S3 `PutObject` with `ContentType` and a SHA-256 checksum, so S3 verifies the bytes |
| Record the metadata and status | Regulatory API | Owns `files`; enforces the status transitions and the "one content per file" rule |
| Publish `RegulationIngested` | regulatory ingestion service | After S3 and the metadata succeed |
| Download | regulatory ingestion service | Streams the object back from S3 |

### Endpoints

Admin console service (UX-shaped, used by the UI):

| Method and path | Request | Success | Errors |
|---|---|---|---|
| `POST /api/dashboard/files/{id}/content` | `multipart/form-data`, one part `file` | `204`, empty body (the UI reloads `GET /api/dashboard`) | Passed through from the ingestion service, see below |
| `GET /api/dashboard/files/{id}/content` | | `200`, the PDF (streamed), headers from the ingestion service | `404` |

The admin console service adds the text part `storedBy = admin-console` (no authentication yet) and
forwards the part to the ingestion service as a stream, without inspecting it. It does not repeat
the PDF checks.

Regulatory ingestion service:

| Method and path | Request | Success | Errors |
|---|---|---|---|
| `POST /api/v1/files/{id}/content` | `multipart/form-data`: `file` (the PDF), `storedBy` (text, required) | `201`, empty body, `Location: /api/v1/files/{id}/content` when stored; `204` when the same content is already stored | `400`, `404`, `409`, `413`, `415`, `502` |
| `GET /api/v1/files/{id}/content` | | `200`, body streamed from S3 | `404`, `502` |

`GET /api/v1/files/{id}/content` sets `Content-Type: application/pdf`, `Content-Length`,
`ETag: "<sha256>"` and `Content-Disposition: attachment; filename="<originalFileName>"` (with an
RFC 6266 `filename*` for non-ASCII names).

Errors are RFC 9457 problem details, as elsewhere:

| Status | When | Detail (example) |
|---|---|---|
| `400` | No `file` part, an empty file, or no `storedBy` | `errors` map per field, as for JSON bodies |
| `404` | Unknown file id (the Regulatory API's `404`, unchanged); on `GET`, a file without content | `File {id} has no content.` |
| `409` | The file already has content with another SHA-256 | `File {id} already has content. Create a new file for a new version.` |
| `413` | The file is larger than 50 MB | `The file is larger than 50 MB.` |
| `415` | The part's content type is not `application/pdf`, or the bytes do not start with `%PDF-` | `Only PDF files are accepted.` |
| `502` | S3, SNS or the Regulatory API fails or cannot be reached | `File {id} was stored but not announced. Upload the same file again to retry.` when only the publish failed |

### Size limit

**Recommendation: 50 MB.** Regulation PDFs are mostly well under 10 MB; consolidated codes and
scanned documents reach tens of MB. A lower limit would reject real files; a higher one makes a
synchronous upload through three hops slow and memory-hungry for no current need.

| Hop | Setting |
|---|---|
| `admin-console-ui` nginx (`nginx/default.conf.template`) | `client_max_body_size 51m;` in `location /api/` (the nginx default is 1 MB) |
| admin-console-service, regulatory ingestion service | `spring.servlet.multipart.max-file-size: 50MB`, `max-request-size: 51MB` (the Spring defaults are 1 MB and 10 MB) |
| UI | Checks the size and the `.pdf` type before sending, so the user gets the message without the round trip |

Each service maps `MaxUploadSizeExceededException` to `413` problem details. The limit comes from
configuration (`INGESTION_MAX_FILE_SIZE`, default `50MB`) so it can be raised without code changes.

## File metadata

New columns on `files` (regulatory-api, migration `V5__add_file_content.sql`):

| Column | Type | Rules |
|---|---|---|
| `ingestion_status` | `text` | Required. `CHECK (ingestion_status IN ('AWAITING_CONTENT', 'STORED', 'INGESTED'))`. The service sets `AWAITING_CONTENT` on insert; the migration's `DEFAULT 'AWAITING_CONTENT'` only fills existing rows |
| `object_key` | `text` | Set when stored, unique. The bucket is configuration, not data, so the same rows work in every environment |
| `content_type` | `varchar(255)` | Set when stored; `application/pdf` for now |
| `size_bytes` | `bigint` | Set when stored, `> 0` |
| `sha256` | `char(64)` | Set when stored, lower-case hex, `CHECK (sha256 ~ '^[0-9a-f]{64}$')` |
| `original_file_name` | `varchar(255)` | Set when stored; the name the user uploaded (or the fetched URL's last segment), for downloads only. Never used in the key |
| `acquisition_method` | `text` | Set when stored. `CHECK (acquisition_method IN ('UPLOAD', 'FETCH'))` |
| `stored_at` | `timestamptz` | Set when stored |
| `stored_by` | `varchar(255)` | Set when stored (`admin-console` until authentication exists) |
| `ingested_at` | `timestamptz` | Set when the status becomes `INGESTED` |

One more `CHECK` keeps the columns consistent: the storage columns (`object_key` to `stored_by`)
are all null when `ingestion_status = 'AWAITING_CONTENT'` and all set otherwise. No enums: text with
`CHECK` constraints, as for every status in the model.

`FileEntity` gains the same fields. A file's `PUT /api/v1/files/{id}` (title, source URL, version,
publication date) must keep them: Spring Data JDBC writes every column, so `FileServiceImpl.update`
copies them from the stored row.

### Ingestion status

| From | To | Through |
|---|---|---|
| (new row) | `AWAITING_CONTENT` | `POST /api/v1/files` |
| `AWAITING_CONTENT` | `STORED` | `PUT /api/v1/files/{id}/content` |
| `STORED` | `INGESTED` | `PUT /api/v1/files/{id}/ingestion-status` |

Any other change is a `409`. Setting the status a file already has is a no-op `200`, so retries are
safe. There is no `FAILED` status in intake: every failure is retryable and leaves the file in the
status it had (`AWAITING_CONTENT` if the store failed, `STORED` if the announce failed). The
regulatory engine's stories add their own statuses after `INGESTED` (for example `EXTRACTING`,
`EXTRACTED`, `EXTRACTION_FAILED`) with a migration that widens the `CHECK`.

### Regulatory API endpoints

| Method and path | Body | Response |
|---|---|---|
| `PUT /api/v1/files/{id}/content` | `objectKey`, `contentType`, `sizeBytes`, `sha256`, `originalFileName`, `acquisitionMethod`, `storedBy` (all required) | `200` with the file |
| `PUT /api/v1/files/{id}/ingestion-status` | `ingestionStatus` | `200` with the file |
| `GET /api/v1/files`, `GET /api/v1/files/{id}` | | The file now includes `ingestionStatus`, `objectKey`, `contentType`, `sizeBytes`, `sha256`, `originalFileName`, `acquisitionMethod`, `storedAt`, `storedBy`, `ingestedAt` (null until set) |

`PUT .../content` on a file in `AWAITING_CONTENT` sets the columns, `stored_at = now()` and
`STORED`. With the same `sha256` as the stored one it changes nothing and returns `200`; with
another `sha256` it returns `409`. The update is conditional
(`... WHERE id = :id AND ingestion_status = 'AWAITING_CONTENT'`), so of two concurrent uploads only
one wins. These are two narrow endpoints rather than one generic `PATCH`, so each one can check its
own rule; neither is reachable from the admin console's `PUT /api/dashboard/files/{id}`.

The ingestion service's own file DTOs (`GET /api/v1/files`) and the admin console's dashboard read
model carry the new fields through. The dashboard's `files[]` gains `ingestionStatus`,
`contentType`, `sizeBytes`, `originalFileName` and `storedAt`.

## S3

| Item | Decision |
|---|---|
| Bucket | One bucket for regulatory originals. Name from `REGULATORY_FILES_BUCKET`, default `grace-grc-regulatory-files` (the sandbox name; S3 names are global, so real environments use their own) |
| Key | `files/{fileId}/{sha256}.pdf`. The file id groups everything of one file; the checksum makes the key content-addressed, so a retried `PutObject` writes the same bytes to the same key |
| Object settings | `Content-Type: application/pdf`, SHA-256 checksum (`ChecksumAlgorithm.SHA256`), server-side encryption with S3-managed keys (the default in AWS). No public access |
| Versioning | **Enabled.** Keys are never overwritten by design, so versioning costs nothing in normal use and protects against an accidental overwrite or delete. In AWS, a lifecycle rule removes noncurrent versions after 30 days |

**Same content again (same SHA-256):** nothing is written; the response is `204`. If the file is
still `STORED` (the announce failed earlier), the event is published again and the status set to
`INGESTED`: re-uploading is the retry.

**Different content for a file that already has content:** two options.

| Option | For | Against |
|---|---|---|
| Replace the content | One step for the user | Requirements, controls and mappings extracted from the old content would silently describe another document; the audit trail loses which bytes they came from |
| **Reject with `409` and require a new file (recommended)** | A file row is one published version of a regulation ("a file is one published version of a framework"); what was extracted always matches the stored bytes; the target model already links versions with `supersedes_file_id` | A wrong upload is fixed by deleting the file (allowed while it has no requirements) and creating it again |

**Deleting a file:** `DELETE /api/v1/files/{id}` on the ingestion service reads the file, deletes
the row through the Regulatory API (which still refuses with `409` while it has requirements), then
deletes `files/{id}/` objects in S3. The row goes first so that a refused delete never loses the
original. With versioning, the S3 delete adds a delete marker and the lifecycle rule removes the
data later, which leaves a recovery window. If the S3 delete fails after the row is gone, the
response is still `204` and the service logs the key (an orphan object, not a broken row).

When the Regulatory API refuses `PUT .../content` with `409` after the object was written (a
concurrent upload of other content won), the ingestion service deletes the object it just wrote.

## RegulationIngested

Published by the ingestion service after the object is in S3 and the Regulatory API has the file in
`STORED`. Never before: a consumer can always read the object and the metadata the event names.

| Item | Name |
|---|---|
| SNS topic | `regulation-ingested` (standard topic). The service gets its ARN from `REGULATION_INGESTED_TOPIC_ARN` |
| SQS queue | `regulatory-engine-regulation-ingested` (standard queue, subscribed to the topic with raw message delivery) |
| Dead-letter queue | `regulatory-engine-regulation-ingested-dlq`, after 5 receives (`maxReceiveCount`) |
| Message attribute | `eventType = RegulationIngested`, so later consumers can filter with a subscription policy |

Queues are named `<consumer>-<topic>`: each consumer gets its own queue on the topic (SNS fan-out),
so a later consumer (for example the catalog service, or an audit log) subscribes without changing
the publisher.

Payload (JSON, the SNS message body):

```json
{
  "eventId": "6f1d0c0e-9b0e-4c55-8f5a-3f2b2c1d4e5f",
  "eventType": "RegulationIngested",
  "eventVersion": 1,
  "occurredAt": "2027-01-04T10:15:30Z",
  "fileId": "0b7c6d2e-1f3a-4e5b-9c8d-7a6b5c4d3e2f",
  "frameworkId": "5a4b3c2d-1e0f-4a9b-8c7d-6e5f4a3b2c1d",
  "bucket": "grace-grc-regulatory-files",
  "objectKey": "files/0b7c6d2e-1f3a-4e5b-9c8d-7a6b5c4d3e2f/<sha256>.pdf",
  "contentType": "application/pdf",
  "sizeBytes": 1834521,
  "sha256": "<64 lower-case hex characters>",
  "originalFileName": "dora-regulation-2022-2554.pdf",
  "acquisitionMethod": "UPLOAD"
}
```

- `eventId` is new on every publish, including a retry; `eventVersion` changes only on a breaking
  change (new fields are added without a new version, and consumers ignore unknown fields).
- The event carries what a consumer needs to fetch and verify the bytes. Descriptive fields (title,
  version label, publication date, authority) stay in the Regulatory API, which the engine already
  reads (Figure 10.1: `eng --> rapi`), so the event cannot go stale.
- The record is a Java `record` in the ingestion service (`service/model/event/RegulationIngestedEvent`);
  the engine keeps its own copy. There is no shared library.

**Delivery and idempotency.** SNS to SQS is at least once and unordered: a message can arrive twice,
and a retry after a failed status update publishes the same file again. Consumers are idempotent on
(`fileId`, `sha256`): processing the same pair twice has no further effect. A consumer deletes the
message only after it has finished, so a crash makes the message visible again after the visibility
timeout; after 5 failed receives it moves to the dead-letter queue.

**Publishing fails after the store.** The object and the metadata stay; the file is `STORED`; the
upload returns `502` with the detail `File {id} was stored but not announced. Upload the same file
again to retry.`, and the dashboard shows the status. Re-uploading the same file publishes again
(see [S3](#s3)). If the publish succeeds but setting `INGESTED` fails, the file stays `STORED` and a
retry publishes a duplicate, which consumers absorb. A transactional outbox or a scheduled
re-publisher of `STORED` files is not needed while uploads are interactive (see [Questions answered](#questions-answered)).

## PDF first

Accepted and checked by the ingestion service, cheapest check first:

1. A `file` part is present and not empty (`400`).
2. Size at most 50 MB (`413`).
3. The part's declared content type is `application/pdf` (`415`). Browsers send it for `.pdf` files.
4. The first five bytes are `%PDF-` (`415`). This catches renamed files without parsing the PDF.

The stored `content_type` is always `application/pdf`. The service does not parse, render or repair
the PDF.

Left to the regulatory engine (not designed here): text extraction, OCR of scanned pages,
encrypted or damaged PDFs, structure detection (articles, sections) and requirement proposals in
`PENDING`. A PDF that passes intake but cannot be read is the engine's failure status, not an
intake one.

## Later: fetch from the source URL

GRaCe-GRC/.github#112 adds `POST /api/v1/files/{id}/fetch` (no body) on the ingestion service. It
downloads the file's `sourceUrl` and then runs exactly the steps after "validate" above: same checks,
same SHA-256 rule (no-op or `409`), same key, same `PUT .../content` with
`acquisitionMethod = FETCH`, same event. Specific to fetching:

- `https` only, at most 5 redirects, connect timeout 10 s, read timeout 60 s, the same 50 MB limit
  enforced while streaming (not trusted from `Content-Length`).
- Refuse addresses in private, loopback and link-local ranges (server-side request forgery).
- `originalFileName` from `Content-Disposition`, else the URL's last path segment.
- A file without `sourceUrl` returns `400`; a remote error returns `502`.
- Scheduled fetches (watching a source for new versions) create new file rows, never new content on
  an existing one.

In the sandbox on a network that inspects TLS, containers cannot verify public certificates, so the
manual check fetches from a local HTTP server, not from a regulator's site.

## Consequences

- The intake is synchronous up to the event: the user sees the outcome of the store and the announce
  in the upload response.
- A file's original never changes once stored, so everything derived from it can cite its SHA-256.
- The sandbox gains a LocalStack service (port `4566`); its S3 data does not survive a restart of
  the container (see [ADR 0008](../../adr/0008-localstack-in-the-sandbox.md)), so reset it together
  with PostgreSQL (`docker compose down -v`).
- Uploads pass through three JVMs and nginx; each hop needs the size settings above.

## Questions answered

1. **Size limit:** 50 MB is enough, including scanned regulations.
2. **Malware scanning:** not yet. A `SCANNED` step between `STORED` and `INGESTED` remains the place
   for it if it is added later.
3. **Announce retry:** uploading the same file again is the retry for now; no scheduled re-publisher
   or retry button.
4. **Replace content:** no. Different content for a file that already has content is rejected with
   `409`; a wrong upload is fixed by deleting the file and creating it again, and a new version of a
   regulation is a new file.
5. **Retention in AWS:** 30 days for noncurrent versions; no Object Lock for the MVP.
6. **LocalStack:** the pinned `4.14.0` community image is accepted ([ADR 0008](../../adr/0008-localstack-in-the-sandbox.md)).

## Related
- [Project 1 processing flow](README.md#processing-flow)
- [Data model: files](../../data-model/README.md#files)
- [ADR 0008: LocalStack in the sandbox](../../adr/0008-localstack-in-the-sandbox.md)
- [ADR 0009: AWS SDK for Java v2](../../adr/0009-aws-sdk-for-java-v2.md)
