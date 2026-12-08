# 0008. LocalStack for S3, SNS and SQS in the sandbox

- **Status:** Accepted
- **Date:** 2026-12-08
- **Initiative:** Platform

## Context
Regulatory file intake stores originals in Amazon S3 and publishes `RegulationIngested` through
Amazon SNS to Amazon SQS ([file intake](../systems/control-mapping/file-intake.md)).
[ADR 0005](0005-database-migrations-and-local-environment.md) left these out of GRaCe-GRC-sandbox
and named LocalStack as the likely follow-up. The sandbox must run on a developer's machine without
an AWS account, without secrets, and without outbound calls from containers: on networks that
inspect TLS, containers cannot verify public certificates.

LocalStack changed its distribution in 2026. What was checked on 2026-12-08:
- Since 2026-03-23 the `latest` and calendar-versioned tags (`2026.x`) of `localstack/localstack`
  are one unified image that needs a LocalStack account and an auth token; the free plan is for
  non-commercial use. LocalStack's announcement says earlier version tags keep running without
  authentication, but receive no further updates.
- The source repository (`localstack/localstack`, Apache-2.0) was archived on 2026-03-23. Its last
  release is `v4.14.0` (2026-02-26); the image tag `4.14.0` is on Docker Hub for `amd64` and
  `arm64`.
- `localstack/localstack:4.14.0` was run locally with `SERVICES=s3,sns,sqs` and no token. It starts
  as the community edition, runs an init script, creates a versioned bucket, a topic, a queue with a
  dead-letter queue and a subscription, and delivers a published message to the queue. Its only
  outbound call (a TLS test certificate download) failed under TLS inspection and fell back to a
  self-signed certificate; `SKIP_SSL_CERT_DOWNLOAD=1` and `DISABLE_EVENTS=1` remove the outbound
  calls.

## Decision
- The sandbox runs **LocalStack, pinned to `localstack/localstack:4.14.0`** (`LOCALSTACK_TAG`), never
  `latest`, with no auth token.
- Only the services the platform uses: `SERVICES=s3,sns,sqs`. `SKIP_SSL_CERT_DOWNLOAD=1` and
  `DISABLE_EVENTS=1`, so it makes no outbound calls. One port, `4566` (`LOCALSTACK_PORT`).
- An init script, `compose/localstack/init/ready.d/01-regulatory-files.sh`, mounted into
  `/etc/localstack/init/ready.d`, creates with `awslocal`:
  - bucket `grace-grc-regulatory-files`, with versioning enabled
  - SNS topic `regulation-ingested`
  - SQS queues `regulatory-engine-regulation-ingested-dlq` and `regulatory-engine-regulation-ingested`
    (redrive to the dead-letter queue after 5 receives)
  - the subscription of the queue to the topic, with raw message delivery
- Healthcheck: `curl -sf http://localhost:4566/_localstack/init/ready` reports `"completed": true`,
  so services that depend on `localstack` (`condition: service_healthy`) start after the resources
  exist.
- Services in the sandbox reach it at `http://localstack:4566` with region `us-east-1` and the dummy
  credentials `test` / `test` set in `compose.yaml` (LocalStack accepts any). These are not secrets.
- Resource names in the init script are the names the services use by default; ARNs use LocalStack's
  fixed account `000000000000`.

## Consequences
- Intake can be checked end to end on a laptop: upload, object in S3, metadata, message on the queue.
- The pinned image gets no security or parity fixes. That is acceptable for a local sandbox that is
  not exposed; it is not used in CI or any shared environment.
- The community edition keeps state in memory: after the `localstack` container restarts, the
  bucket is empty while `files` rows still say `STORED`. Reset both together (`docker compose down -v`).
- SNS to SQS delivery works without a queue policy in LocalStack; in AWS the queue needs a policy
  allowing the topic to send. The init script is not the AWS infrastructure definition.
- Revisit when 4.14.0 no longer covers an API the services need, or if the project moves to a paid
  LocalStack plan or another emulator.

## Alternatives considered
- LocalStack `latest` or `2026.x` with a free auth token: needs an account per developer, a secret in
  `.env`, and an online check that may fail under TLS inspection; the free plan is non-commercial.
- MinIO for S3 plus ElasticMQ for SQS: open source and maintained, but two services and no SNS, so
  the fan-out from topic to queues would not be exercised.
- Newer community forks of LocalStack: too new to depend on yet.
- A real AWS account for development: costs, credentials on laptops, and no offline use.
