# Expert review

How a compliance expert approves or rejects requirements, controls and control mappings: step 4 of
the [processing flow](README.md#processing-flow). The regulatory engine will create its proposals
as `PENDING`; until then, anything entered by hand is `APPROVED` and can be sent back for review.
The review stories GRaCe-GRC/.github#115 to #123 are built from this note.

## Decisions

| Topic | Decision |
|---|---|
| What is reviewed | **Requirements, controls and control mappings.** Authorities, frameworks, files and control groups are entered by hand and are not reviewed. |
| Statuses | `PENDING`, `APPROVED`, `REJECTED`. `text` with a `CHECK` constraint in the database, a Java enum `ReviewStatus` in each inner API. |
| Default | A `POST` without `status` creates an `APPROVED` row (entered by hand); the regulatory engine creates `PENDING` rows. Existing requirements become `APPROVED`. |
| Transitions | Any status can change to any **other** status: approve, reject, or send back to `PENDING` (reopen). Setting the current status again is `409`, which also tells a second reviewer that someone else got there first. |
| Review fields | `reviewed_by`, `reviewed_at`, `review_comment` (optional, up to 2000 characters). All null until the first review; every review overwrites them, so they describe the latest decision. A history of decisions comes with the audit trail. |
| Edits | A `PUT` keeps the status and the review fields. Sending an edited item back to review is a later decision, once there is authentication and the engine proposes content. |
| Deletes | Allowed in any status, with the existing rules (`409` for children and for mappings). Rejected items are kept unless someone deletes them, so the decision stays visible. |
| Rules across entities | A mapping can be **approved** only when its requirement and its control are both `APPROVED` (`409` otherwise). Rejecting a mapping or reopening it has no precondition. Nothing cascades: rejecting or reopening a requirement or control leaves its mappings as they are, and they stop counting in coverage. |
| Coverage | Counts lowest-level requirements that are `APPROVED` and have at least one `APPROVED` mapping to an `APPROVED` control, out of the `APPROVED` lowest-level requirements. Pending and rejected items are shown but never counted. |
| Who reviews | `reviewedBy = admin-console` until authentication exists, like `createdBy`. |
| Out of scope | The `ReviewCompleted` event (step 5) and reviewing in bulk. |

## Endpoints

Each inner API owns the review of its rows. The admin console service calls them directly, as it
does for edits; the regulatory ingestion service only passes the review fields through on reads.

| API | Endpoint | Body | Returns |
|---|---|---|---|
| Regulatory API | `PUT /api/v1/requirements/{id}/review` | `status`, `reviewedBy`, `comment` (optional) | `200` with the requirement |
| Control API | `PUT /api/v1/controls/{id}/review` | same | `200` with the control |
| Control mapping API | `PUT /api/v1/control-mappings/{id}/review` | same | `200` with the mapping |
| Admin console service | `PUT /api/dashboard/requirements/{id}/review`, `PUT /api/dashboard/controls/{id}/review`, `PUT /api/dashboard/mappings/{id}/review` | `status`, `comment` (optional) | `204` |

- Errors: `400` for a missing or unknown `status` (`errors.status`), a missing `reviewedBy` or a
  comment that is too long; `404` for an unknown id; `409` when the status would not change.
- The admin console service adds `reviewedBy`, checks the mapping rule above (`409` "Mapping {id}
  needs an approved requirement and control. Approve them first."), passes the inner APIs' `4xx`
  through unchanged and returns `502` when one fails.
- Every `GET` of a requirement, control or mapping returns `status`, `reviewedBy`, `reviewedAt` and
  `reviewComment`. `GET /api/v1/requirements?status=<status>` filters, as controls and mappings
  already do.
- Consumers read `status` as an enum with an `UNKNOWN` default (`@JsonEnumDefaultValue`), so a status
  added later does not break them.

**Figure 10.5: Reviewing a control mapping**

<!-- mermaid-source: assets/diagrams/control-mapping/fig-10-5-review-sequence.mmd -->
```mermaid
---
title: "Reviewing a control mapping"
---
sequenceDiagram
  autonumber
  actor R as Reviewer
  participant UI as Admin console UI
  participant ACS as Admin console service
  participant RAPI as Regulatory API
  participant CAPI as Control API
  participant MAPI as Control mapping API

  R->>UI: Approve a pending mapping (optional comment)
  UI->>ACS: PUT /api/dashboard/mappings/{id}/review (status APPROVED, comment)
  ACS->>MAPI: GET /api/v1/control-mappings/{id}
  MAPI-->>ACS: 200, requirementId, controlId, status PENDING
  par
    ACS->>RAPI: GET /api/v1/requirements/{requirementId}
    RAPI-->>ACS: 200, status
  and
    ACS->>CAPI: GET /api/v1/controls/{controlId}
    CAPI-->>ACS: 200, status
  end
  alt Requirement or control is not APPROVED
    ACS-->>UI: 409, approve the requirement and the control first
  else Both are APPROVED
    ACS->>MAPI: PUT /api/v1/control-mappings/{id}/review (status APPROVED, reviewedBy, comment)
    MAPI->>MAPI: Status must change, set reviewed_by, reviewed_at, review_comment
    MAPI-->>ACS: 200, the mapping
    ACS-->>UI: 204
    UI->>ACS: GET /api/dashboard (reload)
  end
```
<!-- /mermaid-source -->

Files: [SVG](../../assets/diagrams/control-mapping/fig-10-5-review-sequence.svg) · [PNG](../../assets/diagrams/control-mapping/fig-10-5-review-sequence.png) · [Mermaid source](../../assets/diagrams/control-mapping/fig-10-5-review-sequence.mmd)

Requirements and controls are reviewed the same way without the precondition: admin console service
→ Regulatory API or Control API.

## Data

| Table | New columns |
|---|---|
| `requirements` | `status` (new, required, `APPROVED` for existing rows), `reviewed_by`, `reviewed_at`, `review_comment` |
| `controls` | `reviewed_by`, `reviewed_at`, `review_comment` (`status` exists) |
| `control_mappings` | `reviewed_by`, `reviewed_at`, `review_comment` (`status` exists) |

Every update of a row goes through the repository's one `save`, with no method named after what
the update is for. The review endpoint loads the row, checks that the status changes and saves it
with the new status and review fields. An edit (`PUT`) copies the status and review fields from the
loaded row, so only the review endpoint changes them. The columns are in the
[basic model](../../data-model/README.md#basic-model-built-first).

## Admin console

- The dashboard (`GET /api/dashboard`) carries `status` and the review fields on every requirement,
  control, mapped control and mapped requirement, and the approved-only coverage.
- Status pills: `Pending review`, `Approved`, `Rejected`, wherever a requirement, control or mapping
  is listed. Who reviewed it, when and the comment are shown where the item is shown in detail.
- Actions on each item: **Approve** and **Reject** while `PENDING`, **Reopen** once decided. Each
  opens a small dialog with an optional comment. An approve that the mapping rule blocks shows the
  `409` message.
- A **Review** section in the header lists everything `PENDING` (requirements by framework, controls
  by group, mappings), with the same actions and an empty state.

## Related
- [Project 1: processing flow](README.md#processing-flow)
- [Regulatory file intake](file-intake.md)
- [Basic model](../../data-model/README.md#basic-model-built-first)
