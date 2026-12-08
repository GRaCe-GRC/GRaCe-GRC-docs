# Importing control catalogs and regulations

How the first real frameworks get into Project 1: an OSCAL control catalog (NIST SP 800-53) into
the control library, and a structured regulation (the HIPAA Security Rule or DORA) into the
regulatory data. This note is the design for the import stories GRC-97 (control parameters),
GRC-98 (catalog import), GRC-99 (regulation import) and GRC-100 (dashboard at real size). The
structural decision is recorded in [ADR 0007](../../adr/0007-imports-run-in-the-service-that-reads-the-format.md).

## Decisions
| Topic | Decision |
|---|---|
| Where the catalog import runs | catalog-service, `POST /api/v1/catalog-imports`; it writes through the Control API |
| Where the regulation import runs | regulatory-ingestion-service, `POST /api/v1/regulation-imports`; it writes through the Regulatory API |
| First regulation format | A small GRaCe-GRC JSON format (below): authority, framework, file and a nested requirement tree |
| Catalog → tables | Groups → `control_groups`, controls and enhancements → `controls`, the statement part → `statement` as indented text, params → `control_parameters` |
| References | `group_ref` and `control_ref` are the OSCAL `label` (`AC`, `AC-2(1)`); the OSCAL `id` is kept in new `oscal_group_id` and `oscal_control_id` columns |
| Idempotency | Matching by references; the same file twice writes nothing; nothing is ever deleted by an import |
| Versions | A new catalog version updates the library in place; a new regulation version is a new file |
| Review status | Imported controls are `APPROVED`; an import creates no mappings |
| Size | About 0.5 MB more in `GET /api/dashboard` for the full catalog (estimate); GRC-100 measures it |

## Where each import runs

### Control catalog (OSCAL)
| Option | For | Against |
|---|---|---|
| **A. catalog-service** (recommended) | Already the OSCAL component: it publishes catalogs, so reading and writing OSCAL live in one place. Keeps the Control API a plain CRUD API over its schema. Fits the planned asynchronous pipeline (Catalog service consumes events). | catalog-service is still a starter app: it needs the shared workflows, an image, a Control API client and a sandbox entry before the import can run. One HTTP call per new row. |
| B. control-api endpoint | Fastest to build: no new client, one database transaction, all or nothing. | Puts a source format in an inner API; every new source (another OSCAL version, a CSV, a vendor format) would grow the inner API. Inner APIs only own their data. |
| C. admin-console-service | The console will want an upload button. | The admin console service is shaped around screens ([ADR 0002](../../adr/0002-shared-admin-console.md)), not domain logic; Project 2 also needs OSCAL catalogs without the console. |
| D. regulatory-ingestion-service | One importer for every source. | Mixes regulatory files and the control library in one service, and adds a call from the ingestion service to the Control API that the architecture does not have. |

**Recommendation: A.** The catalog service reads the OSCAL file and writes groups, controls and
parameters through the Control API. Figure 10.1 gains the edge from Catalog service to Control API;
publishing needs that edge too, because it reads the approved controls.

### Regulation file
| Option | For | Against |
|---|---|---|
| **A. regulatory-ingestion-service** (recommended) | It is step 1 and 2 of the [processing flow](README.md#processing-flow): acquire the file, store it, announce it. It already has the Regulatory API client and creates every entity the import needs. | One HTTP call per new requirement. |
| B. regulatory-api endpoint | One transaction, fast. | Same objection as catalog option B: a source format in an inner API. |
| C. admin-console-service | Upload from the console. | Same objection as catalog option C. |

**Recommendation: A.**

### How an import calls the inner APIs
1. **Validate the whole file first.** Required fields, lengths (`255` for references, titles and
   headings) and duplicate references. `400` with problem details, nothing written.
2. **Read the current rows once.** The unfiltered lists: control groups, controls and control
   parameters from the Control API; authorities, frameworks, files and the file's requirements from
   the Regulatory API. No new read endpoints are needed, as long as GRC-97's parameter list also works without `?controlId=`.
3. **Plan.** Match every item in the file to a row by its reference (see
   [Idempotency](#idempotency-and-versions)) and work out what to create and what to update. A change
   the inner API cannot make (a requirement whose parent moved) is a `409` listing the items, and
   nothing is written.
4. **Write.** Parents before children: groups, then controls, then enhancements, then parameters;
   requirements top-down. New ids come from the `Location` header, as for every `POST`. Updates use
   the existing `PUT` endpoints. Unchanged rows get no call.
5. **Answer `200` with a summary**: per entity, how many were created, updated and unchanged, plus the
   references that are in the database but not in the file (they are not deleted) and, for
   catalogs, the withdrawn controls skipped. `200` instead of `201` because an import is not a stored
   resource yet.

There is no transaction across HTTP calls. If an inner API fails half way, the response is `502`
and the rows written so far stay; running the same import again completes it, because the import
is idempotent. Rows written by an import get `createdBy` = the importing service's name
(`catalog-service`, `regulatory-ingestion-service`) until authentication exists, the same way the
console uses `admin-console`.

The first import of NIST SP 800-53 is about 2,600 `POST`s (20 groups, 1,014 controls, 1,600
parameters). Calls stay sequential at first; if GRC-98 finds the import too slow, parallel calls per
group (virtual threads) come before any bulk endpoint in the Control API.

The import is started with `curl` against the service in the sandbox. A console upload (through the
admin console service) is a later story.

### Later: the asynchronous pipeline
Figure 10.2 stores the original file in S3 and publishes `RegulationIngested`. The sandbox has no
SQS, SNS or S3 yet, so the first imports are synchronous. The parse, plan and write steps are one
service class; when the pipeline arrives, the endpoint stores the file in S3 (with its SHA-256, as
`files.s3_uri` and `files.sha256` in the target model), answers `202 Accepted`, and a queue listener
calls the same class. Nothing in the file format or in the mapping rules changes.

## OSCAL catalog to the control tables

### What the NIST catalog contains
Counted from `NIST_SP-800-53_rev5_catalog.json` in
[usnistgov/oscal-content](https://github.com/usnistgov/oscal-content/tree/main/nist.gov/SP800-53/rev5/json),
read on 2026-12-08 (catalog version 5.2.0, `oscal-version` 1.2.3, 10.4 MB):

| Item | Count |
|---|---|
| Groups (families, `class` `family`) | 20, none nested |
| Controls / enhancements | 324 / 872 (1,196) |
| Withdrawn (`props` `status` = `withdrawn`) | 24 controls, 158 enhancements |
| Imported (not withdrawn) | 1,014 |
| Parameters on imported controls | 1,600 (133 of them selections) |
| Statement text, flattened | 232 KB, at most 1,955 characters per control |
| Back-matter resources | 202 |

Most of the 10.4 MB are the SP 800-53A assessment parts (`assessment-objective`, `assessment-method`,
`assessment-objects`), which are not imported.

### Mapping
| OSCAL | Table and column | Rule |
|---|---|---|
| `group` | `control_groups` | Nested `groups` set `parent_group_id` |
| `group.props[label]` | `control_groups.group_ref` | `AC`; the OSCAL `id` when there is no `label` |
| `group.id` | `control_groups.oscal_group_id` | `ac` |
| `group.title` | `control_groups.title` | |
| `control` | `controls` | `group_id` from the enclosing group; `null` for controls directly under the catalog |
| `control.controls` (enhancements) | `controls.parent_control_id` | `AC-2(1)` under `AC-2` |
| `control.props[label]` | `controls.control_ref` | The `label` without a `class` (`AC-2`, `AC-2(1)`); the zero-padded and SP 800-53A labels are ignored; the OSCAL `id` when there is no `label` |
| `control.id` | `controls.oscal_control_id` | `ac-2`, `ac-2.1` |
| `control.title` | `controls.title` | |
| `control.parts[statement]` | `controls.statement` | Flattened, see below |
| `control.params` | `control_parameters` | See below |
| `control.status` prop `withdrawn` | (not imported) | See below |

### Statements
The statement part becomes plain text, one line per item, with the item's label first and two
spaces of indentation per level below the first. The statement's own `prose` (the lead-in before the
items, 66 controls have one) is the first line. Prose is kept as it is: its Markdown markup and the
parameter placeholders `{{ insert: param, <param id> }}`, which point at `control_parameters.param_ref`.
Rendering placeholders as `[Assignment: ...]` is a UI concern for later; keeping them loses nothing.

AC-2 becomes (shortened):

```text
a. Define and document the types of accounts allowed and specifically prohibited for use within the system;
b. Assign account managers;
c. Require {{ insert: param, ac-02_odp.01 }} for group and role membership;
d. Specify:
  1. Authorized users of the system;
  2. Group and role membership; and
  3. Access authorizations (i.e., privileges) and {{ insert: param, ac-02_odp.02 }} for each account;
```

Items nest up to three levels (`a.`, `1.`, `(a)`). Parts inside the statement other than `item` are
ignored (800-53 has none). A control without a statement part has `statement = null`.

### Parameters
| OSCAL | `control_parameters` column | Rule |
|---|---|---|
| `param.id` | `param_ref` | `ac-02_odp.01`, unique per control |
| `param.label` | `label` | Missing on the 133 selections |
| `param.guidelines[].prose` | `guidelines` | Joined with a blank line |
| `param.select.how-many` | `select_how_many` | `one` when missing, else `one-or-more` |
| `param.select.choice` | `select_choices` | In order; 71 choices contain a placeholder, kept as text |

The 800-53 catalog sets no `values` (organizations set them in profiles such as baselines), so
there is no default value column yet. All parameters are imported, including the aggregating ones
(`ac-1_prm_1`), because statements refer to them. In 3 places a statement refers to another control's
parameter; the placeholder stays as text.

### Kept and dropped
| Kept | Dropped for now | Where it goes later (target model) |
|---|---|---|
| Group and control `id`, `label`, `title`; the statement; parameters | `guidance` part | `controls.guidance_prose` |
| | SP 800-53A assessment parts | `controls.objective_prose`, `assessment_methods` |
| | `links` (`related`, `reference`, `required`) | `controls.related_controls` |
| | `links` `incorporated-into` and `moved-to` of withdrawn controls | With withdrawn controls |
| | Other `props` (`sort-id`, `implementation-level`, `contributes-to-assurance`), parameter `props` (`alt-identifier`, `aggregates`) | As needed |
| | `back-matter` resources, `metadata` (roles, parties, revisions) | Catalog API, when catalogs are stored |

### Withdrawn controls
Withdrawn controls and enhancements are skipped: they have no statement, only links to where their
content went. No withdrawn control has an enhancement that is still active, so skipping never
orphans a row. A control already in the library that a newer catalog withdraws is left as it is and
listed in the summary: it may have mappings. Marking it withdrawn needs a column (the target model's
`status`) and a story of its own.

## Regulation file format
The first format is a small GRaCe-GRC JSON file that mirrors the tables. Official sources (eCFR XML,
EUR-Lex Formex XML, PDF) are converted into it by a script or by hand; parsers for those formats can
come later and produce the same structure. Reusing the OSCAL catalog format for regulations was
considered: one parser for both, but a regulation's provisions are not controls, and the target model
already places regulatory files in a catalog's `back-matter` instead.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "GRaCe-GRC regulation file, format version 1",
  "type": "object",
  "required": ["formatVersion", "authority", "framework", "file", "requirements"],
  "additionalProperties": false,
  "properties": {
    "formatVersion": { "const": 1 },
    "authority": {
      "type": "object",
      "required": ["name", "jurisdiction"],
      "additionalProperties": false,
      "properties": { "name": { "$ref": "#/$defs/short" }, "jurisdiction": { "$ref": "#/$defs/short" } }
    },
    "framework": {
      "type": "object",
      "required": ["name"],
      "additionalProperties": false,
      "properties": {
        "name": { "$ref": "#/$defs/short" },
        "shortName": { "$ref": "#/$defs/short" },
        "citation": { "$ref": "#/$defs/short" }
      }
    },
    "file": {
      "type": "object",
      "required": ["title", "versionLabel"],
      "additionalProperties": false,
      "properties": {
        "title": { "$ref": "#/$defs/short" },
        "versionLabel": { "$ref": "#/$defs/short" },
        "sourceUrl": { "type": "string", "format": "uri" },
        "publicationDate": { "type": "string", "format": "date" }
      }
    },
    "requirements": { "type": "array", "items": { "$ref": "#/$defs/requirement" } }
  },
  "$defs": {
    "short": { "type": "string", "minLength": 1, "maxLength": 255 },
    "requirement": {
      "type": "object",
      "required": ["provisionRef"],
      "additionalProperties": false,
      "properties": {
        "provisionRef": { "$ref": "#/$defs/short" },
        "heading": { "$ref": "#/$defs/short" },
        "text": { "type": "string" },
        "children": { "type": "array", "items": { "$ref": "#/$defs/requirement" } }
      }
    }
  }
}
```

- **Parents are expressed by nesting** (`children`), not by references: a loop or a parent in another
  file cannot be written down, and the parent's id is known when the children are created.
- `provisionRef` is unique in the whole file, at every depth (checked by the service; JSON Schema
  cannot say it). It is the full citation, `164.308(a)(4)(i)`, not only `(i)`.
- A provision without `text` is a heading node (`164.308(a)(4)`). Coverage counts only the lowest
  level, so heading nodes need no mappings.
- `versionLabel` is required here, although the Files API makes it optional: it identifies the
  file on a second import.
- `formatVersion` lets the format change without breaking old files; unknown fields are rejected so
  that a typo fails instead of being ignored.
- The service validates with Jakarta Validation on records; the schema documents the format and is
  kept in the regulatory-ingestion-service repository.

Example (HIPAA Security Rule, shortened; the regulatory text is from 45 CFR 164.308, the file values are illustrative):

```json
{
  "formatVersion": 1,
  "authority": { "name": "U.S. Department of Health and Human Services", "jurisdiction": "US" },
  "framework": { "name": "HIPAA Security Rule", "shortName": "HIPAA", "citation": "45 CFR Part 164, Subpart C" },
  "file": {
    "title": "45 CFR Part 164, Subpart C",
    "versionLabel": "eCFR 2026-12-01",
    "sourceUrl": "https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C",
    "publicationDate": "2026-12-01"
  },
  "requirements": [
    {
      "provisionRef": "164.308",
      "heading": "Administrative safeguards",
      "children": [
        {
          "provisionRef": "164.308(a)",
          "text": "A covered entity or business associate must, in accordance with § 164.306:",
          "children": [
            {
              "provisionRef": "164.308(a)(4)",
              "heading": "Information access management",
              "children": [
                {
                  "provisionRef": "164.308(a)(4)(i)",
                  "heading": "Standard: Information access management",
                  "text": "Implement policies and procedures for authorizing access to electronic protected health information that are consistent with the applicable requirements of subpart E of this part."
                },
                {
                  "provisionRef": "164.308(a)(4)(ii)",
                  "heading": "Implementation specifications",
                  "children": [
                    {
                      "provisionRef": "164.308(a)(4)(ii)(B)",
                      "heading": "Access authorization (Addressable)",
                      "text": "Implement policies and procedures for granting access to electronic protected health information, for example, through access to a workstation, transaction, program, process, or other mechanism."
                    }
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

| File | Table | Rule |
|---|---|---|
| `authority` | `authorities` | Matched by `name` |
| `framework` | `frameworks` | Matched by `name` within the authority |
| `file` | `files` | Matched by `versionLabel` within the framework |
| `requirements` | `requirements` | Matched by `provisionRef` within the file; `children` set `parent_requirement_id` |

## Idempotency and versions
Every item is matched by its reference, never by its text. Importing the same file twice reads the
lists, finds every row unchanged, and writes nothing.

| Entity | Matched by | Found and different | Not found | In the database, not in the file |
|---|---|---|---|---|
| Authority | `name` | Used as it is (the console edits authorities) | Created | n/a |
| Framework | authority + `name` | Used as it is | Created | n/a |
| File | framework + `versionLabel` | `title`, `sourceUrl`, `publicationDate` updated | Created | n/a |
| Requirement | file + `provisionRef` | `heading`, `text` updated; a different parent is a `409` (the Regulatory API cannot move a requirement) | Created | Kept, listed in the summary |
| Control group | `group_ref` | `title`, parent, `oscal_group_id` updated | Created | Kept, listed |
| Control | `control_ref` | `title`, `statement`, group, parent, `oscal_control_id` updated | Created | Kept, listed |
| Parameter | control + `param_ref` | `label`, `guidelines`, selection updated | Created | Kept, listed |

- An import never deletes: a row missing from the file may have mappings, and deleting a parent
  with children is refused anyway.
- `group_ref` and `control_ref` are unique in the whole library. A control entered by hand with the
  same reference (`AC-2` in the README examples) is adopted by the import and updated.
- Files have no unique constraint on `versionLabel`; the import enforces it. A database constraint
  is an open question.

### A new catalog version
NIST SP 800-53 5.2.0 followed by a later 5.x: the import matches by reference and updates the
library in place. The library holds one version of each catalog; new controls are created, changed
statements are updated, newly withdrawn controls are listed and left. Mappings stay valid because
control ids do not change. History (which statement a mapping was approved against) comes with the
target model's `controls.version` and `catalog_control.control_version`, not with this import.

### A new regulation version
A file is one published version of a framework, so a different `versionLabel` creates a new file
with its own requirement tree. The old file, its requirements and their mappings stay. Carrying
mappings over to the new version is later work (the target model's `files.supersedes_file_id`, and
the regulatory engine proposing mappings for the new file). Correcting a mistake in a converted file
keeps the same `versionLabel` and updates the requirements in place.

## Review status
GRC-95 and GRC-96 add `status` (`PENDING`, `APPROVED`, `REJECTED`) to controls and mappings,
`APPROVED` by default.

- **Imported controls are `APPROVED`.** The import sends `status = APPROVED` explicitly, so a change
  of default does not change imports. The catalog is the published text of a standards body; review
  in Figure 10.2 is for what the regulatory engine proposes, not for NIST's wording. Importing 1,014
  controls as `PENDING` would make reviewers click through text they cannot change.
- **A second import never changes a status**: `PUT` does not touch it (GRC-95), so a control a
  reviewer rejected stays rejected.
- **Requirements have no status yet.** A structured file is parsed, not guessed. The target model's
  `requirements.status`, `extraction_method` and `extraction_confidence` arrive with AI extraction
  from unstructured files, which needs review.
- **Imports create no mappings.** Mappings come from the regulatory engine as `PENDING` (Figure 10.2,
  step 3) or from a person in the console as `APPROVED`.

## Size and the dashboard read model
`GET /api/dashboard` returns everything in one call, and the UI calls it again after every write.

| Content | Raw | Gzip |
|---|---|---|
| NIST SP 800-53 control library (1,014 controls, statements included, no mappings) | about 0.5 MB | about 0.1 MB |
| One regulation | unknown; HIPAA Security Rule is small, DORA larger | |

The library figure is an estimate: the dashboard's control shape built from the catalog with the
flattening above, not a measurement. The in-memory assembly in admin-console-service is cheap at this
size; the cost is in transfer, JSON parsing and rendering, repeated after every edit.

GRC-100 measures, with the catalog and one regulation loaded in the sandbox:
- the response size, raw and gzip
- the time of `GET /api/dashboard` in admin-console-service (median and slowest of 20 warm calls),
  and of each of the seven upstream lists
- in the browser: the time from a write to the updated page (reload included), on the control
  library page and on the file page

If the numbers are too high, in this order:
1. Turn on response compression in admin-console-service (`server.compression.enabled`; off by
   default in Spring Boot).
2. Leave `statement` and `text` out of the tree and read them on the control and requirement pages.
3. Split the read per page (for example a regulatory tree and a control library), as GRC-100 proposes.

The dashboard sorts controls by `controlRef` as text, so `AC-10` comes before `AC-2` and `AC-2(10)`
before `AC-2(2)`. A number-aware sort in `DashboardMapper` (for `controlRef`, `groupRef` and
`provisionRef`) is needed before the catalog is usable; no column is required.

## Model changes
Changes to the [basic model](../../data-model/README.md#basic-model-built-first), all in the Control
API's schema:

| Table | Change | Story |
|---|---|---|
| `control_groups` | `oscal_group_id`, optional, unique when set | New, or part of GRC-97 |
| `controls` | `oscal_control_id`, optional, unique when set | New, or part of GRC-97 |
| `controls` | `status` | GRC-95 |
| `control_parameters` | New table: `control_id`, `param_ref`, `label`, `guidelines`, `select_how_many`, `select_choices` | GRC-97 |
| `control_mappings` | `status` | GRC-96 |

The target model's `oscal_param_id` becomes `param_ref`, the same `*_ref` naming as the other
references; a parameter has no other citation. `select_choices` is a `text[]` with `select_how_many`
beside it, instead of the target model's single `jsonb` column, so the entity stays a plain record.

## Follow-up stories
- catalog-service: shared workflows, release and image (as GRC-53 did for control-api), and a Control
  API client
- Sandbox: catalog-service with `CONTROL_API_URL` (as GRC-79)
- control-api: `oscal_group_id` and `oscal_control_id` (unless folded into GRC-97)
- admin-console-service: number-aware sort in `DashboardMapper`
- Figure 10.1 shows the Catalog service to Control API edge (done in this change)

## Open questions
1. **catalog-service setup cost.** Accept the three set-up stories above, or import through a
   control-api endpoint (option B) now and move it later?
2. **First regulation:** HIPAA Security Rule (US federal text, already the
   [end-to-end trace](../../architecture/end-to-end-trace.md) example, small) or DORA?
3. **`oscal_*_id` columns:** a new story, or part of GRC-97?
4. **A unique constraint on `files (framework_id, version_label)`**, or only the import's check?
5. **Provenance of the catalog itself:** record which catalog version was imported (title, version,
   SHA-256), for example as a file of an "NIST" authority and an "SP 800-53" framework, or wait for
   the Catalog API?
6. **NIST SP 800-53 as controls or as a framework.** The end-to-end trace shows the organization's
   own controls with 800-53 as related controls. Importing 800-53 into the control library (GRC-98)
   makes it the library itself. Is that the intent for now, with the organization's controls added
   beside it later?

## Assumptions
- OSCAL 1.1.x and 1.2.x catalogs use the same elements for everything imported here (`groups`,
  `controls`, `parts`, `params`, `props`); the importer accepts both. Checked against the 1.2.3 file
  only.
- The 10.4 MB body is sent as `application/json`, not as multipart (whose default limit in Spring Boot
  is 1 MB). The JSON parser's read limits are to be checked in GRC-98.
- Spring Data JDBC maps `text[]` to a `List<String>` on PostgreSQL without a custom converter; to be
  checked in GRC-97.
- Sequential calls are fast enough for a first import of about 2,600 rows; GRC-98 records the time.
- The size of a full regulation is not known yet.

## Related
- [Project 1 architecture and processing flow](README.md)
- [Data model](../../data-model/README.md)
- [ADR 0006: controls database schemas](../../adr/0006-controls-database-schemas.md)
- [ADR 0007: imports run in the service that reads the format](../../adr/0007-imports-run-in-the-service-that-reads-the-format.md)
