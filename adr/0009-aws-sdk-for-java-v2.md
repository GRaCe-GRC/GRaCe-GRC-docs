# 0009. AWS SDK for Java v2 with an endpoint override

- **Status:** Accepted
- **Date:** 2026-12-08
- **Initiative:** Platform

## Context
The regulatory ingestion service writes to S3 and publishes to SNS; the regulatory engine will read
from SQS and S3. The same code must talk to LocalStack in the sandbox
([ADR 0008](0008-localstack-in-the-sandbox.md)) and to AWS elsewhere, with no credentials in the
public repositories and with unit tests that run in CI without either.

## Decision
- Services use the **AWS SDK for Java v2** directly: the `software.amazon.awssdk:bom` in
  `dependencyManagement` and only the modules a service needs (`s3`, `sns`, later `sqs`).
- The clients are beans in `boot/AwsConfig` (`S3Client`, `SnsClient`, ...), built from
  `application.yaml`:

  ```yaml
  aws:
    region: ${AWS_REGION:us-east-1}
    endpoint-url: ${AWS_ENDPOINT_URL:}
  regulatory-files:
    bucket: ${REGULATORY_FILES_BUCKET:grace-grc-regulatory-files}
  regulation-ingested:
    topic-arn: ${REGULATION_INGESTED_TOPIC_ARN:arn:aws:sns:us-east-1:000000000000:regulation-ingested}
  ```

  When `aws.endpoint-url` is set, every client gets `endpointOverride(...)`, and the S3 client also
  `forcePathStyle(true)` (LocalStack's virtual-host names need DNS that the sandbox network does not
  have). When it is empty, the SDK uses the AWS endpoints.
- **Credentials come from the SDK's default provider chain**: environment variables in the sandbox
  (`AWS_ACCESS_KEY_ID=test`, `AWS_SECRET_ACCESS_KEY=test` in `compose.yaml`), an IAM role in AWS.
  No credentials in `application.yaml`, code or committed `.env` files.
- The calls are in `boot/client` (`RegulatoryFilesStorageClient` for S3,
  `RegulationIngestedPublisher` for SNS), like the HTTP clients, and the services that use them are
  tested with Mockito (`@Mock` the client). The context-loads test needs no AWS: building the clients
  makes no call, and credentials are only resolved on the first request.

## Consequences
- One code path for LocalStack and AWS; switching is environment variables only.
- No extra framework between the services and AWS; each service sees exactly what it calls.
- Each service writes a little configuration (`AwsConfig`) that a framework would generate.
- Infrastructure in AWS (bucket, topic, queues, policies, roles) is defined separately when a
  deployment exists; this ADR does not choose that tool.

## Alternatives considered
- Spring Cloud AWS (`S3Template`, `SnsTemplate`, `@SqsListener`): less code, especially for the SQS
  listener, but another release train to keep aligned with Spring Boot 4. Can be adopted later for
  the consumer side if the listener code grows.
- AWS SDK for Java v1: in maintenance mode, end of support announced.
- Credentials in `application.yaml` with LocalStack defaults: convenient but trains people to put
  credentials in config, and breaks the default chain in AWS.
