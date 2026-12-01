# Storage and retrieval

<!-- at-a-glance -->
> **In 30 seconds:** Every record the gateway keeps in MongoDB, with its fields, who writes it and the rules it must follow (metadata fields, append-only logs). Chroma holds the searchable passages; S3 holds the original files.
>
> **Read this when:** you add or change a record, wonder where a piece of data lives, or need the exact fields of one.
>
> **Deeper:** the guide `.local-docs/repo-guide/08-data-stores.md` (beginner version, local only) and `server/src/models/` (the code).

**Contents**

- **Field work**
  - [Assessments and capture sessions](#assessments-and-capture-sessions)
  - [Client insights (CP-29)](#client-insights-cp-29)
  - [Client intakes and client documents (CP-23)](#client-intakes-and-client-documents-cp-23)
  - [Observations](#observations)
  - [Site walks (CP-22)](#site-walks-cp-22)
  - [Pre-survey checklists (CP-30)](#pre-survey-checklists-cp-30)
- **The report**
  - [Report sections (GN-01)](#report-sections-gn-01)
  - [Drafting runs (GN-13)](#drafting-runs-gn-13)
  - [Review audit log (RV-02)](#review-audit-log-rv-02)
  - [Report section versions (RV-08, RV-06)](#report-section-versions-rv-08-rv-06)
  - [Report comment threads (RV-03)](#report-comment-threads-rv-03)
  - [Ask conversations (AS-01, AS-03)](#ask-conversations-as-01-as-03)
  - [Proposed text (AS-04)](#proposed-text-as-04)
  - [Opportunities for Improvement (GN-05)](#opportunities-for-improvement-gn-05)
- **Knowledge base**
  - [Knowledge documents (IN-01, KB-01, IN-07)](#knowledge-documents-in-01-kb-01-in-07)
  - [Knowledge gap requests (CB-07)](#knowledge-gap-requests-cb-07)
- **People and settings**
  - [User accounts](#user-accounts)
  - [Role permissions (F-05)](#role-permissions-f-05)
  - [Notifications](#notifications)
  - [My preferences (CB-05)](#my-preferences-cb-05)
  - [Source priority (RT-04)](#source-priority-rt-04)
  - [User settings (CP-35)](#user-settings-cp-35)
- **AI use and chat**
  - [AI-call usage (EV-03)](#ai-call-usage-ev-03)
  - [Saved chats (CB-03)](#saved-chats-cb-03)
<!-- /at-a-glance -->

- MongoDB stores application records: sites, assessments, capture sessions, observations, report section drafts, the review audit log and user accounts.
- AWS S3 stores original uploaded files.
- Chroma stores anonymised chunk text, vectors, and citation/filter metadata. Chroma replaces the planned Atlas Vector Search role.

Ingestion and RAG connect to one Chroma database. `CHROMA_MODE=local` uses
the local HTTP server; `CHROMA_MODE=cloud` uses Chroma Cloud with
`CHROMA_API_KEY`, `CHROMA_TENANT`, `CHROMA_DATABASE`, and `CHROMA_CLOUD_HOST`.
See [team setup](../devguides/COHERE_CHROMA.md#shared-chroma-cloud-for-the-team). Docker persists its data in
`chroma-data:/data`; `docker compose down` keeps it, `down -v` deletes it.
The Chroma server and Python HTTP clients are pinned to 1.5.5.

### Choosing the vector store: Chroma or Qdrant (QD-01)

`VECTOR_STORE` picks the store for both services: `chroma` (the default) or `qdrant`. Any
other value stops the service at its first search or write; it never falls back to the other
store. Qdrant reads `QDRANT_URL` (a local server, `http://localhost:6333`, or a Qdrant Cloud
cluster) and `QDRANT_API_KEY` (blank for a local server). Compose sets `QDRANT_URL` to
`http://qdrant:6333` for its containers.

- **Same calls, no caller changes.** `vector_collection()` in each service's
  `retrieval_config.py` returns Chroma's collection or a `QdrantCollection`
  (`app/qdrant_collection.py`, the same file in both services), which answers Chroma's
  `get`, `query`, `upsert`, `update`, `delete` and `count` with Chroma's result shapes.
- **Passages.** One Qdrant point per passage: its id is a uuid5 of the Chroma id (Qdrant ids
  must be numbers or UUIDs), its vector the same 1,024-dimension Cohere vector, and its payload
  the passage's metadata plus `_id` (the Chroma id) and `_document` (the text). The collection
  has the same name as in Chroma and cosine distance; it is checked (and made if missing)
  once per process. Keyword search sorts a document's passages by `position`, since Qdrant
  returns them in id-hash order rather than the order they were indexed.
- **Filters.** Chroma `where` filters are translated (`$and`, `$or`, `$eq`, `$ne`, `$in`,
  `$nin`, `$gt`, `$gte`, `$lt`, `$lte`). As in Chroma 1.5.5, `$ne` and `$nin` also match a
  passage that lacks the key, so passages indexed before the `status` label existed stay
  searchable; a document with Unconfirmed details is still hidden by its `needs_review`
  status. An operator it can't translate raises an error rather than being skipped. The label
  fields search filters on (`doc_id`, `status`, `source_type`, `jurisdiction`,
  `facility_type`, `section`, `position`) are indexed, since a Qdrant Cloud cluster in strict
  mode refuses a filter on a field with no index.
- **Distances.** Qdrant's score is the cosine similarity; the adapter returns 1 − score,
  which is Chroma's cosine distance, so `MAX_STANDARD_DISTANCE` and `RANK_BAND` keep their values.
- **Status.** `GET /index/status` on the ingestion service lists the store, the collection,
  the passage count and each document's passages by status.
- **Moving the passages.** `scripts/migrate-chroma-to-qdrant.py` copies every passage with its
  vector (no re-embedding), 300 per read, and prints both counts. It only reads Chroma and is
  safe to run twice. `rag-service/eval/vector_parity.py` compares both stores' top 5 passages
  on a 25-question golden set (20 chat questions, 5 section drafts).
- **Parity, 25 Nov 2026** (7,513 passages copied in 25 s; a second run changed nothing): mean
  top-5 overlap 91.2% (pass is 90%). 22 questions matched 4 or 5 of 5; three matched 2 of 5
  (lithium-ion batteries, smoking policy, the hot work draft). For those three an exact
  (brute-force) search agreed with Qdrant 5 of 5 and with Chroma Cloud 2 of 5: the gap is
  Chroma Cloud's approximate index (SPANN), not the copy. `MAX_STANDARD_DISTANCE` and
  `RANK_BAND` keep their values, as both stores measure the same cosine distance.
- **Compose and Qdrant Cloud.** Containers use `QDRANT_DOCKER_URL` (default
  `http://qdrant:6333`); set it to the cluster's URL to reach Qdrant Cloud from Docker.
- **Re-running the migration after deletes in Chroma** leaves the deleted passages in Qdrant,
  so the counts differ and the script exits 1. Delete the Qdrant collection and run it again.
- **Switching back** is `VECTOR_STORE=chroma`; nothing is deleted from either store. The
  Qdrant free tier (1 GB RAM, 4 GB disk, one node) holds our 7.5k passages (about 31 MB of
  vectors). See DECISIONS 2026-11-25.

Both services read the root `.env` locally and process environment in Docker:
`COHERE_API_KEY`, `EMBEDDING_MODEL=embed-v4.0`, `CHROMA_HOST`, `CHROMA_PORT`,
and `CHROMA_COLLECTION`. RAG also uses `RERANK_MODEL=rerank-v3.5`.
Embeddings use 1024 float dimensions and cosine distance. The actual collection
name is `<CHROMA_COLLECTION>_<EMBEDDING_MODEL>_1024`; switching models selects a
new collection and requires re-indexing. Do not point at an existing collection
containing vectors from another model. Reranker changes do not require re-indexing.

`POST /index` accepts 1–96 already anonymised chunks, each with a unique stable
`id`, nonblank `text` (at most 8,000 characters), and `metadata`:
`document_id`, `source_type`, `jurisdiction`, `facility_type`, `section`,
`effective_date`, and positive integer `page`. Use document/version/chunk IDs to
avoid collisions. Upsert makes retrying identical IDs safe; it does not remove
old IDs when a document is revised or shortened. Document replacement/deletion
must be implemented with the future raw-file ingestion lifecycle.

`POST /retrieve` embeds the query, searches up to 20 candidates, and returns up
to 5 Cohere-reranked results with ID, text, metadata, vector distance, and relevance
score. An absent/empty collection returns no results; dependency failures propagate
as errors rather than pretending retrieval succeeded. An optional `filters`
object (`source_type`, `jurisdiction`, `facility_type`) narrows the search:
`source_type` matches exactly, and `jurisdiction` and `facility_type` match the
value or `all`. Without filters it searches the whole collection (KB-01; RT-01
extends this for site applicability).

The current direct endpoints are for local development with synthetic or already
anonymised text. Raw-file parsing, automatic anonymisation, gateway auth, and
per-user evidence filtering are not implemented. Compose binds Chroma and these
Python service ports to loopback; do not expose them publicly as-is.

## Assessments and capture sessions

`assessments` holds a unique `reference` (the report ID shown in the UI, e.g.
`RPT-2026-0411`), a `site` reference, `surveyType`, optional
`siteVisitDate`, `siteVisitEndDate` (the last day of a visit over several days,
CP-23) and `reportDueDate`, optional `siteContacts` (`[{ name, role? }]`, who to
meet at the site, CP-23), and `engineer`: the assigned engineer's user ID
(one per assessment; RV-11: may be an admin, and is changed only by `POST /api/assessments/:reference/reassign`).
The engineer's name is read from their account, so a rename shows everywhere.
Its client is read through its site (CP-17); an assessment saved before then
also keeps the `client` name typed on it, unused once its site is migrated.
Extend it rather than creating a parallel assessment schema.

`surveyType` is one of three visit types (CP-23, `VISIT_TYPES` in
`assessment.model.ts`), checked by the server whenever an assessment is created or
edited:

| Visit type | Means |
| --- | --- |
| `First survey` | The site has never been surveyed by us. |
| `Resurvey` | A periodic re-survey of a site surveyed before. |
| `Follow-up visit` | A short visit to check the recommendations of an earlier survey. |

The meanings are ours, from the sample reports and the template cover; to be
confirmed with Marsh. The rule (AC17): a site with no earlier assessment, in
the database or earlier in the same request, must start with a `First survey`,
so `Follow-up visit` is refused there (`sites.<n>.assessments.0.visitType`).
Before CP-23, `surveyType` held `Property risk survey`, `Business interruption`
or `Natural hazard review`. Those are still read until `npm --prefix server run
migrate:visit-types` converts them: a Property risk survey becomes the site's
`First survey` when no assessment there came before it (by visit date, else when
it was made) and a `Resurvey` otherwise; Business interruption and Natural hazard
review become `Resurvey`; any other value is left as it is. It is safe to run
more than once (a converted assessment is skipped).

`POST /api/assessments` creates one client's sites and assessments together
(CP-23): `client` (a listed `{ id }`, or a new `{ name, division? }`) and `sites`,
each a listed site (`id`, with `copyLocations`) or a new one (`name`, `address`,
`jurisdiction`, `facilityType`, all required), with at least one `assessments`
entry each (`visitType`, optional `siteVisitDate`, `siteVisitEndDate`,
`reportDueDate`, `siteContacts`). Every site and assessment has a `ref` (e.g.
`site-1`), unique in the request, so a document can be placed under it before it
has an id. Each `assessments` entry takes an `engineerId` (RV-11), honoured only
with `assessments:assign`: for a knowledge admin it is required and must be an
active account (400 naming `sites.i.assessments.j.engineerId`); for anyone else it
is ignored and the signed-in user is the engineer. An engineer who is not the
creator gets an `assessment_assigned` Inbox item. The end date must be on or after the visit date, and the report due
date too. A listed site of another client is refused, as is a new site named like
one the client has, ignoring case, or two new sites of one name in the request
(CP-17). On a listed site each assessment starts with a copy of the locations of
the site's latest assessment not archived, whatever its status (latest by visit
date, then creation), each with a new `_id`, unless `copyLocations` is `false`; no
observations are copied. The body is validated with Zod and then against the
records, before anything is written; a 400 returns `{ error, fields }`, where
`fields` maps each invalid path (e.g. `sites.0.assessments.1.visitType`) to its
first problem. The answer is 201 `{ clientId, assessments }`. `jurisdiction` is a
two-letter code (`SG`, `MY`, `UK`, …) because retrieval filters on it. The server
allocates the reference `RPT-<year>-<nnnn>` and the site code `SITE-<nnnn>` from
atomically incremented `counters` documents (`assessment:<year>`, `site`),
skipping any code already in use, such as a seeded one. Dev and test MongoDB are
standalone servers without transactions, so ids are chosen first and a create
that fails part-way removes what it made (its assessments, its new sites, and
the client when it added it), from the form or from a client intake, so nothing
is left half created and a retry starts clean.

`clients` (CP-17) holds the clients the firm surveys for, each with a `name`
(up to 200 characters) and a unique `key`: the name lowercased with its spacing
tidied, so "Northgate  Logistics" and "northgate logistics" are one client. A
client may also have a `division` (up to 200 characters, CP-23), e.g. "Cold chain":
set when the client is first created and returned by `GET /api/clients` and the
client page (`null` when none).
Every engineer sees every client. A site belongs to one client through its
`client` reference; one client has many sites, and a site many assessments,
one per visit. Creating an assessment with a new client name finds the client
by key, or adds it with the name as typed (and its division). `GET /api/clients` lists every
client in name order with its number of sites, and `GET
/api/clients/:id/sites` a client's sites in name order, each with its latest
assessment not archived (`reference`, `siteVisitDate`, and the `locations` and
`buildings` a new assessment would copy); 404 for an unknown client. Both need
`assessments:edit`, and both leave out removed sites (CP-18), and clients with
no listed site. Assessments list with `clientId` (null for a site not yet
migrated), `site.change` (see "Managing a client and its sites" below) and
`site.removed`. Sites saved before CP-17 have no `client` until `npm --prefix server run
migrate:clients` links each to a client made from its assessment's `client`
text: names matching by key become one client, spelt as first found, and sites
are never merged. It is safe to run more than once, and leaves a site with no
assessment (the health check's `SYN-SG-001`) unlinked. The assessment's
`client` text stays as it was saved; it is shown only while its site has no
client.

`capture_sessions` records each on-site capture for an assessment, with
`status` `active` or `ready_for_generation` (set by CP-14). A partial unique
index on `assessment` where `status: 'active'` allows at most one active
session per assessment, so concurrent requests cannot start two. Completed
sessions fall outside the index and are kept as history.

`POST /api/assessments/:reference/capture-session` returns the active session
(200) or starts one (201), together with the assessment's reference, client and
site for the capture screen. Assessments are addressed by `reference`, the ID the
client already holds, not by ObjectId. An unknown reference returns 404. The
gateway requires authentication and the `assessments:edit` permission.

An assessment's status is stored only once a report exists: `reportStatus` is
`draft`, `under_review` or `finalised`, set by the generation and sign-off
stories. Before that it is derived from the latest capture session rather than
copied onto the assessment, so there is one source of truth:

| Status | Comes from |
| --- | --- |
| `not_started` | no capture session |
| `capturing` | latest session `active` |
| `ready_to_generate` | latest session `ready_for_generation` |
| `draft` / `under_review` / `finalised` | `reportStatus`, which wins when set |

`locations` lists the places on site the engineer records observations in, as
the engineer adds them during capture (CP-15), organised by building and level
(CP-16). Each has an `_id`, a `name` (up to 100 characters), an optional
`building` (up to 100) and an optional `floor` (up to 40, shown as Level),
plus a `key`. A location is either in a building, with a `building` and
optionally a `floor` (none means the whole building, e.g. its facade), or
elsewhere on site (roads, car parks, a guardhouse, a sprinkler tank), with a
`name` only. One saved before CP-16 may have a `floor` but no `building`; the
picker lists it under Building not recorded until it is edited into a
building. The `key` is the lowercased name and floor, `name|floor`, with
`|building` added only when there is one, so keys saved before CP-16 still
match. They are embedded because the list is short and always read with its
assessment. `POST /api/assessments/:reference/locations` (JSON `name`,
`building`, `floor`) returns 201, 400 `{ error, fields }` (also for a `floor`
without a `building`), 404, or 409 with `fields.name` when the same name,
level and building is already listed; matching on `key` in the same update
keeps two taps from adding it twice. A building or level that differs from
one already listed only in case is saved in the listed spelling, so "block a"
joins "Block A". A level the gateway recognises is saved in its standard
spelling (`standardLevel`): "L2", "lvl 2" and "2nd floor" are Level 2, "B1"
Basement 1 and "GF" Ground, so shorthand never splits a level in two; any other
name, e.g. Podium, is kept as given. The client asks before saving one of those
(see the design system). `GET` on the same path lists them in the order they were
added; the client groups them. Adding one needs no capture session. `PATCH
/api/assessments/:reference/locations/:id` (the same JSON) changes a location in
place, so every observation saved there follows it: 200 with the location, 400,
403 for anyone but the assessment's assigned engineer, 404, or 409 once the
assessment is archived or when another location already has those details. A
report draft keeps the location as it was drafted from in its `evidence`, so a
changed one counts in `changesSinceDraft`. `DELETE
/api/assessments/:reference/locations/:id` removes one added by mistake: 204,
404, or 409 while any observation is saved there, so no observation loses its
location; editing an observation's tags (CP-06) moves it elsewhere. `npm --prefix server run seed`
gives `RPT-2026-0411` eight sample locations, in two buildings and elsewhere on
site, when it has none.

Where a report names a location (drafting `evidence`, Appendix A captions,
the photo reading's prompt), `locationText` in `location.service.ts` words it
most specific first: "Staircase, Level 2, Block A". A location without a
building reads "Pump room, B1", exactly as before CP-16, so drafts made
before it still compare equal. Section 1 names each building, then each place
elsewhere on site.

`appendixPhotos` (GN-07) is Appendix A's photos in report order: each a
`photo` (the `_id` of one of the assessment's observations' photos) and the
`caption` shown under it (up to 200 characters). Embedded for the same reason
as `locations`. `GET /api/assessments/:reference/appendix` returns `{ selected,
available }`: the chosen photos with their details and caption, leaving out any
whose observation was deleted since, and every photo of the assessment's
non-deleted observations (`photoId`, `observationId`, `name`, `url`,
`location`, `category`, `note`, `selected`). `PUT` on the same path (JSON
`photos: [{ photoId, caption }]`, assigned engineer only) replaces the list:
200 with the same shape, 400 for a photo not the assessment's, one given
twice, or a caption over 200 characters, 403, 404, 409 archived. The export
(EX-01) is to read it. A photo's mark (CP-10) is not shown here or in the
export: it is for the AI reading only, so the report shows photos as taken.

`riskQuality` and `lossEstimates` (GN-03) are Sections 4 and 5's figures, typed
by the engineer in Review; every score, rating and loss is computed from them
on read, never stored, and never written by the LLM.
- `riskQuality`: `categories`, the seven main categories in template order,
  each `{ category, current, potential }` (0-10, one decimal, or `null` while
  not entered; potential >= current), `benchmarks` (GN-12: `{ client, peerGroup }`,
  Marsh's Client Score and Occupancy Peer Group Score for RQR Score Benchmarking,
  0-100, one decimal, or `null`; typed by the engineer, kept when a save omits
  them), `proposal` (GN-03 addendum, see below), and `updatedAt`. Rules in
  `risk-quality.service.ts` (equal weights, provisional until Marsh's Global
  Risk Quality Rating spreadsheet arrives; version `rqr-provisional-equal-v1`).
- `riskQuality.proposal` and `lossEstimates.proposal` (GN-03 addendum, Mixed): the
  model's latest proposed figures, `{ categories }` or `{ levels }`, each figure with
  its `reason` and `citations`, plus `provenance`, `proposedAt` and `proposedBy`.
  Written only by `figure-proposal.service.ts`; never read by `rate()` or
  `estimate()`, so no rating or loss is computed from it. Shown while `proposedAt` is
  after the figures' `updatedAt`: any save confirms it, and it stays on record.
- `lossEstimates`: `inputs` (Mixed, checked by `lossEstimatesSchema` before
  saving: `currency`, `dateOfValues`, `indemnityMonths`, the `pd` and `te`
  value rows `{ key, item, value }`, and `levels` I-III each with `pd: [{ key,
  percent }]` and `te: [{ key, months, percent }]` naming value rows by key,
  plus optional `damageRows: [{ key, item, value, percent }]` for independent
  property damage items per level. When absent, legacy site-value rows are used;
  an explicit empty list stays empty and its PD total is `null`)
  and `updatedAt`. Rules in `loss-estimate.service.ts` (`le-v1`): PD loss =
  value x % damage; BI loss = value x months / indemnity months x % impacted;
  a missing input leaves its row and totals `null`, never 0.
`GET`/`PUT /api/assessments/:reference/risk-quality` and `/loss-estimates`
read and replace them (PUT: assigned engineer only; 400 invalid, 403, 404, 409
archived), returning the inputs with the computed `result` and `updatedAt`.

`GET /api/assessments` returns assessments assigned to the authenticated risk
engineer's user ID; knowledge admins receive all assessments. The derived status
and sort order (most recent site visit first) are unchanged. Site/client/report-ID
search and status filtering happen in the browser. The create form no longer
assigns an engineer (CP-23): an engineer's new assessments are their own, and
admins assign under RV-11.

`PUT /api/assessments/:reference` corrects an assessment's own details (RV-10
AC10): its visit type (`surveyType`, one of the three above, or its saved older
type left unchanged, so an assessment not yet migrated can still be edited) and its site visit,
last survey day (`siteVisitEndDate`, CP-60) and
report due dates, with the same validation as creating one (AC11). A date left out or sent empty is
cleared, so a caller sends all three; the calendar's Reschedule and Edit details both do. The engineer, client and site are not editable: they stay as the
assessment was created (CP-17 AC8). The site's details and its client's name
change for all their assessments at once, through `/api/sites` and
`/api/clients` (CP-28, below); a `site` sent here is ignored. A new site's
facility type must be one of the nine the forms offer (`FACILITY_TYPES`, as
knowledge documents are labelled; 400, `site.facilityType`). A date left empty is cleared. Only the assigned engineer
can edit (403 otherwise), and not once it is archived (409).

### Managing a client and its sites (CP-18, CP-28)

A site gains `formerNames` and `formerAddresses` (what it was called and where
it was before a correction, absent until one), `edited: { at, by }` (its latest
correction) and `removed: { at, by, withClient }` (present only while removed;
`withClient` when it went with its client). A client gains `formerNames` and
`edited`. The former names are for masking only (see privacy.md): each is
kept once, whatever its case or spacing, and the current name is never among
them. A client is not marked removed: it counts as removed once it has no
listed site.

"Mine" is the rule for every change: every assessment the client or site has,
archived or not, is assigned to the signed-in engineer now, and none has
`reportStatus: 'finalised'`. Removing also needs every one archived. An
assessment with no engineer is no one's. A removed client or site can't be
changed until it is restored.

| Route | Does |
| --- | --- |
| `GET /api/clients/:id` | The client page: `{ id, name, edited, removed, rename, remove, removedWithClient, restore, sites }`, each of `rename`, `remove` and `restore` an `{ allowed, reason }`, and `sites` the engineer's sites at the client (removed ones too), in name order, each with its details, `edited`, `removed`, `removedWithClient`, `nameTaken` (removed, and another listed site now has its name), `assessments` (all of them, archived or not), `change`, `remove`, `restore` and `visits`: the engineer's own `{ reference, siteVisitDate, status }`, newest visit first. 403 when the engineer has no assessment for the client, 404 unknown |
| `PUT /api/clients/:id` | Renames it: JSON `name` (200 characters, tidied as clients are matched). 204, or 400 a name another client has (`fields.name`), 403 not all mine, 404, 409 finalised or removed |
| `POST /api/clients/:id/remove` | Removes all its listed sites as one batch (`removed.withClient`). 204, or 403, 404, 409 not all archived, finalised, or already removed |
| `POST /api/clients/:id/restore` | Restores that batch, one site at a time: 200 `{ restored, nameTaken }`, naming any held back because another listed site now has its name. 403, 404, 409 none removed with it |
| `PUT /api/sites/:id` | Corrects a site's `name`, `address`, `jurisdiction` and `facilityType`, validated as a new site's, for every assessment at it. A changed facility type must be one of `FACILITY_TYPES`; an older one unchanged is kept. 204, or 400 a name the client already has or a facility type off the list (`fields.name`, `fields.facilityType`), 403, 404, 409 finalised or removed |
| `PUT /api/sites/:id/map` | One change (CP-26): `{ coordinates }`, or `{ block, point }`, either value `{ lat, lng }` or null to remove. One at a time, so engineers pinning different blocks can't erase each other's pins. Any engineer with an assessment there, since a pin changes no report. 204, or 400 naming the field, 403, 404, 409 removed |
| `GET /api/sites/map-config` | The Google Maps browser key, `{ key }`, null when none is set. Any signed-in user (CP-26) |
| `POST /api/sites/:id/remove` | Removes it. 204, or 403, 404, 409 not all archived, finalised, or already removed |
| `POST /api/sites/:id/restore` | Restores it, renamed when JSON `name` is given. 204, or 400 when another listed site of the client has the name it would have (`fields.name`), 403, 404, 409 not removed |

A site may have `coordinates` and `blockPins` (CP-26), shown on the Overview's
Geolocation card. They sit on the site, not a visit, because buildings don't move:
each pin's `key` is its block's lowercased name, so a later visit's "Block A" finds
it. Blocks only, never levels or rooms. Neither field reaches a report or an AI call.
A location may have its own `coordinates` (CP-26), saved by the engineer. The first
saved in a block adds that block's pin if it has none, changing them moves it, and
later visits copy them
with the locations. They reach no report or AI call either. Sending them needs the
assigned engineer; `coordinates: null` on `PATCH` clears them, and leaving it out
keeps them.

A site may also have `geocode: { address, found, lat, lng, at }` (CP-62): where its address was
found on the map, for its weather. The gateway writes it the first time the site's weather is read,
and only while the site still has that `address`; `found: false` (no `lat`, `lng`) when the
geocoder knew no such place, or only its country or state, so the same words aren't looked up
again. A corrected address no longer matches `geocode.address`, so it is looked up afresh. It is
kept apart from `coordinates`, which only an engineer sets and which win over it. Neither reaches a
report or an AI call. `GET /api/assessments/:reference/weather` (`assessments:view`) answers the
site's weather; see docs/areas/services.md, "Site weather".

Site routes go by the site's own id, so a site with no client yet can be
corrected. A removed site's name doesn't stop a new site taking it (a
colleague can't see the removed one); a restore then needs a new name.
`POST /api/assessments` refuses a removed site (400, `sites.<n>.id`), and a removed
client's name typed there finds it again. `POST
/api/assessments/:reference/restore` restores the assessment's removed site
with it, or refuses (409) while another listed site has that site's name.
Observations keep the `jurisdiction` and `facility_type` they were saved with.
The list's `site.change` (`{ allowed, reason, assessments }`) says whether the
Overview offers Edit site, and how many assessments its confirm step names.
`npm --prefix server run seed` gives MRE-0001 two Northgate sites of their
own (`SYN-UK-TPD`, `SYN-UK-GOS`) beside the shared Tilbury.

`POST /api/assessments/:reference/archive` archives an assessment (RV-10 AC8), a
soft delete: it sets `archivedAt`, and nothing the assessment holds is removed.
Only its assigned engineer can archive it (403 otherwise), once (409 the second
time). An archived assessment lists with status `archived`, which the work list
shows only under the Archived filter, and refuses a new capture session (409).
`POST /api/assessments/:reference/restore` (AC9) clears `archivedAt`, with the same
rules (assigned engineer only; 409 when it is not archived). The `reportStatus` and
capture sessions were kept, so the assessment returns with the status it had.

## Client insights (CP-29)

The client page's Insights tab. Nothing new is stored for its figures: they are
counted on read by `client-insights.service.ts` (rules `insights-v1`) from the
assessments, observations, accepted OFIs and Section 4 scores above. No model is
asked for them.

`GET /api/clients/:id/insights` (`assessments:edit`; 403 with no assessment for
the client, 404 unknown, as the client page) returns:

- `totals`: sites, assessments, observations, uncategorised, Critical, High,
  accepted OFIs, those at Priority 1 or 2, late reports and the latest one.
- `byCategory` and each site's `cells`: observations per COPE category in
  C-O-P-E order, then not categorised (`category: null`), each with its
  Critical and High counts. An observation filed under two categories counts in
  both.
- `sites`, worst first: Critical findings, then Priority 1 OFIs, then rating
  (unrated last), then Critical and High together, then name. Each has its
  `reasons` (the words and tone of each chip), its `rating` (null until all
  seven Section 4 scores are entered, never a guess), its `visits` (oldest
  first) and `change` (Critical and High findings, first visit against latest).
- `findings`, at most three: the most common category (only with five or more
  observations and no tie), the site that got worse the most, the one that
  improved the most, and the site with the most severe findings when no change
  already names it. Each is a sentence written by code.
- `empty` (no site has an observation), `summary` and `canSummarise` (below).

What is counted:

- Only the signed-in user's own assessments, as the client page lists them; a
  knowledge admin's are everyone's. A colleague's work is never counted or named.
- Archived assessments and removed sites are left out.
- A site's figures come from its **latest assessment with observations**, so a
  visit still to come, with nothing captured, does not blank what the last one
  found. A site whose assessments have none shows zeros and "No observations yet".
- Deleted observations and suggested OFIs are never counted.
- A report is late when its assessment is not finalised and its due day has passed.

### `client_insight_summaries`

The written summary on that tab: one document per write, never changed. Each has:

- `client`, and `userId`: who asked. It is written from their assessments, and
  only they read it back (the tab shows their latest).
- `statements[]`: `text` and `citations` (the numbers of the sources it rests on).
- `sources[]`: `n`, `kind` (`observation` or `figure`), `title`, `meta`, `quote`
  (the observation's own words, or the figure's lines, never the model's), and
  for an observation its `observationId` and its assessment's `reference`.
- `missing` (what the evidence did not cover, or null) and `confidence`
  (`high`, `medium` or `low`, worked out from the checks, never asked of the model).
- `basis`: how many observations, accepted OFIs and ratings it was written from.
- `fingerprint`: a hash of the figures and observations the model was given. A
  different one on read means `outOfDate: true`.
- `provenance`: provider, model, effort, `prompt_version` (`cp29-v1`),
  `rules_version`, `generated_at` and `privacy: { enabled, masked_count }`.
- `metadata` with the five required fields: `source_type:
  'client_insight_summary'`, `effective_date` (when it was written), and
  `jurisdiction`, `facility_type` and `COPE_dimension` all `null`: a client has
  no jurisdiction or facility type of its own, and a summary is not one finding.
  A documented exception to the metadata rule (CLAUDE.md), as a whole-client
  document's is.

`POST /api/clients/:id/insights/summary` (`assessments:edit`) writes one and
returns it: 201, or 403, 404, 409 when there is no observation with words to
write from or one is already being written for this user and client, 503 with
the reason when client details could not be masked (nothing was sent) or the
model or its checks failed. It is never part of a report or its export. See
[services](services.md), "Client insights summary".

`npm --prefix server run seed:cp29` adds a demo client, Harbourline Logistics,
with five sites, repeat visits, observations, accepted OFIs and scores
(`seed:cp29:remove` removes only it). Run `npm run seed` first.

`npm --prefix server run seed:cp61` adds a demo client, Meridian Fulfilment, with
one site and one assessment (`DEMO61-01`) for the building stack (CP-61): two
buildings of several levels, a basement, a whole-building location and
locations elsewhere on site, observations of every severity, and five
locations with nothing recorded (`seed:cp61:remove` removes only it). It is its
own client so the CP-29 demo's Insights figures stay as they are. Run
`npm run seed` first.

## Client intakes and client documents (CP-23)

An engineer can start a new assessment from the documents a client sent (PDF,
Word, Outlook `.msg`, `.eml`, or pasted email text). `client_intakes` holds them
while the form is read and checked; `client_documents` keeps them under the client
once the records are created.

### `client_intakes` (temporary)

One document per start, kept for 24 hours. Each has:

- `engineer`: who started it. Only they may read, create from or discard it (anyone
  else gets 404).
- `files[]`: `name`, `contentType`, `ext` (its type read from its bytes: `pdf`,
  `docx`, `doc`, `msg` or `eml`), `size`, `sha256` (a fingerprint of its bytes),
  `key` (S3: `client-intakes/<intake id>/<file id>.<ext>`), `status` (`accepted`;
  `read` or `failed` once its text was asked for) and `reason` (why it could not
  be read, in plain English). A refused file (wrong type, empty) is never stored.
- `pastedText`: email text pasted instead of saved as a file. It is read as a
  document named "Pasted text".
- `status`: `uploaded` -> `reading` -> `ready`, or `failed` (can be read again), then
  `creating` (Create claims it, so two Create clicks make the records once; a second
  gets 409, and so does a discard) -> `created`. A failed Create goes back to the
  status it had (`ready` for a read intake). A read or create stuck for two minutes
  (the gateway restarted) can be tried again.
- `result`: rag-service's proposal (client, sites, assessments, and where each
  document belongs), in camelCase. A repeat read of a `ready` intake returns it.
  `sources[]` names each document read (`documentId`, `name`, `fileId`), so a
  source quote can name the email attachment it came from.
  `failedAttachments[]` lists an email's attachments that couldn't be read
  (`fileId` of the email, `name`, `size`, `reason`), shown as failed files.
- `created`: what a successful Create made, so a repeat (its response was lost)
  returns the same records: `clientId`, `siteIds` and `assessmentIds` (form `ref`
  -> `_id`) and `documentIds` (file id -> `_id`). Saved only once everything is
  made; a Create that fails removes its records, document copies and kept
  documents, and leaves no `created`.
- `expiresAt`: 24 hours after it started (indexed).
- `metadata` with the five required fields: `source_type: 'client_intake'`,
  `effective_date` (when it was started), and `jurisdiction`, `facility_type` and
  `COPE_dimension` all `null`. See the exception below.

Discarding an intake (the engineer closes the form, AC13) deletes it and its files;
409 once Create has claimed it (`creating` or `created`). The status check and
the delete are one step, so a Create claiming it in between keeps its files. Create deletes the intake's own files, because the kept
documents are copies. A daily job in the gateway (BullMQ repeatable
`client-intake-cleanup-daily`, 03:00 UTC, 3 attempts) deletes every intake past
`expiresAt` and its files, so a form that was abandoned leaves nothing behind. A
file that fails to delete is logged and left: an orphan costs a little storage,
while failing would keep the intake.

### `client_documents` (kept)

One document per kept file, under a client. Each has:

- `client`, and `placement`: `{ kind, site?, assessment? }`. `kind` is `client`
  (the whole client), `site` or `assessment`. `site` is set for a site's
  document and for an assessment's (its site); `assessment` only for an
  assessment's.
- `name`, `contentType`, `size`, `sha256`, and `key`: the original file in S3 at
  `client-documents/<client id>/<document id>.<ext>`. The original is kept as it
  came; no PDF copy is stored.
- `uploaded: { at, by: { id, name } }`, and `origin`: `intake` (created from client
  documents) or `upload` (uploaded on the client page). Older documents without it
  read as `intake`.
- `metadata` with the five required fields: `source_type: 'client_document'`,
  `effective_date` (the day it was added; CP-40 may add the document's own issue
  date), `jurisdiction` and `facility_type` (the placed site's, or `null` for a
  whole-client document) and `COPE_dimension: null`.

| Route | Does |
| --- | --- |
| `POST /api/client-intakes` | Multipart `file` parts and an optional `pastedText`. 201 `{ id, files }`, each file `accepted` or `refused` with its reason; 400 when none is kept and no text was pasted; 413 over 100 MB in all. |
| `POST /api/client-intakes/:id/read` | Reads the documents into the proposal, in place (about 15-25 s). 200 `{ id, status, files, result }`, `files` listing after each email its attachments that couldn't be read (`failed`, `id: null`, with the reason); 422 when no file could be read; 503 when masking or ingestion is unavailable; 502 other AI failure; 409 while being read or once created. |
| `POST /api/client-intakes/:id/create` | The checked form (as `POST /api/assessments`) plus `documents: [{ fileId, placement }]`, each placed under the whole client, a form site or a form assessment by `ref` (whole client when `placement` is left out). 201 `{ clientId, assessments }`; a repeat after success returns the same; a failure removes everything it made (the intake can be created from again). A file left out is not kept. |
| `DELETE /api/client-intakes/:id` | Discards it and its files. 204, or 409 while it is being created or once created. |
| `GET /api/clients/:id/documents` | The client's documents, oldest first, each with its placement (site and assessment names and reference), its `tag` label, `origin` and `originLabel`, and who added it. |
| `POST /api/clients/:id/documents` | Uploads documents to an existing client: multipart `file` parts and an optional `placement` (JSON) for all of them, whole client when left out. Same types and limits as an intake. 201 `{ files }`, each `kept` with its document or `refused` with the reason (a file that couldn't be saved is refused with "Couldn't save it. Try again." and the rest still go in); 400 when none is kept; 413 over 100 MB. |
| `GET /api/clients/:id/document-tags` | The tags a document can have: whole client, then each site and assessment the client page shows the user (`<reference> · <site name>`), as `{ placement, label }`: their own assessments and those sites (all for a knowledge admin), never a removed site. |
| `PATCH /api/client-documents/:id` | Changes a document's tag: `{ placement }`, one of the tags above (400 otherwise; uploads take the same rule). Updates `jurisdiction` and `facility_type`. 200 with the document. |
| `GET /api/client-documents/:id/file` | The original file, shown inline, byte ranges supported. |
| `DELETE /api/client-documents/:id` | Deletes the document's file in S3, then its record (after the engineer confirms, AC16). 204; 502 when S3 refuses, and the document stays. |

The intake routes need `assessments:edit`. Listing and opening documents and their tags need
`assessments:view`; uploading, retagging and deleting need `assessments:edit`.

### Why the metadata has nulls

This is a documented exception to the metadata rule (CLAUDE.md), like the
observation and knowledge-document ones:

- An intake has no jurisdiction, facility type or COPE category yet: the site does
  not exist until Create. The same fields are on the proposed sites, in `result`.
  Its metadata is `null`, present and never `[]`.
- A client document has no `COPE_dimension`: it is about the client or a site, not
  one finding. Its `jurisdiction` and `facility_type` come from the site it is
  placed under, and are `null` for a whole-client document because a client has
  none of its own.

## User accounts

`users` holds one profile per team member (F-03): a unique, fixed `staffId`
(`MRE-0001`), `name`, a unique lowercased `email`, `role`
(`risk_engineer` or `knowledge_admin`, F-05), optional `jobTitle`,
`phone` and `office` (a two-letter jurisdiction code), `active`, and the
bcrypt `passwordHash` (F-04, never selected by default). A deactivated account
cannot sign in, and its open sessions are refused from its next request; a new role
or name applies to open sessions at once too (the gateway keeps each account's role,
name and active flag in memory, loaded at start and updated on every save,
`auth.service.ts` `rememberAccount`). Two token pairs are stored as sha256 hashes of the emailed
code, never the code: `resetTokenHash`/`resetTokenExpiresAt` for the password
reset (F-06), and `inviteTokenHash`/`inviteTokenExpiresAt` for the invitation
that lets a new account's owner set their first password (F-08). The hashes
are never selected by default; `inviteTokenExpiresAt` is, so admins can see
when an invitation lapses.

`GET /api/users` lists accounts by name and `GET /api/users/:id` returns one
(404 for an unknown or malformed ID). `PUT /api/users/:id` replaces the whole
editable profile; optional fields sent as `''` are removed. Invalid input
returns 400 `{ error, fields }` like assessments, and an email another account
uses returns 409 with `fields.email`. `staffId` cannot be changed. Each
account also reads `passwordSet` and `invitationExpiresAt` (when the latest
invitation link expires or expired; `null` once a password is set or when no
invitation was sent); no password or token hash is ever returned. Changing the email
of an account with no password cancels its invitation and, if the account is
active, emails a new one to the new address. These routes
need a session (401) and the `users:manage` permission, which only knowledge
admins have (403 otherwise). An admin cannot change their own role or
deactivate themselves (400 against `fields.role` or `fields.active`), so the
last admin cannot lock everyone out.

`POST /api/users` creates an account (F-08) from `name`, `email` and `role`,
with optional `jobTitle`, `phone` and `office`, validated as for `PUT`. It is
always saved active, and the gateway assigns the next unused `staffId` from
the `staff` counter (one already in use, e.g. a seeded `MRE-0001`, is skipped);
any `staffId` or `active` in the body is ignored. 201 returns the account;
invalid input is 400 `{ error, fields }` and an email another account uses is
409 with `fields.email`, and neither saves nor sends anything. A new account
has no `passwordHash`: its owner is emailed an invitation link,
`APP_URL/?invite=<code>`, that works once, for 72 hours, while the account is
active and has no password. If the email can't be sent, the account is still
saved and returns `invitationExpiresAt: null`.
`POST /api/users/:id/invitation` emails a new link and cancels the earlier one
(200 with the account; 404; 409 when a password is set or the account is
deactivated; 503 when the email can't be sent).

The invitation is redeemed without a session: `POST /api/auth/invitation`
`{ token }` returns the account's `{ name, email }`, and
`POST /api/auth/invitation/accept` `{ token, password }` sets the first
password, clears the token and returns `{ email }`. Both answer 400 for an
invalid, used or expired link; a password without a letter and a number, or over
72 bytes, is 400 with `fields.password` (no length minimum, no symbol needed). It is
separate from the reset: `POST /api/auth/request-reset` sends nothing to an
account with no password (the response is the same as for any address), and
neither code works in the other's route. `POST /api/auth/reset` `{ token, password }`
applies the same password rule (400 with `fields.password`, and the code still works).

## Role permissions (F-05)

Every `/api` route except `/api/health` and `/api/auth/login|logout`, the
reset routes (`/api/auth/request-reset|reset`, F-06) and the invitation routes
(`/api/auth/invitation`, `/api/auth/invitation/accept`, F-08) needs a session
cookie (401 without one). Each then names one permission; a role
without it gets 403 `{ error: 'Your role does not allow this.' }` before the
handler reads the body or the database. The matrix lives in
`server/src/services/permissions.service.ts`, and `/api/auth/login` and
`/api/auth/me` return the role's `permissions` so the client guards its screens
with the same list.

| Permission | Routes | Risk engineer | Knowledge admin |
| --- | --- | --- | --- |
| `assessments:view` | `GET` assessments, their locations, observations, report sections and review workspace, recording audio, photos and handwritten pages (CP-19); `GET /api/assessments/:reference/comparison` (RV-13, its assigned engineer or a knowledge admin) | yes | yes |
| `assessments:edit` | create assessments, capture sessions, locations, observations, transcription retry (a recording's or a page's) and trying a suggestion again (CP-24); tag and note edits, changing locations (CP-16), transcript corrections, deletes and restores, adding, removing and restoring recordings and photos, and transcribing a handwritten page again (the assessment’s assigned engineer only, CP-08, CP-20); the client page, and renaming, correcting, removing and restoring clients and sites (every assessment there the engineer's, CP-18, CP-28). A knowledge admin holds it too (RV-11), so every "assigned engineer" check is what keeps an admin read-only on someone else's assessment | yes | yes |
| `reports:generate` | `POST /api/rag/generate`, and drafting, review decisions, summaries, figures, improvements and checklists (the assigned engineer only); asking for text from the Ask tab, and `/api/assessments/:reference/proposals` (AS-04: Insert, Replace, Undo, Accept, Delete; the assigned engineer only); running a comparison with the previous report and deciding its items (`POST /api/assessments/:reference/comparison…`, RV-13; the assigned engineer only, not archived) | yes | yes |
| `assessments:assign` | `GET /api/assessments/assignable-engineers`, `POST /api/assessments/:reference/reassign`, and choosing `engineerId` on create (RV-11) | no | yes |
| `reports:export` | `GET` and `POST /api/assessments/:reference/export` (the assigned engineer, EX-01). A knowledge admin holds it too (RV-11) | yes | yes |
| `reports:comment` | `/api/assessments/:reference/comments` (RV-03), but moving anchors, which needs `reports:generate`; also opens the Review tab, read only for anyone but the assigned engineer | yes | yes |
| `reports:ask` | `/api/assessments/:reference/ask` (AS-01, AS-03, AS-08): asking about an assessment in the review workspace's Ask tab, writing guidance for a section included, and reading, opening and deleting one's own conversations; also needs an assessment the user can open (its assigned engineer, or a knowledge admin) | yes | yes |
| `knowledge:view` | `GET` knowledge documents and their files | yes | yes |
| `knowledge:manage` | `POST /api/knowledge-documents`, `PUT /api/knowledge-documents/:id` (KB-01 correction), `POST /api/knowledge-documents/:id/decision` (IN-07) | no | yes |
| `users:manage` | `/api/users` | no | yes |

The role is read from the signed session, so a role change takes effect at the
user's next sign-in (sessions last 15 minutes). The seed script turns accounts
saved with the retired `reviewer` role into risk engineers; any left unmigrated
get no permissions.

`npm --prefix server run seed` inserts five sample accounts (`MRE-0001` to
`MRE-0005`, `example.com` emails, dev password `password123`; Sana Patel and Omar Khan are the
knowledge admins, the rest risk engineers) only when their staff ID is missing, so
re-seeding keeps edits made on screen. Against the shared Atlas cluster, those
edits are visible to the whole team.

## Observations

`observations` holds one document per observation: one thing the engineer saw
on site, with everything captured about it. It has an optional `note` (CP-02),
a `recordings` list (CP-03), a `photos` list (CP-04) and a `pages` list of
photographed pages of handwritten notes (CP-19), and needs at least one
of them.

`kinds` (CP-36, optional, outside `metadata`): the engineer's tags, one to three of `fact`,
`info_request` and `recommendation`, in that order, no repeats; absent means Fact. They combine
(a finding with advice is `fact` + `recommendation`) and each works on its own: `fact` is
drafting evidence (the note, transcripts and handwriting; one without it is never cited as
fact), `info_request` lists it in "To ask the client", `recommendation` makes it an OFI
candidate whatever its severity. The `note` stays exactly as typed, and a note that starts with
`IR:` is just text. Set on create and on `PATCH /api/observations/:id` (`null` clears it).
`POST /api/assessments/:reference/suggest-kinds` only suggests tags and saves nothing.

Each document links to its `assessment` and the capture `session` it was
recorded in, the authenticated `engineerId` and `engineer` display name at capture time, and `metadata`
with the five required fields: `source_type` (`observation`), `jurisdiction`
and `facility_type` copied from the site, `COPE_dimension`, the list of COPE
categories the engineer picked (any of `Construction`, `Occupancy`,
`Protection` and `Exposure`, the same values the knowledge base uses; one
finding can concern several), and `effective_date` (when it was captured).
The list is stored in C-O-P-E order without repeats, so the same choice always
saves the same list. Observations saved before an observation could have
several categories hold one string; `copeDimensionsOf` in
`observation.model.ts` reads it as a list of one, and `npm --prefix server run
migrate:cope` rewrites those (and drafts' `evidence`) as lists. `createdAt` is the capture timestamp. `severity`
(`critical`, `high`, `moderate` or `low`; `null` while empty, CP-24) and
`location` (the `_id` of one of the assessment's `locations`; required except
on a draft observation, below) are the tags; `standard` is optional. `standard` is the standard the engineer tied
the observation to (e.g. `NFPA 25 – 2026 Edition`); only the standard is
stored, and the draft finds the clause. The category, severity, location and
standard are stored once and cover the note and every recording. The location
is stored by id rather than name, so renaming a location later does not split
its observations; responses include it as
`location: { id, building, floor, name }`.

An observation saved from the pre-survey checklist (CP-31) has
`checklistItem: { checklist, item, result, text }`: the checklist and item it
answers, `confirmed` or `differs`, and the item's text then, so it still reads
right once the checklist is regenerated. Responses include it as
`checklistItem: { itemId, result, text }`, or `null`. It does not change how
the observation is drafted from. See "Checks on site (CP-31)".

`note` is stored exactly as written, untrimmed, up to 5,000 characters; a blank
note counts as none. An observation may be saved uncategorised: its
`COPE_dimension` is then `null`, present but null rather than left out, and
never `[]` (an empty list sent is saved as `null`). The AI then suggests a
category (CP-24, below), still one, stored as a list of one.
`listCategoryObservations` in `observation.service.ts`, the category-scoped
drafting inputs for GN-01, matches on `COPE_dimension`, which MongoDB matches
against any item of the list, so an observation filed under two categories is
an input to both. One that is still to check (an empty or not-sure category or
severity, or a failed suggestion; see "to check" below) stays out of drafting
until it is settled.

The category, severity, location and standard are the observation's tags
(CP-06). `PATCH /api/observations/:id` changes any of them, and the note
(CP-08), in place, validated against the same values as capture; the capture
time never changes. The note is stored exactly as typed, and a blank one
removes it, which an observation without a recording or a photo it keeps
can't do.
Only what differs is saved, with `edited: { at, by: { id, name } }` naming who
made the latest change; a save that changes nothing records nothing. The
observation keeps no history of its own: report section drafts cite
observations by `_id`, and each draft keeps the observations as it was given
them in its `evidence`, so a draft can always be checked against what it was
drafted from. There is no zone field: choosing a location tags its building,
level and name (CP-16). The Observations tab filters by type (Note, Voice,
Photo), category (an observation filed under several matches any of them),
severity, building (Elsewhere on site among them), level, location and status
(Transcribing, Reading, To check, Transcription failed, Reading failed,
Complete) in the browser, like the dashboard.

A recording's `transcription.transcript` is S5's tidy text (CP-27: fillers,
stumbles and taken-back words deleted, nothing reworded), and everything that
reads a transcript reads it. `transcription.spoken` keeps Whisper's text as it
came, as evidence of what was said; it is not shown. A recording transcribed
before CP-27 has no `spoken`, and its `transcript` is Whisper's own.

A finished transcript can be corrected (CP-08): the recording's
`transcription.correction` holds `{ text, at, by }`, and `transcript` and
`spoken` stay as S5 wrote them. Drafting uses the correction.
Writing the transcript's words back removes it. Only a `transcribed` recording can be
corrected; one still transcribing, or failed, is refused (409).

Deleting is a soft delete (CP-08): `deleted: { at, by }` is set, present only
while deleted, and nothing is removed, the recordings in S3 included.
`listObservations`, which the Observations tab, the section evidence counts and
drafting all read, leaves deleted observations out, so drafting never uses
them; `?include=deleted` lists them too, for the tab's Show deleted. Restoring
removes `deleted`. A deleted observation can't be changed until it is
restored, and its location can't be removed while it is saved there, so a
restored one keeps its location. A draft that was given an observation since
deleted, or since left to check (CP-24), counts it in `changesSinceDraft`.

Recordings, photos and handwritten pages can be added to a saved observation,
and removed from it (CP-08, CP-20). `POST /api/observations/:id/media` takes
them as capture does, stores each in S3 under the observation's folder, marks
it `added: { at, by }`, and starts each recording's and page's transcription,
and queues the reading job, which describes the photos and suggests again
(CP-24). It needs no capture session.
Removing is a soft removal, like deleting: the recording, photo or page gets
`removed: { at, by }`, present only while removed, and nothing is deleted, in
MongoDB or S3. Restoring removes `removed`. A removal must leave a note, a
recording, a photo or a page (409 otherwise); the update matches on that, so
two removals at once can't leave nothing. The API lists only kept ones under
`recordings`, `photos` and `pages`, and removed ones under
`removedRecordings`, `removedPhotos` and `removedPages`, so everything that
reads the former leaves removed ones out without asking: drafting, the section
evidence counts, the wait for transcriptions before drafting, the Photos tab,
the Scans view, All Recordings (CP-12) and the photo appendix (EX-01). Removing or restoring a
transcribed recording or page, or adding one once it is transcribed, changes
the text a draft was given, so it counts in `changesSinceDraft`; photos are
not drafting evidence, so they don't. A removed recording's or page's text
can't be corrected, nor a failed one retried, nor a page transcribed again,
until it is restored.

Only the assessment's assigned engineer can change, delete or restore its
observations, or add, remove and restore their recordings, photos and pages
(403 otherwise), and not once the assessment is archived (409), as for its other
details (RV-10). Capturing observations, retrying a failed transcription and
trying a failed suggestion again are for the assigned engineer only too (RV-11).

The API gives each recording `type: "Voice"`; the note is text by being the
`note` field. The observation's `engineerId` is set from the signed session;
client-supplied attribution is ignored. Observations saved before this change
have a null `engineerId`.

Each recording has its own `_id`, a `name` ("Recording 2" or the uploaded
file's name), and its original audio in S3 at
`audio/<reference>/<observation id>/<recording id>.<ext>`; the document keeps
the key, content type and size, never the audio. Its `transcription.status` is
`transcribing`, `transcribed` (with `transcript`) or `failed` (with `error`,
the reason shown to the engineer). `attempts` records each run with its start,
finish and error. Saving creates exactly one attempt per recording; a retry
adds one only while that recording's status is `failed`, using an atomic
update so two clicks cannot start two. Each recording is transcribed and
updated on its own, so one failure leaves the others. Saving leaves the
capture session `active`.

Each photo (CP-04) has its own `_id`, a `name` (the uploaded file's, or "Photo
2"), and its original image in S3 at
`photos/<reference>/<observation id>/<photo id>.<jpg|png>`, stored unaltered;
the document keeps the key, `contentType` (`image/jpeg` or `image/png`) and
size. Only JPG and PNG are stored, and the format comes from the file's first
bytes, not the type the browser reports, so a HEIC renamed `.jpg` is refused.
A photo has no status: it is stored as taken. Observations saved before CP-04
have no `photos` field, which reads treat as none. Drafting does not read
photos yet, so an observation that is only photos is not usable evidence and
doesn't count toward a section's minimum.

A photo read with PII protection on (PV-04) gains a `redaction`: how it last
went to the model. `faces` is how many were blurred, and `at` when. With a face
blurred, `key` names a copy in S3 beside the original,
`<original key without extension>.redacted.jpg`, exactly as the model received
it (shrunk, and with faces blurred), and `size` is its size. Without a face,
`key` is null and nothing is stored: it went out as taken, only shrunk. Reading
the photo again replaces the copy. The original is never changed. A photo never
read with protection on has no `redaction`. Nothing deletes photo objects yet
except a failed upload's cleanup; anything that later deletes a photo's object
must delete its `redaction.key` too.

A photo the engineer has marked (CP-10) has a `region`: `{ x, y, w, h }`, the
marked rectangle as fractions (0 to 1) of the upright image's width and height,
with `x` and `y` its top-left corner. It is data only. The image in S3 is never
changed. The mark is shown over the photo in the app (its popup and tiles) and
sent to the AI reading (CP-05); the report's Appendix A and the export (EX-01)
show photos as taken. A photo
without a mark has no `region`, and the API returns `region: null` for it.
Clearing the mark removes the field. Only a kept photo of an observation that
isn't deleted can be marked, and only by the assigned engineer while the
assessment isn't archived. A mark stamps `edited`. A photo can also be marked
before it is saved, at capture or in Add media: the mark goes with it as a
`photoRegion` part (see the two upload routes below) and is stored with the new
photo. Site walk photos (CP-22) are not marked.

An observation gains an `interpretation` (CP-05, CP-21, CP-24) once its photos
are first described: what the model says they show. Nobody asks for it: the
reading job writes it after saving and again whenever the photos or their marks
change (see [services](services.md#reading-an-observation-s5-rag-service-cp-05-cp-21-cp-24)).
It holds one part now, `interpretation.photoReading`, with its own `status`
(`interpreting`, `interpreted` or `failed`, with `error`, S5's reason, which the
API turns into a readable one), `attempts` and `provenance`. Once photos are
described it has a `description`, a `hazardType` and the `photoIds` it
describes; it is absent for an observation without photos. Its `marks` (CP-10)
are the marks on those photos when the latest attempt started, each `{ photo,
region }`. Once a photo is added or removed, or a mark is moved, added or
cleared, the description is out of date (the API returns `outOfDate: true`) and
the next run describes again, replacing it. A reading from before CP-10 has no
`marks` and counts as having read every photo unmarked.
`attempts` records each run as for a recording, and `provenance` records the
`provider`, `model`, `promptVersion`, token `usage` (`inputTokens`,
`outputTokens`, `thoughtTokens`, or null when not reported, EV-03),
`interpretedAt`, and `privacy` (PV-04): `{ enabled, maskedCount, facesBlurred,
removedFromAnswer }`, whether client details were masked and faces blurred
before the model saw the reading, and how many, and how many details the model
added to its answer were taken out (`removedFromAnswer`, absent on readings
from before the answer check). It never holds the details. Absent on readings
from before PV-04. A description starts as one attempt, matched atomically on
the part's status so two jobs start one. Without photos there is no
`interpretation`, and the API returns `null`.

Readings from before CP-24 also proposed categories, kept on the
`interpretation` itself: `categories` (each with a `reason` and `evidence`),
`items`, a `status` and `error` of their own, and, from before CP-21, one
`copeDimension`. They stay in the document, since updates only touch the paths
they name, and nothing reads them any more: the API returns only the photos'
part, so no old observation shows as being read. A reading from before the
parts were split kept `description` and `hazardType` on the `interpretation`
itself: the API returns them as the photos' part until the photos are described
again, which moves them into `photoReading`.

The description is not drafting evidence: `toEvidence` never reads it, drafting
does not wait for it, and it does not count towards `changesSinceDraft`. It
reaches a draft only when the engineer copies it into the note (Copy into
note). The category and severity suggestion does read it, as part of the text
it rates. The Photos tab lists every photo of the assessment's observations not
deleted (CP-04 AC3), the collection the report's photo appendix (EX-01) is to
draw on; like the Observations tab's filters, it is built in the browser from
the observation list.

An observation has a `suggestion` (CP-24) once the reading job first ran on it,
or when a site walk created it with a value the walk was not sure of:
`{ status, error?, attempts, category, severity, run }`.
- `status` is `reading` (the job is queued, running, or waiting for a
  transcript or the photo description), `done`, or `failed` (two tries failed,
  or masking was unavailable and nothing was sent).
- `error` is the reason shown for a failure; `attempts` counts the rating calls
  of the latest run.
- `category` and `severity` are each `{ notSure }` or `null`. An entry is
  present only while that field's value is an unconfirmed AI suggestion;
  `notSure` is true when the classifier was under the cutoff (0.70). The value
  itself is still stored where the engineer's would be: `metadata.COPE_dimension`
  (a list of one) and `severity`. `null` means the value is the engineer's, or
  the field is empty.
- `run` is bumped by every trigger, and a job writes only while it still holds
  its own number, so a trigger that arrives while a job runs is never lost and
  an older run never writes last. The job id is `obs-reading-<id>-<run>`.
- `rate` (boolean; missing means true; not in the API) turns rating off. An
  observation created from a site walk is queued with `rate: false`: its photos
  are described, but its category and severity are not rated again, so the
  proposal's values and not-sure marks stay as the walk gave them (AC17). A
  transcription finishing, restart recovery and a restore leave it as it is;
  the engineer's own changes (media added, removed or restored, a photo
  marking, a transcript or page correction, a note edit, Try again) set it to
  true, and from then on the observation is read like any other.

A field is the engineer's once they chose it at Save, changed it or confirmed
it. `PATCH /api/observations/:id` is the one write path for category and
severity: sending either, or naming it in `confirm`, sets its `suggestion`
entry to `null`, even for the same value, and the reading job never replaces it
again. The value sent (`null` included) is written in that same update, so a
run landing between the read and the write cannot leave the AI's value stored
as the engineer's. Only an empty field, or one still holding an unconfirmed suggestion, is
suggested; the job's update checks that inside MongoDB, so a value the engineer
chose while the call ran is kept. A failed suggestion whose two fields are both
filled and the engineer's is set back to `done`. A site walk's observation
starts with the walk's `check` flags as `suggestion` entries (status `done`)
and `rate: false`, so its marks stay until the engineer first changes it. An observation with nothing to
suggest has no `suggestion` in the API (`null`).

An observation is **to check** (`toCheck` in the API) when its category or
severity is empty or marked not sure, or its suggestion failed (`isToCheck`,
`observation.service.ts`). This is the one rule drafting uses: `settled`
(`section.service.ts`) leaves out every observation to check, in section
drafting, OFI drafting, the evidence counts and `draftingEvidence`, and
`usableOf` in the Generation counts does the same. The rule replaces the old
test of having a category. Once its fields are filled in and confirmed, it
enters drafting, and a draft written without it shows as out of date through
`changesSinceDraft`, as when any observation is added. Ask, the Insights tab
and the Observations tab's list still read it. Because an observation can have
no severity, the Insights evidence puts it last and calls its severity "not
rated".

`severity` is `null` while empty (no longer required) and `location` is
required, except on a draft observation. `draft: true` is present only on a
hidden **draft observation** (CP-24): New Observation creates it with the first
recording added before Save (`POST .../observations/draft`) so the recording has
a place to transcribe. It has recordings and no location, and its
`COPE_dimension` is `null`. It appears in no list, count, drafting input, Ask,
appendix, MarshBot check or report: `listObservations` and `listObservationsOf`
leave `draft: true` out, and they are what those read. Saving with its id as
`details.draftId` clears `draft` in one update that matches on it (so a discard
or a second Save cannot race it), sets the fields and `createdAt`, and keeps
its recordings and transcripts. Leaving New Observation without saving deletes
it and its recordings' files (`DELETE /api/observations/:id/draft`; a saved
observation is refused). The files go first and the record only when every file
went: on a storage error the draft is kept for the next hourly cleanup, and the
discard still answers 204. That hourly job deletes drafts unchanged for 24
hours (by `updatedAt`, not creation) with their files, the same way.
Removing a draft's recording deletes it and its file for good, file first; on
a storage error it answers 409. A Save that brings nothing of its own is
refused (400) if the draft's only recording was removed meanwhile.

Each page (CP-19) is a photo of a page of the engineer's handwritten notes,
transcribed like a recording: its own `_id`, a `name` (the uploaded file's, or
"Page 2"), and its original photo in S3 at
`pages/<reference>/<observation id>/<page id>.<jpg|png>`, stored unaltered and
checked as a photo is (JPG or PNG from its first bytes, up to 20 MB). Its
`transcription` has the recording's `status`, `error` and `attempts`, with
`transcript` (the handwriting word for word, `''` when the page has none),
`uncertain` (the words the model was unsure of, as `[start, end)` positions in
`transcript` counted in UTF-16 units, as the browser counts them; absent until
there is a transcript) and `provenance` (`provider`, `model`, `promptVersion`).
Saving starts one attempt per page; a retry adds one only while the page has
`failed`, matched atomically, and a gateway restart marks a running attempt
failed. A `transcribed` page can be transcribed again (CP-20) when its text looks
misread: as that replaces evidence, only the assessment's assigned engineer can
ask, not once the assessment is archived, the observation deleted or the page
removed. It clears `transcript`, `uncertain`, `provenance` and any
`correction` as the new attempt starts, so the page reads as a new
transcription, and sets `edited`; a draft that used the old text keeps its own
copy and shows as out of date. The browser asks before transcribing a
corrected page again, as the correction goes.

A finished page's text can be corrected (CP-20), as a recording's transcript
is (CP-08): `transcription.correction` holds `{ text, at, by }`, and
`transcript` and `uncertain` stay as the model wrote them, as evidence of what
it read. Drafting (`handwritingOf`) and the suggestion's text (`readableText`) use
the correction. Writing the model's words back removes it. A page the model
found no handwriting on (`transcript: ''`) can be corrected too, so the engineer
can write what it missed. Only a `transcribed` page not removed can be
corrected; one still transcribing, failed or removed is refused (409). The
uncertain marks count positions in `transcript`, so they are shown on the
model's text only, not on the correction. Pages added after saving carry
`added: { at, by }`, and a removed one `removed: { at, by }` (see above).

A page is not a site photo: the Photos tab, the photo appendix and
photo reading read `photos` only. A transcribed page with text is drafting
evidence (see report sections' `evidence`), and drafting waits while any page
not removed is transcribing. A page not removed counts as something captured,
so the note, a recording or a photo can be removed while one stays.
Observations saved before CP-19 have no `pages` field, which reads treat as
none.

| Route | Does |
| --- | --- |
| `POST /api/assessments/:reference/observations` | Multipart form: a `details` part with the JSON fields `note` (optional), `copeDimensions` (a list of any of the four, or `null`, `[]` or left out to leave it uncategorised for the AI to suggest), `severity` (optional the same way), `locationId` (required: one of the assessment's locations), optional `draftId` (a draft observation made by the draft route below, whose recordings it keeps; CP-24), optional `standard` (100 characters), and optional `checklistItem: { itemId, result }` (an item of the latest checklist, `confirmed` or `differs`; CP-31), plus a `recording` part per audio file (up to 25 MB each), a `photo` part per JPG or PNG (up to 20 MB each) and a `page` part per photographed page of handwritten notes (JPG or PNG, up to 20 MB each, CP-19), 100 MB in all. When a photo was marked before saving (CP-10), one `photoRegion` part per `photo` part, in the same order: the mark as JSON `{ x, y, w, h }`, or empty for a photo not marked; none at all when no photo is marked. A mark that is not an area inside its photo, or a count that doesn't match the photos, is a 400 and nothing is stored. 201, or 400 `{ error, fields }` as for assessments (also for no note, recording, photo or page, an empty file, no location or one not on the assessment) / 403 (not the assigned engineer) / 404 / 409 (no active session, archived, or a checklist item not on the latest checklist or already checked) / 413 / 415 (an audio format Whisper can't read, or a photo or page that isn't JPG or PNG, named in `error`). One refused file saves nothing |
| `GET /api/assessments/:reference/observations` | Every observation not deleted, newest first, with its `note`, `recordings` and `photos` (kept ones only), each recording with its `url` and `transcription` (`transcript`, tidied by S5 (CP-27), and any `correction`; `spoken` is not sent), each photo with its `url`, each with `added` (`{ at, by }` or `null`), then `removedRecordings` and `removedPhotos`, each also with `removed` (CP-08); its `pages` (kept ones only), each with its `url`, `transcription` (`transcript` and `uncertain` as the model wrote them, and any `correction`, CP-19, CP-20) and `added`, then `removedPages`, each also with `removed` (CP-20); its `interpretation` (`{ photos }`, `photos` being the photos' part `{ status, description, hazardType, error, attempts, model, photoIds, outOfDate }`, or `null` until they are described, CP-05, CP-21, CP-24), its `suggestion` (`{ status, error, category, severity }`, each field `{ notSure }` or `null`, or `null` when nothing is suggested and nothing is running; CP-24) and `toCheck` (true when a category or severity is empty or not sure, or the suggestion failed), plus `edited` and `deleted` (`{ at, by }` or `null`). `copeDimensions` is the list in C-O-P-E order, or `null` for an uncategorised observation, and `severity` is `null` while empty. A draft observation is never listed. `?include=deleted` lists deleted ones too |
| `PATCH /api/observations/:id` | Changes the tags and note: JSON with any of `copeDimensions` (a list of any of the four, or `null` or `[]` to uncategorise; the same categories in another order change nothing), `severity` (`null` empties it), `locationId` (one of the assessment's locations), `standard` (100 characters; `null` or `''` removes it), `note` (5,000 characters, stored as typed; `null` or blank removes it) and `confirm` (`["category"]`, `["severity"]` or both: keeps a suggested value as it is, CP-24). Sending a category or severity, or confirming it, makes it the engineer's and clears its `suggestion` entry, even for the same value. A changed note queues the reading job again (CP-24). A field left out is unchanged. 200 with the observation, or 400 `{ error, fields }` as for capture (also when nothing is sent, or the note would leave nothing captured) / 403 not the assigned engineer / 404 / 409 archived or deleted |
| `PUT /api/observations/:id/recordings/:recordingId/transcript` | Corrects a finished transcript: JSON `text` (20,000 characters, not blank). 200 with the observation, or 400 / 403 / 404 / 409 (not transcribed, removed, deleted or archived) |
| `DELETE /api/observations/:id` | Soft-deletes the observation. 200 with it (`deleted` set), or 403 / 404 / 409 (already deleted, or archived) |
| `POST /api/observations/:id/restore` | Restores a deleted observation and queues its reading (CP-24). 200 with it, or 403 / 404 / 409 (not deleted, or archived) |
| `POST /api/observations/:id/media` | Adds recordings, photos and handwritten pages (CP-08, CP-20): multipart `recording`, `photo` and `page` parts, and `photoRegion` parts for photos marked before adding (CP-10), checked as at capture, each recording and page transcribed and the photos described, 100 MB in all; no capture session needed. 200 with the observation, or 400 (none sent, or an empty file) / 403 / 404 / 409 (deleted or archived) / 413 / 415. One refused file adds nothing |
| `PUT /api/observations/:id/photos/:photoId/region`, `DELETE …/region` | Marks the area of a photo that matters (CP-10): JSON `{ x, y, w, h }`, fractions of the photo with a size above zero, inside it; DELETE clears the mark. The photo in S3 is not changed. 200 with the observation, or 400 / 403 / 404 / 409 (the photo removed, the observation deleted, or the assessment archived) |
| `DELETE /api/observations/:id/recordings/:recordingId`, `DELETE /api/observations/:id/photos/:photoId`, `DELETE /api/observations/:id/pages/:pageId` | Removes one, a soft removal (CP-08, CP-20); on a draft observation a recording goes for good with its file, and a storage error answers 409 (CP-24). 200 with the observation, or 403 / 404 / 409 (already removed, deleted, archived, or it would leave nothing captured) |
| `POST /api/observations/:id/recordings/:recordingId/restore`, `POST /api/observations/:id/photos/:photoId/restore`, `POST /api/observations/:id/pages/:pageId/restore` | Restores a removed one. 200 with the observation, or 403 / 404 / 409 (not removed, deleted or archived) |
| `POST /api/observations/:id/recordings/:recordingId/transcription/retry` | New attempt for a failed recording: 202, or 404 / 409 (not failed, or removed) |
| `POST /api/observations/:id/suggestion/retry` | Tries again after a failed suggestion or a failed photo description (CP-24): queues the reading job. 202 with the observation, now reading, or 403 / 404 / 409 (neither has failed, or deleted or archived) |
| `GET /api/observations/:id` | One observation (CP-24), so the open page can read it again when the `observations` event arrives. A saved one for anyone who can open its assessment; a draft only for the assigned engineer. 200, or 403 / 404 / 409 (a draft of an archived assessment) |
| `POST /api/assessments/:reference/observations/draft` | Multipart `recording` parts and an optional `draftId` text part (CP-24 AC1): adds them to the draft observation, creating it when no `draftId` is sent. Each is stored and transcribed at once. 201 `{ draft }`, or 400 (no recording, an empty file) / 403 / 404 / 409 (no active session, archived) / 413 / 415. The assigned engineer, as for saving |
| `DELETE /api/observations/:id/draft` | Discards a draft observation and its recordings' files (CP-24 AC3). 204 (also when a storage error keeps the draft for the hourly cleanup), or 403 / 404 (not a draft) |
| `POST /api/observations/:id/interpretation` | Removed (CP-24). Answers 404 |
| `GET /api/observations/:id/recordings/:recordingId/audio` | Streams the original recording from S3 |
| `GET /api/observations/:id/photos/:photoId/image` | Streams the original photo from S3, cacheable since it never changes; 404 for an unknown observation or photo |
| `POST /api/observations/:id/pages/:pageId/transcription/retry` | New attempt for a failed handwritten page (CP-19 AC11): 202, or 404 / 409 (not failed, or removed) |
| `PUT /api/observations/:id/pages/:pageId/transcript` | Corrects a handwritten page's finished text (CP-20), keeping what the model wrote: JSON `text` (20,000 characters, not blank). 200 with the observation, or 400 / 403 / 404 / 409 (not transcribed, removed, deleted or archived) |
| `POST /api/observations/:id/pages/:pageId/retranscribe` | Transcribes a `transcribed` page again (CP-20), clearing its text and any correction as the attempt starts; the assigned engineer only. 200 with the observation, or 403 / 404 / 409 (failed: retry it instead; already transcribing; removed; deleted; archived) |
| `GET /api/observations/:id/pages/:pageId/image` | Streams the original photo of a handwritten page from S3, cacheable as a photo is; 404 for an unknown observation or page |

## Report sections (GN-01)

`report_sections` holds one document per generated draft of a report section
(4-12). Drafting the same section again adds a new document, so earlier drafts
are kept. No draft is ever changed: the engineer's decisions on its findings
are in the [review audit log](#review-audit-log-rv-02). The section's saved
content is its newest draft, except that a replacement draft counts only once
accepted, and from when it was accepted. Each document has:

- `assessment` and `sectionId` (`'7'`), and the template's `title`.
- `subsections`, in the template's order. Each has a `heading` and a `kind`
  (`narrative`, `fields` or `table`). Tables are left empty for GN-03 to fill.
- `statements`, each with its `text`, `citations` and `supported`. A citation
  is `O:<observation _id>` or `C:<chunk id>`. `supported` is false when a
  citation does not resolve to evidence the draft was given.
- `sources`: the cited passages by citation ID, with their text, `doc_id`,
  `headings` and `page_start`/`page_end`: every cited standard (`C:`), and any
  past-report passage (`P:`) a statement cites, kept so the review workspace
  can open it (RV-01). Drafts saved before RV-01 hold standards only.
- `questions`: up to three questions for the engineer about gaps the evidence
  leaves. They are not part of the report.
- `evidence`: the observations the draft was given, as they were then (`id`,
  `COPE_dimension` (the list of categories; one string in drafts saved
  before an observation could have several, read as a list of one), `note`,
  `transcripts`, `handwriting` (its transcribed pages, CP-19; written only when
  there is one, so evidence saved before pages compares unchanged in
  `changesSinceDraft`), `severity`, `location`, `standard`). A later edit to an observation does not change it, so a
  citation can always be checked against what was drafted from. This stands in
  for CP-14's snapshot, which the team dropped.
- `guardrail`: `{ passed, unsupported_count }`.
- `facts`: Sections 4 and 5 only (GN-03), the engineer's figures the draft was
  given, as sent to S4. The draft is out of date (`changeCounts.figures: 1`)
  once the figures no longer give the same text. Any draft is also out of
  date (`changeCounts.scope: 1`, CP-28) once its site's jurisdiction or
  facility type differs from the `metadata.jurisdiction` and
  `metadata.facility_type` it was drafted with; both counts are present only
  when set, so other drafts read as before.
- `provenance`: `provider`, `model`, `effort`, `prompt_version`,
  `template_version`, `generated_at` (AC7), and `instruction`: what the
  engineer asked a regenerated draft to change, or `null` (RV-02). A
  regenerated draft's `prompt_version` is `gn01-v2.4+rv02-v1`. `privacy`
  (PV-02): `{ enabled, masked_count }`, whether client details were masked
  before the draft's external AI calls and how many distinct ones. It never
  holds the details or the mapping. Absent on drafts from before PV-02.
- `replacementFor`: set only on a replacement draft made by Regenerate in the
  review workspace (RV-02), the `_id` of the saved draft it was made to
  replace. It waits until accepted or discarded, decisions held in the log.
- `createdBy`, the engineer's user `_id`.
- `metadata` with the five required fields:
  - `source_type: 'report_section'`;
  - `jurisdiction` and `facility_type` from the site;
  - `COPE_dimension`: the section's one category, or `all` when it draws on
    several (section 12);
  - `effective_date`: when it was drafted.

The first draft sets the assessment's `reportStatus` to `draft`.

**Section 2, Executive Summary (GN-07)** is saved here too, as `sectionId:
'2'`, drafted by S4 from the text of Sections 3-12 alone. Its three
subsections are the template's: "Executive Summary" (the statements, each
citing the sections it rests on as `S:<id>`), and "Changes Since Previous
Survey" and "Planned Changes / Projects", left empty for the engineer.
`evidence` and `sources` are empty. `summarised` records the version of each
section it read (`{ sectionId, version }`: for 4-12, the saved draft's `_id`
and a sha1 fingerprint of the text it read, as `<_id>:<sha1>` (before GN-13,
`<_id>:<n>` with the number of review decisions; still compared); for 3, the sorted accepted
OFI `_id`s, or `none` when a background job drafted Section 3 and the AI
suggested no OFIs at all, GN-13), so a new draft, an accepted replacement, an edit or a rejection
marks it out of date; accepting a finding does not, as the text is unchanged. It summarises each section's saved draft as reviewed
(RV-02): an edited finding as edited, a rejected one not at all, and a
replacement only once accepted.
`metadata.COPE_dimension` is `all`. Section 1, Purpose and Scope, is not
stored: the gateway fills Marsh's standard wording from the assessment and site on each read.

| Route | Does |
| --- | --- |
| `GET /api/assessments/:reference/sections` | Sections 7-12 from the template, each with `copeDimensions`, `minObservations`, `usableObservations`, `latestDraft` (the saved draft, or `null`; a replacement waiting for a decision is not it) and `changesSinceDraft`: how many observations the newest draft's `evidence` lacks, holds in an older form, or holds that are no longer evidence (deleted or uncategorised, CP-08), which a redraft would bring up to date; and `changeCounts` `{ added, changed, removed }`, the same total by kind, which the screens name, leaving out any kind with none. 404, or 503 when S4 cannot be reached. |
| `POST /api/assessments/:reference/sections/:sectionId/draft` | Drafts and saves the section (`reports:generate`, assigned engineer only). 201 with the draft, 403, 404 (unknown assessment or section), 409 (a transcription in progress, or archived), 422 `{ error, found, needed }` (not enough usable evidence), 503 (drafting failed, with the reason). |
| `GET /api/assessments/:reference/summary` | Sections 1 and 2 (GN-07): `{ purposeAndScope, executiveSummary: { draft, missing, staleSections } }`. `purposeAndScope` is Marsh's standard Section 1 wording filled in with the client, site and locations: paragraphs, with the visit activities as a nested list. `missing` lists the sections of 3-12 not yet complete (3: no accepted OFI; 4-12: no draft), `staleSections` those changed since the summary was drafted, each `{ id, title }` in report order. 404. |
| `POST /api/assessments/:reference/summary/draft` | Drafts and saves Section 2 (`reports:generate`, assigned engineer only). 201 with the draft, 403, 404, 409 archived, 422 `{ error, missing }` while a section is incomplete (no S4 call), 503 (drafting failed). |
| `GET /api/assessments/:reference/review` | The review workspace (RV-01, RV-02): `{ sections, summary, asOf }`, sections 7-12 in template order. Each has `completion` (`state`: `not_started`, `partial` or `complete`, with `written` of `total` prose and field subsections that keep a finding not rejected, and `tables`), `review` (`state`: `not_drafted`, `ai_draft`, `in_review`, `reviewed`, or `needs_review`, which wins; with `unsupportedStatements` and `withdrawnSources` counting only findings still in the draft, `changesSinceDraft` and its `changeCounts`), `findings` (`{ total, pending, accepted, edited, rejected }`), the saved `draft` without its raw `sources`, each statement with its current `text`, `generatedText` and `review` (`state`, `at`, `by`), `sources` (each cited passage by citation ID: `kind` `standard` or `precedent`, `text`, `headings`, `pageStart`, `pageEnd`, `documentId`, and `document`: the knowledge base's current `title`, `issuingBody`, `sourceType`, `edition`, `effectiveDate`, `withdrawnAt`, `fileUrl`, or `null` with no record), `observations` (the draft's `evidence` filed under any of the section's categories, plus any other it cites, each with `copeDimensions`), `replacement` (a regenerated draft waiting for a decision, with its own `draft`, `sources` and `observations`, and `instruction`, `requestedBy`, `requestedAt`; or `null`) and `history` (the section's audit log entries, newest first). `summary` totals `findings` over the saved drafts; `asOf` is when it was read. 404, or 503 when S4 cannot be reached. |

## Drafting runs (GN-13)

`drafting_runs` (`server/src/models/drafting-run.model.ts`) holds one document
per assessment (unique `assessment`): where each AI-drafted part (Sections 2
to 12) stands in the background, and the current drafting run. It holds jobs
only: whether a part is drafted is read from `report_sections` and
`report_ofis`. Written by `services/generation/drafting-run.service.ts`. Each
document has:

- `assessment`, `reference`.
- `parts`: by part id (`'2'` to `'12'`), that part's latest background job, a
  run's or one from Review: `status` (`queued`, `drafting`, `done` or
  `failed`), `action` (`regenerate` for Sections 4 to 12 from Review, which
  writes a replacement; `draft` otherwise), `instruction` (Regenerate's, else
  `null`), `attempts` (failed tries), `error` (the plain reason once failed),
  `requestedBy` (`{ id, role, name }`: the engineer the job drafts as),
  `requestedAt` and `finishedAt`. A part never asked for has no entry. Each
  job is claimed with one write on `parts.<id>.status`, so a part is never
  drafted twice at once.
- `run`: the current or last drafting run, absent before the first: `parts`
  (what one press drafts, in order), `startedBy` (`{ id, name }`),
  `startedAt`, and `finishedAt` (`null` while it runs; one run at a time).
- `ofiEvidence`: a short hash of the usable observations when a job last
  drafted Section 3, or `null`. Section 3 is out of date when the hash of the
  observations now differs. OFIs drafted before GN-13 get one the first time
  the drafting state is read (creating the record if needed). Set with no OFIs,
  it says the AI suggested none. `ofiEvidenceAt`: when the job saved it.
- `metadata` with the five required fields: `source_type: 'drafting_run'`,
  `jurisdiction` and `facility_type` from the site, `COPE_dimension: 'all'`
  (a run covers the whole report) and `effective_date` (when the record was
  made).

| Route (under `/api/assessments/:reference/generation`) | Does |
| --- | --- |
| `GET /` | `GenerationDto` (`services/generation/types.ts`): the `checkpoint`, `canStart`, `drafted` (of 11), all 11 `parts` in run order, the 3 `tasks` and the 3 `steps`. `assessments:view` and the assigned engineer or an admin; does not refresh the session. 403, 404, 503 when S4 cannot be reached. |
| `POST /run` | Starts the drafting run the checkpoint offers (`ready`, `failed` or `out_of_date`). `reports:generate`, assigned engineer only. 202 with `GenerationDto`; 403, 404, 409 (a run under way, nothing to draft, a part busy, archived). |
| `POST /parts/:partId` | `{ instruction }`: drafts one part again in the background from Review, not as part of a run: Redraft for Sections 2 and 3, Regenerate for Sections 4 to 12 (409 when not drafted or a replacement waits). 202 with `GenerationDto`; 400, 403, 404, 409 (the part already queued or drafting, or part of the run still going). |

## Review audit log (RV-02)

`review_audit_log` holds one entry per review decision on a section's draft.
It is append-only: the model (`review-audit.model.ts`) refuses every update,
replace and delete, and the gateway only adds entries. A finding's state and
text are read from it (`review-decision.service.foldFindings`), never stored
on the draft. Each entry has:

- `assessment`, `sectionId`, and `draft`: the `report_sections` `_id` decided
  on.
- `finding`: the statement as `<subsection index>.<statement index>`, e.g.
  `0.2`; `null` for a decision on a whole draft.
- `sequence`: 0, 1, 2… per draft and finding. `{ draft, finding, sequence }`
  is unique, so of two decisions made at once on one finding only one is
  saved.
- `action`: `accept`, `edit`, `reject`, `restore` (a finding), or
  `regenerate`, `accept_replacement`, `discard_replacement` (a replacement
  draft, on its own `_id`).
- `heading` (the finding's subsection), `before` (its text when decided: what
  was accepted, edited or rejected), `after` (the engineer's text, for an
  edit), `citations` (its citations then), `instruction` (for a regenerated
  draft), `bulk` (accepted by Bulk accept), `carriedFrom` (see below; null
  otherwise).
- `inDocument` (RV-08): made in the document editor, an `edit` of the
  finding there or a `reject` for one deleted there; false otherwise. Also
  true on the entries a version restore makes (RV-06).
- `restoredFrom` (RV-06): made by restoring an earlier version of the
  section, which it names as the new version does (`version:<n>` or
  `draft:<_id>`): an `edit` back to the restored words, a `reject` for a
  finding the restored text lacks, or a `restore` for a rejected one it holds
  (then an `edit` if its words differ). null otherwise.
  `citationsAfter`: a document edit's citations after it, as citation
  markers can be moved or deleted there; null otherwise. A finding missing a
  citation it was drafted with is unsupported.
- `by` `{ id, name }`, the signed-in user as they were then, and `at`.
- `metadata` with the five required fields: `source_type: 'review_decision'`,
  `jurisdiction`, `facility_type` and `COPE_dimension` from the draft, and
  `effective_date` (when decided).

A finding starts `pending`. `accept` makes it `accepted` (from pending, or
from edited, keeping the engineer's text), `edit` makes it `edited` with the
new text, `reject` makes it `rejected` (out of the draft), and `restore`
returns it to its state before rejection. A decision that changes nothing
records nothing.

A new draft of a section with decided findings, from Regenerate or from
Draft on Generation (`POST …/sections/:sectionId/draft`), keeps its accepted
and edited findings word for word: they go first in their subsection, with
the passages they cite, and S4 writes only the rest. Their decisions are
copied onto the new draft as new entries (an `edit`, then an `accept` if it
was accepted) with `carriedFrom` set to the earlier draft and the original
`by` and `at`. The review history leaves these copies out, as it already
lists the original decisions.

Indexes: the unique `{ draft, finding, sequence }`, and
`{ assessment, sectionId, at: -1 }` for a section's history.

Every route below needs `reports:generate`, the assigned engineer and an
assessment not archived, names the draft decided on in the body as
`draftId`, and answers with the review workspace as `GET …/review` does.
Errors: 400 (invalid body, with `fields`), 403, 404 (unknown assessment,
section, finding, or no waiting replacement of that id), 409 (archived; not
drafted; the saved draft is not `draftId`; a rejected finding accepted or
edited; a decision saved at the same moment; a replacement already waiting;
a transcription in progress), 422 (too little evidence to regenerate), 503
(S4 failed or could not be reached; nothing is saved).

| Route | Does |
| --- | --- |
| `POST /api/assessments/:reference/sections/:sectionId/findings/:finding/accept` | Accepts a pending finding (AC1), or an edited one, which keeps the engineer's text. Accepting an accepted one records nothing. |
| `PUT /api/assessments/:reference/sections/:sectionId/findings/:finding` | `{ draftId, text }` (1-2,000 characters, trimmed): the engineer's wording replaces the finding's text (AC2); the entry keeps the text before and after (AC3) and who and when (AC4). |
| `POST /api/assessments/:reference/sections/:sectionId/findings/:finding/reject` | Takes the finding out of the draft; the entry keeps its text and citations (AC5, AC6). |
| `POST /api/assessments/:reference/sections/:sectionId/findings/:finding/restore` | Returns a rejected finding to its state before rejection. |
| `POST /api/assessments/:reference/sections/:sectionId/bulk-accept` | Accepts every pending finding of the saved draft, one entry each with `bulk: true`; rejected and edited ones keep their decisions (AC7, AC8). |
| `POST /api/assessments/:reference/sections/:sectionId/regenerate` | `{ instruction? }` (up to 1,000 characters): drafts the section again through S4 as a replacement for its saved draft (AC10). 201. Only one replacement waits at a time. |
| `POST /api/assessments/:reference/sections/:sectionId/replacement/accept` | `{ draftId }` of the waiting replacement: it becomes the saved draft (AC11): kept findings keep their decisions, the rest are pending. |
| `POST /api/assessments/:reference/sections/:sectionId/replacement/discard` | Leaves the saved draft and its decisions as they were (AC12). |

## Report section versions (RV-08, RV-06)

`report_section_versions` holds one document per save of a report section
from the document editor: the section's text as the engineer wrote it, and
one per restore from the version history (RV-06). It is append-only, like
`review_audit_log`: the model refuses every update, replace and delete, and
each save or restore adds a version. Each version has:

- `assessment`; `sectionId`: `1` to `12`, or `A` for Appendix A.
- `version`: 1, 2, 3… per assessment and section. `{ assessment, sectionId,
  version }` is unique, so of two saves made on the same version only one is
  kept.
- `draft`: the section's saved draft in `report_sections` it was edited
  from, whose finding keys it uses; null for a section with no draft
  (Sections 1, 3 and A always).
- `document`: `{ intro, subsections }`. `intro` is the text before the first
  subsection (all of it in a section without subsections); `subsections` are
  the draft's, in order, each `{ heading, blocks }`, a table's always empty.
  A block is a `paragraph` (`content`, and `finding` as
  `<subsection>.<statement>` when it came from the draft, or `ai`, the
  `_id` of the [proposal](#proposed-text-as-04) whose text it is while that
  text awaits the engineer's Accept, AS-04; never both), a `heading` (the
  engineer's sub-heading, with `finding` too when it is a finding set as a
  sub-heading) or a `bulletList` / `orderedList` of paragraphs.
  Content is `{ type: 'text', text, marks? }` (marks: `bold`, `italic`,
  `underline`) or `{ type: 'cite', id }`, the id as a statement's citations
  name it. Empty paragraphs are not saved.
- `restoredFrom` (RV-06): on a version made by a restore, what it restored:
  `version:<n>`, an earlier version of the section, or `draft:<_id>`, one of
  its AI drafts. null for a save from the document editor.
- `by` `{ id, name }` and `at`: who saved (or restored) it and when.
- `metadata` with the five required fields: `source_type:
  'report_section_version'`, `jurisdiction` and `facility_type` from the
  site, `COPE_dimension` (the section's one category, else `all`) and
  `effective_date` (when saved).

A section's text in the review workspace is its newest version while
`draft` is still its saved draft; once it is drafted again, the version is
set aside (`current: false` in `GET …/review`). In sections 4-12 a save also
adds review log entries (`inDocument`): an `edit` for each finding whose
words, citations or formatting changed, and a `reject` for each deleted.

Index: the unique `{ assessment, sectionId, version: -1 }`, which also reads
each section's newest version.

| Route | Does |
| --- | --- |
| `PUT /api/assessments/:reference/sections/:sectionId/document` | `{ baseVersion, draftId, document }`: saves the section as version `baseVersion + 1`, built on the saved draft `draftId` (null for none). 200 with `{ version, draftId, document, restoredFrom, savedAt, savedBy }`. Needs `reports:generate` and the assigned engineer, on an assessment not archived. 400 for a body that is not a section document or does not fit the section (subsections not the draft's, text in a table, a finding twice or not in the draft, over 2,000 characters in a finding or 60,000 in the section); 403; 404 (unknown assessment or section); 409 when `baseVersion` is not the newest, the saved draft is not `draftId`, a finding in it was rejected since, or another decision was saved at the same moment; 503 when S4 cannot list the sections. Bodies up to 1 MB. |

`GET …/review` returns each section's newest version as `document` (or
null) and Sections 1, 2, 3 and A's as `parts`, each with `current`.

**Version history (RV-06).** A section's history is read, not stored: its
AI drafts from `report_sections` that have been its saved content (each
draft from Generation when drafted, a replacement from when it was accepted;
none waiting or discarded), and its versions, merged oldest first. A draft's
text is its statements as the document editor first shows them, in the words
they had when it became the section's content: a finding kept word for word
into a redraft carries the engineer's edit with it (the copied, `carriedFrom`
entries). Restoring an entry saves its text as the section's next version
through the same checks as a save (the newest version and saved draft the
engineer saw, else 409), with `restoredFrom` set, and logs what it changes
in the saved draft's findings as above. Text written on an earlier draft is
carried onto the saved draft first: a passage that was a finding becomes the
saved draft's finding with the same words in the same subsection, if there
is one; any other is the engineer's own text.

| Route | Does |
| --- | --- |
| `GET /api/assessments/:reference/sections/:sectionId/versions` | `{ sectionId, entries, latestVersion, savedDraftId }` for sections 1 to 12 and A: `entries` oldest first, each `{ id, kind, version, draftId, onSavedDraft, origin, restoredFrom, document, at, by, model }`. `id` is `version:<n>` or `draft:<_id>`; `kind` `version` or `draft`; `origin` `drafted`, `redrafted` or `replacement` for a draft, `saved` or `restored` for a version; `onSavedDraft` false once the section has been drafted again since; `by` who saved a version, drafted a draft or accepted a replacement (null for a drafting engineer with no account); `model` a draft's. `latestVersion` (0 for none) and `savedDraftId` are what a restore is built on. Anyone who can view the assessment. 404 for an unknown assessment or section. |
| `POST /api/assessments/:reference/sections/:sectionId/versions/restore` | `{ baseVersion, draftId, from }`, `from` an entry's `id`: saves its text as version `baseVersion + 1`. 200 with `{ version, workspace }`: the new version, and the review workspace as `GET …/review` returns it. Needs `reports:generate` and the assigned engineer, on an assessment not archived. 400 (invalid body, or a text that no longer fits the section); 403; 404 (unknown assessment or section, or `from` not in the history); 409 as for a save; 503 when S4 cannot list the sections. | Each
section's `review` also has `editedInDocument`: true when it was changed or
written in the document, so Edited by you shows even while another state
(Needs review) comes first.

## Report comment threads (RV-03)

`report_comment_threads` holds one document per comment thread on a report,
as in Google Docs: a thread on a passage of one section's text, with its
comments oldest first. It is kept apart from the text on purpose: a comment
never adds a version to `report_section_versions`, never changes a finding's
review state, and the export (EX-01) never sees one. Written by
`comment.service.ts`. Each thread has:

- `assessment`.
- `anchor` `{ sectionId, start, end, exact, prefix, suffix }`: where the
  thread is in the section's text as the document editor saves it (each
  paragraph, sub-heading and list item in order, one per line, a citation
  marker as U+FFFC): `start` and `end` are offsets into that text, `exact` the
  text between them (`end - start` characters, at most 10,000), `prefix` and
  `suffix` up to 32 characters either side. The editor finds a thread at its
  offsets, else by its words and the text around them, else between the text
  either side when its words changed (`comments/anchor.ts`), and sends where
  each thread now is after a save.
- `detached`: true once the text it was on was deleted entirely (AC6). It stays
  in the comments list, quoting `anchor.exact`, and is in no margin.
- `status`: `open` or `resolved`; `resolved` `{ by, at }` while resolved.
- `comments`: each `{ _id, body, by, at, editedAt, deletedAt }`. `body` is
  plain text; `editedAt` is set when its author changes it (shown as
  Edited). A deleted reply is removed; a deleted
  first comment that others reply to keeps its place with `deletedAt` and no
  words; a thread with no comment left is deleted.
- `createdBy` `{ id, name }`, `createdAt`, `updatedAt`.
- `metadata` with the five required fields: `source_type:
  'report_comment_thread'`, `jurisdiction` and `facility_type` from the site,
  `COPE_dimension` (the section draft's, else `all`) and `effective_date`
  (when the thread was started).

Indexes: `{ assessment: 1, createdAt: 1 }` for the list, and `{ assessment: 1,
status: 1 }` for the export's count of open threads.

Who can read and write threads is who can open the assessment, as the work
list has it: its assigned engineer and every knowledge admin
(`opensAssessment` in `assessment.service.ts`), with `reports:comment`. An
archived assessment's threads are read, and take nothing new (409). A comment
is changed or deleted only by its author (403). Comments send no
notifications.

| Route | Does |
| --- | --- |
| `GET /api/assessments/:reference/comments` | `{ threads }`, oldest first, each `{ id, anchor, detached, status, resolved, comments, createdBy, createdAt, updatedAt }`, a comment `{ id, body, by, at, editedAt, deleted }`. |
| `POST /api/assessments/:reference/comments` | `{ anchor, body }` (`body` up to 5,000 characters): starts a thread. 201 with `{ thread }`. |
| `POST /api/assessments/:reference/comments/:threadId/replies` | `{ body }`: a reply, after the comments before it. 201 with `{ thread }`; 409 once a thread has 500 comments. |
| `PATCH /api/assessments/:reference/comments/:threadId/comments/:commentId` | `{ body }`: the author's edit. 200 with `{ thread }`. |
| `DELETE /api/assessments/:reference/comments/:threadId/comments/:commentId` | The author's delete. 200 with `{ thread }`, null once the thread has no comment left. |
| `POST /api/assessments/:reference/comments/:threadId/resolve` and `…/reopen` | 200 with `{ thread }`. |
| `PUT /api/assessments/:reference/comments/anchors` | `{ anchors: [{ id, anchor \| null }] }`: where the editor's last save left each thread; null detaches it. Needs `reports:generate` and the assigned engineer, as saving the text does. 200 with `{ updated }`. |

All but the last need `reports:comment` and an assessment the caller can open
(403 otherwise); 400 for an invalid body, naming each field; 404 for an
unknown assessment, thread or comment; 409 once the assessment is archived.
`GET /api/assessments/:reference/export` also returns `openThreads`, how many
threads are still open, which the Export tab shows as a reminder that never
blocks the export (AC9).

## Ask conversations (AS-01, AS-03)

`assistant_conversations` (`server/src/models/assistant-conversation.model.ts`)
holds the questions asked in the review workspace's Ask tab, kept in
conversations (AS-03): one document per conversation, per assessment and per
user, holding its questions with their answers as `turns`, oldest first. A
conversation is its asker's alone: every read and write is scoped to `userId`
and the assessment, so another user's (a knowledge admin's included) answers
404, the same as one deleted. The tab opens on the latest (`lastAskedAt`).
Questions saved before AS-03, one document each in `assessment_questions`,
are moved here by `npm --prefix server run migrate:ask-conversations`
(one-off, safe to re-run): each user's questions on an assessment become one
conversation, and the old collection is dropped once every question is in one.

| Field | Meaning |
|---|---|
| `assessment`, `userId` | the assessment, and whose conversation it is |
| `title` | its first question, whitespace collapsed and trimmed to 60 characters with "…" (no AI call) |
| `lastAskedAt` | when its last question was asked: the latest conversation is the one the tab opens on |
| `turns` | its questions, oldest first, at most 100 (`MAX_CONVERSATION_QUESTIONS`; a question into a full one is 409 and the tab says to start a new one). Each is below |
| `metadata` | the five required fields: `source_type: 'assistant_conversation'`, the site's `jurisdiction` and `facility_type`, `COPE_dimension: 'all'` (a conversation covers the whole assessment) and `effective_date` (when it was started) |

Each turn:

| Field | Meaning |
|---|---|
| `_id` | the question's id (kept from `assessment_questions` by the migration) |
| `question` | as asked, at most 1,000 characters |
| `proposal` | a request for text for a section (AS-04): the `_id` of its [proposal](#proposed-text-as-04); `null` for a question |
| `guidance` | writing guidance for a section (AS-08): `{ kind, sectionId, label }`, `kind` being `cover` ("What should this section cover?") or `missing` ("What is missing from this section?") and `label` the section as the report heads it ("9. Fire Protection"); `null` for a question. The `question` is then the gateway's own wording of it |
| `gaps` | for `missing` only (AS-08 AC2): `[{ kind, fact, blocksExport, link }]` as the gateway listed them when asked, what blocks the export first. `kind` is the export check's (`pending_findings`, `out_of_date`, `figures`, …) or `no_text`, `table`, `category`, `observation`; `fact` names the section and gives no next step (AC4); `link` is `{ to: 'section', sectionId, subsection?, finding? }` or `{ to: 'observation', observationId }` (`null`: the Observations tab). Absent on other turns |
| `passage` | the text selected in the draft that the question is about (AS-02), or rewritten (AS-04), or `null`: `{ anchor, label, citations, findings }`. `anchor` is a comment thread's (`{ sectionId, start, end, exact, prefix, suffix }`, see [Report comment threads](#report-comment-threads-rv-03)), never moved: the Ask tab finds the passage again from its words, or says "Text deleted". `label` heads its section ("9. Fire Protection"); `citations` are the refs the draft holds in the blocks it is in; `findings` the keys (`0.2`) of the findings it is in |
| `status` | `answering` from the save until the answer ends; then `complete`, `stopped` (cut off part-way: the engineer left, or search or the model failed after some of it was shown) or `failed` (nothing answered) |
| `statements` | `{ text, citations: [{ ref, kind, quote, verified, described }], differs?, supported?, paragraph? }` (`supported` and `paragraph` on proposed text, AS-04): `ref` is `O:<observation id>`, `C:<chunk id>` (a standard), `P:<chunk id>` (a past report) or `T:<section>` / `T:<section>.<part>` (the report template's definition of a section or one of its parts, AS-08); `kind` is `observation`, `standard`, `report` or `template`; `verified` says whether the quoted words were found in the source; `described` is true when they are only in a picture's AI description (KB-02), absent on older answers; `differs: true` on a line naming where the sources behind a passage disagree (AS-02 AC4), absent otherwise |
| `missing` | what evidence the answer says is missing (AS-01 AC4) |
| `sources` | the cited sources as S4 returned them, by `ref` (AS-03 AC3): a passage's text and Chroma labels, or the observation as it was sent. Read with the documents' details now, as the review workspace reads a draft's |
| `confidence` | `high`, `medium` or `low`, worked out from the checks (see [services](services.md#asking-about-an-assessment-s4-as-01)); `null` when nothing was answered |
| `error` | `{ step, cause, at }` when it stopped, else `null` |
| `provider`, `model`, `promptVersion` | what wrote the answer (AS-03 AC3), from its trace's `provider` (S4's `LLM_PROVIDER`), `model` and `prompt_version`; `null` while answering, or when S4 was never reached |
| `askedAt`, `answeredAt` | when it was asked, and when its answer ended (`null` while answering) |
| `trace` | the run (AS-01 AC6): `story`, `pipeline` (`retrieve`, `assemble`, `generate`, `guardrail`), `provider`, `model`, `effort`, `prompt_version` (`as01-v1`, `as02-v1`/`as02-v2` from AS-02, `as08-v1`/`as08-v2` for what a section should cover, with a `guide` block: `kind`, `section_id`, `template_parts`, `template_parts_cited`), `scope` (jurisdiction, facility type, the standard ids searched, how many observations), `retrieved` (the observation ids and chunk ids given to the model), `passage` (AS-02: `section_id`, `chars`, `citations`, `findings`, `findings_in_passage`, or `null`; never its words), `reranked`, `guardrail` (`passed`, `kept`, `dropped` lines with why, `unverified_citations`, `described_citations`: quotes only in a picture's AI description, KB-02), `timings_ms` per step, `privacy` (`enabled`, `masked_count`, never the mapping) and `generated_at`. Never the masked text |

- A question is saved (pushed onto its conversation, or as the first of a
  new one) before S4 is asked, so it is kept even if the answer fails; the
  answer, sources, provider, model, times and trace are written into the
  same turn once the stream ends. A conversation deleted while an answer is
  written stays deleted.
- The evaluation harness can replay a turn from its `question`, `passage`
  and the trace's `scope`, and score it against its `statements`, `sources`
  and `guardrail` (AS-03 AC3).
- A `missing` turn (AS-08) is saved complete at once, with no provider, model
  or prompt version: its trace is `{ story: 'AS-08', guide: 'missing',
  pipeline: ['check'], section_id, gaps, blocking, kinds, generated_at }`,
  counts only, never the facts' words. It counts against no question limit.
- Never part of the report (AS-03 AC4): the export reads nothing here, and
  asking, starting or deleting a conversation adds no version to
  `report_section_versions`, no entry to `review_audit_log`, and nothing to
  `report_comment_threads` (AS-02 AC5).
- On an archived assessment conversations are only read: asking and deleting
  answer 409 (AS-03 AC5).
- Deleting a conversation is permanent and deletes its questions and answers.
  Its paid calls stay in `ai_calls` (feature `ask`, and `retrieval` for
  Cohere, with the assessment's `reportId`).
- The browser never gets a turn's `provider`, `model`, `promptVersion`,
  `answeredAt` or `trace`.
- Index `{ assessment, userId, lastAskedAt: -1 }`.

| Route | Does |
| --- | --- |
| `GET /api/assessments/:reference/ask` | `{ scope, archived, conversations, conversation, questions }`: the user's conversations, latest first (at most 100), each `{ id, title, startedAt, lastAskedAt, questions }` (a count); the latest, and its questions oldest first; whether the assessment is archived; and what a new question searches. |
| `GET /api/assessments/:reference/ask/conversations/:id` | `{ conversation, questions }` for one of the user's conversations. |
| `DELETE /api/assessments/:reference/ask/conversations/:id` | Deletes it for good. 204. |
| `POST /api/assessments/:reference/ask` | `{ question, passage?, conversation?, propose? }`: asks into that conversation, or starts a new one without it; `propose` asks for text for a section instead (AS-04, [Proposed text](#proposed-text-as-04)). `{ guide: { kind, sectionId }, conversation? }`, with no question, asks for writing guidance instead (AS-08): `cover` for Sections 4 to 12, `missing` for Sections 2 to 12. Server-sent events, the first (`question`) naming the conversation it went into. |

All need `reports:ask` and an assessment the caller can open (403
otherwise); 404 for an unknown assessment, or a conversation that is not the
user's or was deleted; 409 once the assessment is archived (asking and
deleting) or when the conversation is full; 429 over the question limits.
A conversation's 404, the 409s and the 429 also carry the `cause`, `at` and
`next` step the tab shows.

## Proposed text (AS-04)

`report_text_proposals` (`server/src/models/report-text-proposal.model.ts`)
holds text drafted or rewritten for one of Sections 4 to 12 from the Ask tab:
one document per request, made by `text-proposal.service.ts`. The turn that
asked for it in `assistant_conversations` points to it (`proposal`). It belongs
to the report once inserted: the review workspace reads the sources inserted
text cites from here (never from the conversation, which the export may not
read), and deleting a conversation leaves it. Only its asker sees and inserts
it; the assigned engineer accepts or deletes its text in the section.

| Field | Meaning |
|---|---|
| `assessment`, `sectionId` (`4`-`12`), `label` | the section, and how the report heads it ("10. Exposures") |
| `kind` | `draft` (new text) or `rewrite` (of the paragraphs a selection is in) |
| `userId`, `conversation`, `turn` | who asked, and where |
| `request` | what was asked, at most 1,000 characters |
| `choices`, `subsection` | a draft: the subsections it can go at the end of (`{ index, heading }`, none for a section with no draft: its text before any subsection, `-1`), and the one it goes in, as the model suggested or the engineer chose |
| `replaces` | a rewrite: `{ from, to, words, citations }`, the text blocks it replaces (their order in the section's text), their words then, and what they cite in the drafting set; else `null` |
| `base` | `{ version, draft, signature }`: the section's newest version (0 for none), saved draft and a SHA-256 of its text when it was proposed. Insert refuses (409 `stale`) once any differs (AC6) |
| `status` | `drafting`, then `proposed` (with text) or `failed`; `inserted` once in the section; then `accepted`, `deleted` or `undone` |
| `sentences` | `{ text, citations, supported, paragraph }`: each sentence, the citations that count (as an answer's), `supported: false` with none (AC3), and its paragraph from 0 |
| `missing` | what evidence S4 said was missing; not part of the text |
| `sources` | the cited sources as S4 returned them, by citation ID: a standard passage's text and Chroma labels, or an observation as it was sent |
| `provider`, `model`, `promptVersion` | what wrote it, from S4's trace (`as04-v1`, `as04-v2`) |
| `insertion` | `{ version, previous, signature, at, by }`: the version Insert or Replace made, the section's text just before (what Undo restores), a signature of the text it made (Undo refuses once it differs), who and when; `null` until inserted |
| `settled` | `{ action, at, by }`: the last Accept (`accepted`), Delete (`deleted`) or Undo (`undone`); `null` before |
| `metadata` | the five required fields: `source_type: 'report_text_proposal'`, the site's `jurisdiction` and `facility_type`, the section's one category (else `all`) as `COPE_dimension`, and `effective_date` (when proposed) |

Indexes `{ assessment, userId }` and `{ assessment, sectionId, 'insertion.at' }`.

Inserted text is a section version's paragraphs marked `ai: <proposal _id>`
(see [Report section versions](#report-section-versions-rv-08-rv-06)), each
sentence then its citation markers. Whether text awaits Accept is read from the
section's current version, not from `status`: a version restored from the
history can bring it back. A sentence is still unsupported while it is in a
paragraph of its proposal's text word for word with no citation marker
straight after it (`section-document.ts` `unsupportedAiText`, the client's
`aiText.ts`). `GET …/review` gives each section `aiDrafts` (each
insertion awaiting Accept: `{ id, kind, request, unsupported, insertedAt,
insertedBy }`) and `review.aiText` (`{ pending, unsupported }`), and adds the
passages and observations inserted text cites to its `sources` and
`observations`. Either count makes the section `needs_review`; text awaiting
Accept is not "Edited by you".

| Route | Does |
| --- | --- |
| `POST /api/assessments/:reference/ask` | with `propose: { kind: 'draft', sectionId }`, or `{ kind: 'rewrite' }` and a `passage`: asks for text (`reports:generate` too, and the assigned engineer). The turn's answer carries `proposal`. |
| `POST /api/assessments/:reference/proposals/:id/insert` | `{ subsection? }`: a draft's text at the end of its subsection, as the section's next version. |
| `POST /api/assessments/:reference/proposals/:id/replace` | a rewrite's text in place of the paragraphs it rewrote. |
| `POST /api/assessments/:reference/proposals/:id/undo` | the section's text from before the insert, as its next version (`restoredFrom` the version or draft it was), while nothing changed since. |
| `POST /api/assessments/:reference/proposals/:id/accept` | the text kept as the engineer's (no `ai` mark), refused while a sentence is unsupported. |
| `POST /api/assessments/:reference/proposals/:id/delete` | the text taken out. |

The proposal routes need `reports:generate` and the assigned engineer (403),
on an assessment neither archived nor finalised (409); insert, replace and
undo also the proposal's asker (404 otherwise). Each answers `{ proposal,
workspace }`. Refusals carry `cause`, `next`, `at` and `code`: `stale` (the
section changed since; AC6), `drafting-set` (a standard it cites is no longer
selected; AC4), `unsupported` (Accept with a sentence unsupported; AC3),
`state`, `target`, `moved` or `finalised`.

## Report comparisons (RV-13)

`report_comparisons` (`server/src/models/report-comparison.model.ts`) holds one
document per run of Compare with previous report: an assessment compared with
an earlier finalised report of the same site. It is kept apart from the report:
nothing here writes a section, version, review log entry or finding, and the
export never reads it (CLAUDE.md). Written by `report-comparison.service.ts`;
the rules are `report-comparison-rules.ts` (`rv13-rules-v1`). Each document has:

- `assessment`, and `previous`: the report compared with, `{ assessment,
  reference, siteVisitDate, engineer: { id, name } }` (its lead engineer as they
  were named then).
- `status`: `done`, or `failed` with `error` (the reason shown with its time).
  A failed run holds no items; the tab shows the latest `done` run and a
  failure newer than it.
- `previousItems`: the previous report's findings and recommendations as they
  were compared, in report order: each paragraph and list item of Sections 4 to
  12 as the report reads it (`currentDocument`), and each accepted OFI. Each has
  a `key` (`P:<section>:<finding>`, `P:<section>:b<n>` for the engineer's own
  text, `P:3:<OFI id>`), its `label` for S4 (`P1`…), `kind` (`finding` or
  `recommendation`), `sectionId`, `section` ("9. Fire Protection"), `heading`
  (subsection, or an OFI's number and title), `quote` (the report's words,
  never the model's), `context` (an OFI's Observation column), `severity` (the
  highest of the observations it cites, as its draft was given them),
  `priority` (an OFI's), `categories` and `location`.
- `sources`: the current evidence as it was compared: observations with words
  (`O:<id>`), draft findings as reviewed (`F:<section>:<draft id>:<finding>`)
  and accepted OFIs (`R:<id>`), each with `label` (`O1`, `F1`, `R1`), `kind`,
  `section`, `title`, `text`, `severity` (the engineer's only: one still to
  check is null), `priority`, `categories`, `location`, `observations` (the
  observation it is, or those it cites), `finding`, and `textHash` and
  `tagHash`: its words and its tags (category, severity, location, priority)
  then. A source whose hashes differ now, or that is gone, makes the comparison
  out of date.
- `items`: the outcome for each previous item after the rules: `key`,
  `outcome` (`fixed`, `improved`, `unchanged`, `worse`, `not_checked`, or null
  while sources disagree), `suggested` (the model's), `sources`, `disagree`,
  `possible` (source keys), `reason`, `missing`, `confidence`, `figures` (`name`,
  `previous` and `current` as written, `source`, and `difference` worked out in
  code, or a `note` saying why not) and `corrections` (what the rules changed:
  `no_source`, `severity`, `omitted`, `figure`). New items are not stored: they
  are worked out on read from the sources no item is compared with.
- `decisions`: appended, never changed. Each records an item's whole state after
  it (`item`, `action` (`accept`, `outcome`, `pair`, `unpair`, `dismiss`,
  `restore`), `outcome`, `sources`, `note`, `dismissed`), `by` `{ id, name }`,
  `at`, and `carriedFrom` (the comparison it was copied from by Compare again,
  else null). An item reads its latest decision that chose an outcome or
  sources; dismissing and restoring only hide and show it.
- `recheck`: items Compare again flagged for another look, with the reason.
- `dropped`, `provenance` (`provider`, `model`, `effort`, `prompt_version`,
  `rules_version`, `generated_at`, `privacy: { enabled, masked_count }`; null
  for a failed run), `createdBy` `{ id, name }`.
- `metadata`: `source_type: 'report_comparison'`, `jurisdiction` and
  `facility_type` from the site, `COPE_dimension: 'all'` (it covers the whole
  report), `effective_date`.

Index: `{ assessment, previous.reference, createdAt: -1 }`.

`npm --prefix server run seed:comparison` adds a demo to try it on: Kestrel
Frozen Foods' Tuas Cold Store (`SITE-9101`) with four of Alex's visits,
`RPT-2026-9101` (finalised, one observation), `RPT-2026-9102` (finalised, with
drafted Sections 7 to 10 and two accepted OFIs: the previous report),
`RPT-2026-9103` (eight observations written to give each outcome) and
`RPT-2026-9104` (no observations). It makes no AI call; pressing Compare does.
It refuses to add anything when one of those references, the site code or the
client name is already used by other data. `seed:comparison:remove` removes
only what is at that site, its comparisons included and any assessment created
there while trying it. Run `npm run seed` first.

| Route (under `/api/assessments/:reference/comparison`) | Does |
| --- | --- |
| `GET /` | The tab: `{ previousReports, previous, canChange, readOnly, observations, comparison, failure, running }`. `?previous=<reference>` picks the report; the latest earlier finalised one otherwise. `comparison` is the latest run against it, with its items as decided (New ones included, in the tab's order), `counts`, `summary`, `sources` and `outOfDate` (`{ summary, changes }` naming what was added, deleted, retagged or edited since, or null). `assessments:view` and its engineer or a knowledge admin: 403 otherwise, 404 a report that is not an earlier finalised one. No S4 call. |
| `POST /` | `{ previous }`: runs a comparison through S4. 201 with the tab; 400 no report named; 403 not the assigned engineer; 404; 409 archived, no saved observation, nothing to compare or a run under way; 503 `{ error, failedAt }` when S4 failed (kept as a failed run; the last comparison stays). `reports:generate`. |
| `POST /:comparisonId/items/:item/decision` | `{ action, outcome?, sources?, note? }` (note up to 500 characters): one decision on one item of the latest comparison. 200 with the tab; 400 (`fields.note` for Fixed with no current source and no note, `fields.outcome` for sources that disagree with no outcome chosen or Not checked with a source); 403; 404 unknown comparison or item; 409 archived, or a newer comparison since. `reports:generate`. |

## Opportunities for Improvement (GN-05)

`report_ofis` holds one document per drafted Opportunity for Improvement (OFI),
the records in the report's Section 3. A draft is a *suggestion* until the
engineer accepts it; only accepted OFIs are in the report. Drafting again
replaces the unaccepted suggestions and leaves accepted OFIs alone. Each
document has:

- `assessment`, and `state`: `suggested` or `accepted`, with `acceptedAt` and
  `acceptedBy` (the engineer's user `_id`) once accepted.
- The model's fields: `title`, `category` (Management Programs, Physical
  Protection or Other), `type`, `description` (the technical basis),
  `observation` (why it was raised here), `likelihood`, `consequence` and
  `effort`. The value lists are `rag-service/app/generation/ofi.json`, taken
  from Marsh's template; `type` is provisional until Marsh sends its RQR
  sub-categories.
- `fromRecommendation` (boolean, optional; CP-35): true when the OFI rests on an observation
  whose split note had a recommendation part. Set when the OFI is drafted; shown as "From your
  recommendation". Absent on OFIs from before CP-35.
- `priority` (`Priority 1` to `Priority 4`): the Risk Assessment Matrix's
  value for `likelihood` × `consequence`, set by S4's code, never by the model.
- `observations` (the observation `_id`s it rests on), `standards` (cited
  `C:` IDs), `precedent` (the `P:` ID of the past-report OFI it was adapted
  from, or `null`) and `sources` (those passages, with `doc_id` and
  `headings`).
- `provenance`: `provider`, `model`, `effort`, `prompt_version`,
  `config_version` (of `ofi.json`), `generated_at`, and `privacy`
  (`{ enabled, masked_count }`, as for report sections; PV-02).
- `lossExpectancy` (optional): engineer-entered `current` and `after` pairs of
  `pd` and `bi` amounts in US dollars (null when unknown), with `lossValuesUpdatedBy`
  and `lossValuesUpdatedAt`. Each total is computed on read; it is null until both
  inputs are present. Amounts must be non-negative with at most two decimal places.
- `createdBy`, the engineer's user `_id`.
- `metadata` with the five required fields: `source_type: 'ofi'`,
  `jurisdiction` and `facility_type` from the site, `COPE_dimension: 'all'`
  (an OFI can address any category) and `effective_date` (when drafted).

Not stored, but worked out when the list is read: the OFI `number`
(`<site visit year>-NN`, in report order: Management Programs, then Physical
Protection, then Other, each by acceptance time), `status` (`New`),
`issueDate` (the site visit date). OFI issued by, insurer rec no.,
related RTM ID, client response, advisory comment and loss scenario are left for
people to fill. Loss expectancy is editable in Review on accepted OFIs only via
`PUT /api/assessments/:reference/ofis/:id/loss-values` with `{ current:
{ pd, bi }, after: { pd, bi } }`: redrafting replaces every suggestion, so amounts
entered on one would be lost, and a suggestion answers 409. Only the assigned
engineer on an unarchived assessment can save; the response is the updated OFI
list. No loss figure comes from a model.

| Route | Does |
| --- | --- |
| `GET /api/assessments/:reference/ofis` | `{ suggestions, accepted }`. Each OFI has `status` and `issueDate`; `accepted` is in report order with `number`. 404. |
| `POST /api/assessments/:reference/ofis/draft` | Drafts OFIs from the assessment's usable observations and replaces the unaccepted suggestions (`reports:generate`, assigned engineer only). 201 with the list, 403, 404, 409 (a transcription in progress, or archived), 503 (drafting failed, with the reason). |
| `POST /api/assessments/:reference/ofis/:id/accept` | Accepts a suggestion into the report (assigned engineer only). 200 with the list; accepting twice changes nothing. 403, 404. |

## Site walks (CP-22)

`site_walks` holds one document per site walk: the engineer narrates or types a
whole visit, and the gateway turns it into a proposal of locations and
observations to review. Nothing reaches `assessments` or `observations` until
Create all. Each document has:

- `assessment`, `engineerId` (who started it; only they may change it) and
  `status`: `recording` -> `transcribing` (after Finish walk) -> `proposing` ->
  `ready` -> `created`, or `failed` (a step ran out of retries; Retry restarts
  it). A walk with no recordings skips `transcribing`. `error` is the plain-English reason
  when `failed`.
- `recordings[]`: `seq` (one per (walk, seq); a repeat upload changes nothing),
  `key` (S3), `contentType`, `size`, `durationSec`, and `transcription`
  (`status`: `queued`, `transcribing`, `transcribed` or `failed`; `text`, tidied by
  S5 (CP-27); `spoken`, Whisper's own text kept as evidence, absent before CP-27;
  `segments`: Whisper's `[start, end, text]`, each text tidied by rules; `attempts`; `error`).
- `photos[]`: `photoId` (the client's UUID, so a repeat is recognised), `key`,
  `contentType`, `size`, `recordingSeq` and `offsetSec` (seconds into that
  recording; null if none), and `description` (S5's reading, set while the
  proposal is made).
- `notes[]`: typed notes, `{ seq, text }`. `seq` is shared with `recordings[]`
  (one number is a recording or a note, never both), so the two read in the
  order they were made. Blank text removes a note. Only while `recording`.
- `media[]`: photos, handwritten pages and voice clips the engineer added to
  the proposal by hand (Add observation on the review reuses the Add manually
  screen): `mediaId` (the client's UUID; a repeat changes nothing), `kind`
  (`photo`, `page` or `voice`), `key`, `contentType`, `size`, and for a voice
  clip `transcription` (`status`, `text` (tidied), `spoken` (Whisper's, CP-27), `error`), transcribed on the
  `transcription` queue like a recording. Only while `ready` and Create all has
  not started. Absent on older walks.
- `typedText`: the whole-walk text of walks made before notes existed. Read
  only, no new writes. A walk may hold recordings and notes together; Finish
  needs at least one recording, note or legacy `typedText`.
- `proposal`: `{ locations, observations }`, replaced whole on each save and
  checked against the walk and the assessment first. A location has `ref`,
  `existingId` (an assessment location, or `null` for a new one), `kind`
  (`building` or `elsewhere`), `building`, `floor` and `name`. An observation
  has `ref`, `note`, `copeDimension` (one category or `null`), `severity` (or
  `null` after the engineer clears it), `locationRef` (`null` = needs a
  location), `recordingSeq`, `start`, `end`, `photoIds`, `mediaIds` (its
  `media[]` items; `[]` when none or absent on older proposals) and `check`
  (`severity`, `category`, `location`: Jev was unsure, under 0.70).
- `created`: `observationIds` and `locationIds` (proposal `ref` -> `_id`). The
  observation ids are chosen before anything is created, so a repeated Create
  all makes nothing twice. Each created observation carries a `suggestion`
  entry (CP-24) for every value the proposal's `check` flagged, so that value
  starts marked not sure.
- `metadata` with the five required fields: `source_type: 'site_walk'`,
  `jurisdiction` and `facility_type` from the site, `COPE_dimension: null`
  (a walk has none; each proposed observation carries its own) and
  `effective_date` (when it was started).

At most one walk per engineer and assessment is `recording` at a time (a unique
partial index), so a second tap or device carries on with the same walk.

An observation made by Create all stores `siteWalk` (the walk's `_id`);
responses say `fromSiteWalk: true` for it (or for an older one whose recording
has a `clip`), which the Observations tab marks "From site walk". It has one entry in `recordings[]` that points at
the walk recording's own S3 key and carries `clip: { siteWalk, start, end }`; its
`transcription` is `transcribed` with the text of that part. The page plays it
with the media fragment `#t=start,end`. Its photos are copied into the
observation's own folder in S3, so they outlive the walk. An observation added
by hand may have media and no note; its `media[]` become its own entries: photos
copied like the walk's, voice clips as `recordings[]` at the walk's S3 key
(`transcribed` with the walk's text, or transcribed now if the walk had none),
and pages as `pages[]`, transcribed when created (as Add manually does).

Two BullMQ queues in Redis, worked by the gateway: `transcription` (concurrency
3, 5 attempts, exponential backoff from 5 s; site walk recordings and voice
notes alike, so a busy speech service is retried rather than failed) and
`site-walk-proposal` (concurrency 2, 3 attempts). Job ids are fixed per
recording or walk, so queueing twice runs once.

| Route (under `/api/assessments/:reference/site-walks`) | Does |
| --- | --- |
| `POST /` | Starts the engineer's walk, or returns the one still `recording` (200 / 201). |
| `GET /`, `GET /:walkId` | The walks (newest first, `created` ones too, which the list folds away), or one. |
| `PUT /:walkId/recordings/:seq` | Multipart `recording` and `durationSec`; idempotent; queues transcription. |
| `PUT /:walkId/photos/:photoId` | Multipart `photo`, `recordingSeq`, `offsetSec`; idempotent. |
| `GET /:walkId/photos/:photoId` | The photo's image. |
| `PUT /:walkId/media/:mediaId` | Multipart: exactly one `photo`, `page` or `recording`, added to the proposal by hand; idempotent; only while `ready`; queues a voice clip's transcription. |
| `GET /:walkId/media/:mediaId` | That item's file (Range supported). |
| `PUT /:walkId/text` | `{ text }`: the typed walk. |
| `POST /:walkId/finish`, `/retry` | Ends recording; re-runs what failed. |
| `PUT /:walkId/proposal` | Saves the reviewed proposal (only while `ready`). |
| `POST /:walkId/create` | Create all: `{ locationIds, observationIds }`; idempotent. |
| `DELETE /:walkId` | Discards a walk not yet `created`. |

Writes need `assessments:edit` and the engineer the assessment is assigned to
now, not the one who started the walk (RV-11: after a reassignment the new
engineer carries on its walks, and the list shows every walk on the assessment);
reads need `assessments:view`. Ready and failed walks notify that same current
engineer (`notifications` purposes `site_walk_ready` and `site_walk_failed`,
`kind: inbox`, `context: { reference, walkId, client, site, reportDue? }`).
`retries` counts the times the engineer pressed Retry; it is the only thing that
tells one failure of a walk from the next, so a retry that fails again notifies
again.

## Pre-survey checklists (CP-30)

`checklists` holds one document per generated checklist. Generating again adds
a document and the latest is shown; earlier ones are kept (CP-32 carries the
engineer's changes over from the latest). Each document has:

- `assessment`, and `facilityType` and `jurisdiction`: the site's when it was
  generated.
- `standards`: the knowledge-base standards the engineer kept in scope
  (`id`, `title`, `sourceType`, `standardNumber`, `edition`), as they were then.
- `items`, in report order, each with its own `_id` for later stories to refer to:
  `area` (a section, `'6'` to `'12'`, or `'hazards'`), `subsection`, `origin`
  (`template`; `standard` or `hazard`, written by the model; `hazard_list`,
  the hazard list's own item when the model wrote none; or `manual`, added by
  the engineer, CP-32), `hazard` (the configured hazard's id),
  `text`, `fields` (the template subsection's fields), `COPE_dimension` (a
  list), `citations` (`ref`, a `C:` ID; `quote`; `quoteFound`; `quoteDescribed`,
  true only when the words are only in a picture's AI description, KB-02, else
  absent), and `flags`
  (`uncited`: it rests on no passage; never on a template or `manual` item).
  `status`: `active`, or `removed` by the engineer (CP-32), kept so it can be
  restored and stays removed when generated again. `prefill` (`null`) is kept
  for CP-34. `edited` (CP-32): `{ at, by: { id, name }, was: { text,
  COPE_dimension, citations } }` once the engineer edits a generated item,
  `was` being the item as generated, which the next generation is matched
  against; else `null` (an engineer's own item is never `edited`). `removed`:
  `{ at, by: { id, name } }` while removed, else `null`. `check` is a mark made on site
  without an observation (CP-31): `{ mark: 'not_seen' | 'not_applicable', at,
  by: { id, name } }`, else `null`. `carried` lists the `_id`s of the same item
  in earlier checklists of the assessment, newest first (see below).
- `areas` (`id`, `title`) and `hazards` (`id`, `name`, `standards` it is
  checked against, `inScope`: those that were in scope).
- `sources`: the cited passages by `C:` ID, with their text and Chroma labels.
  A passage the engineer chose (CP-32) has `text`, `doc_id`, `headings`,
  `page_start` and `page_end`; a regenerated checklist keeps the passages its
  carried-over references cite.
- `provenance`: `provider`, `model` (`null` when no standard was in scope, so
  no model was called), `effort`, `prompt_version`, `checklist_version` (of
  `checklist.json`), `template_version` and `generated_at`.
- `createdBy`, the engineer's user `_id`.
- `metadata` with the five required fields: `source_type: 'checklist'`,
  `jurisdiction` and `facility_type` from the site, `COPE_dimension: 'all'`
  (each item carries its own) and `effective_date` (when generated).

| Route | Does |
| --- | --- |
| `GET /api/assessments/:reference/checklist` | `{ scope, standards, checklist }`: the site's facility type and country, the standards that apply to it now (each with `uploadedAt`), and the latest checklist or `null`. Anyone who can view the assessment. 404. |
| `POST /api/assessments/:reference/checklist` | `{ standardIds }`: generates from those standards and saves it as the latest (`reports:generate`, assigned engineer only). 201 with the same body as the GET, plus `carryOver: { kept, dropped, mayReplace }` (CP-31): how many answers were kept, the text of each item whose answer was not, and the ids of the new items that may replace those (unmatched, in the same section or risk; none for a first checklist); 400 (a standard that doesn't apply), 403, 404, 409 (archived), 503 (S4 failed, with the reason). |
| `PUT /api/assessments/:reference/checklist/items/:itemId/mark` | `{ mark }`: `not_seen`, `not_applicable`, or `null` to clear it, on an item of the latest checklist (CP-31 AC4; `assessments:edit`, assigned engineer only). No observation is saved and no capture session is needed. 200 with the same body as the GET; 400, 403, 404 (not on the latest checklist), 409 (archived, an observation checks the item, or it is removed). |
| `POST /api/assessments/:reference/checklist/items` | `{ area, subsection?, hazard?, text, COPE_dimension }`: adds the engineer's own item (`origin: 'manual'`) after its place's items (CP-32; `assessments:edit`, assigned engineer only). `area` is a section of the checklist, `subsection` one of its template subsections or null; or `'hazards'` with a configured `hazard`. `COPE_dimension` one or more, stored in C-O-P-E order. 201 with the same body as the GET plus `itemId`; 400 (doesn't fit), 403, 404 (no checklist), 409 (archived). |
| `PATCH /api/assessments/:reference/checklist/items/:itemId` | Any of `{ text, COPE_dimension, citations }` (CP-32 AC1-2). `citations` replaces the references: each `{ ref: 'C:<id>', quote }`, an empty quote taking the passage's first sentence. A generated item records `edited`. 200 with the same body as the GET; 400 (a passage not in the checklist's standards, no longer applying, or unknown), 403, 404, 409 (archived, or removed), 503 (S4 failed). |
| `POST /api/assessments/:reference/checklist/items/:itemId/remove`, `/restore` | Removes an item (`status: 'removed'`) or puts it back (CP-32). A template item, a priority risk's last item and an item an observation answers are refused (409, saying what to do instead). 200 with the same body as the GET; 403, 404, 409 (archived). |
| `GET /api/assessments/:reference/checklist/passages?q=` | `{ results: [{ ref, documentId, text, headings, pageStart, pageEnd }] }`: S4's keyword search of the latest checklist's standards that still apply to the site, best first (CP-32 AC2). Anyone who can view the assessment. 400 (no words), 404, 503. |
| `GET /api/assessments/:reference/checklist/pdf` | The latest checklist as an A4 PDF to take on site (CP-32 AC4-5), `<reference> checklist <YYYY-MM-DD>.pdf`. Anyone who can view the assessment. 404 (no checklist), 503 (Chromium missing or failed). |

A standard applies when it is an FM, NFPA or local standard labelled with the
site's facility type and country, or `all`, has finished ingesting, and is not
withdrawn or needing review (`knowledge-document.service.listApplicableStandards`).

### Checks on site (CP-31)

An item is answered on site in one of two ways:

- **Confirmed or Differs**: an observation, saved through `POST
  .../observations` with `checklistItem: { itemId, result }`, stores
  `checklistItem: { checklist, item, result, text }` (see Observations). The item is
  checked while an observation not deleted links to it, by its `_id` or one in
  its `carried`, so deleting the observation unchecks it and restoring it
  checks it again (AC5). Nothing on the checklist changes, except that the
  item's mark, if any, is cleared.
- **Not seen or Not applicable**: the item's `check` mark.

The GET reads each item's `check` as `{ result, at, by, observation: { id,
location } | null }` (the latest linked observation, else the mark), or `null`
while unchecked. Only one observation checks an item at a time: saving
another, or marking it, answers 409 until that observation is deleted.

Regenerating carries answers over. A new item is the same as an earlier one
when it is the same template subsection (by area and subsection), the same
hazard's own item (by hazard), or a model-written item of the same origin in
the same section or risk (by area and hazard, not subsection, which the model
varies) that cites a passage the earlier one cited or is worded the same. The
model rewords its items on every run, so matching on wording alone kept no
answers on its items. Where several could pair, the most alike are paired
first (same wording, then shared words, preferring the same subsection), each
item once. A new item takes the earlier item's mark, and that item's `_id`
and `carried` as its own `carried`, so the observations linked to the earlier
item answer it too. Observations are never rewritten. An answered item with
no match stays answered on the earlier checklist only; its observation stays
an ordinary observation, `carryOver.dropped` names it, so the engineer knows
to answer it again, and `carryOver.mayReplace` lists the unmatched new items
in its section or risk.

### Customising (CP-32)

Regenerating also carries the engineer's changes over (AC3). An edited item is
matched as it was generated (`edited.was`), by the same rules as answers; the
new item that matches takes the engineer's wording, categories and references,
and its `edited.was` becomes the new generated item, for the next time. A new
item matching a removed one comes in removed. The engineer's own items, and
edited items no new item matches, are copied as they are, after the new items,
with `carried` and their mark, so their answers stay too. Removed items no new
item matches are dropped. If every item of a priority risk would come in
removed, the first is restored, so each risk keeps one. The response's
`carryOver.changes` counts the `{ edited, added, removed }` items kept.
A removed item can't be marked or answered (409) until restored.

## Checklist additions (CP-37)

`checklists.items[].origin` also takes `past_report` (a question drawn from a past Marsh report of
the same site type and country, cited by passage; the saved `sources[ref]` holds the report's
`title` and `doc_id`) and `fixed` (copied from `checklist_fixed_items`; never cited, never
`uncited`). Fixed items sit in `area: 'fixed'` ("Always check") unless the admin gave a section
the checklist has. `checklists.notes` is a list of short notes for the engineer; today it holds
the "no past Marsh reports match" note when S4 found none. The DTO adds `fixed` and `sourceReports`
to each item and `notes` to the checklist.

`checklist_fixed_items` holds the admin's fixed questions, one document per question: `facilityType`
(one of the site types), `text` (1-500 characters), `area` (a section id or null), `removed`
(`{at, by}` or null: soft delete, so Restore works) and `metadata` (`source_type: "checklist"`,
`jurisdiction: "all"`, `facility_type`, `COPE_dimension: "all"`, `effective_date`). Seeded once at
server start from `services/checklist-fixed.json` (placeholder test data until the real list
arrives). Edited only through `/api/settings/checklist` (`knowledge:manage`): `GET /` (site types and
every item), `POST /`, `PATCH /:id`, `DELETE /:id` (remove), `POST /:id/restore`. Editing the list
does not change checklists already generated.

## Knowledge documents (IN-01, KB-01, IN-07)

`knowledge_documents` holds one record per accepted upload, or per standard
entered by hand (IN-18, see "Manual entry" below). Its `_id` is the
permanent document identifier; chunk ids in Chroma are `<_id>:<n>`.
`fileName` is the original name. The unaltered PDF is in S3 at
`knowledge/<_id>.pdf` (flat: no folder per source type, because a corrected
source type would leave the file in the wrong folder); the record keeps `file`
(`key`, `contentType`, `size`, `sha256`). A Word (DOCX, DOC), PowerPoint
(PPTX, PPT), RTF or ODT upload, recognised by its bytes, is converted to PDF at upload (Gotenberg, `CONVERTER_SERVICE_URL`), and that
PDF is what S3, `file` and every later step hold. The record then also keeps
`original` (`contentType`, read from the file's bytes, plus `size` and
`sha256`) so a repeat upload of the same file is still recognised; the
uploaded file's bytes are not stored. `original` is absent for a PDF upload.

The details are read from the PDF at upload (IN-05, see "Automatic labelling"
below) and corrected by the admin (KB-01). The source type decides which apply:

| Field | Standard (`fm_standard`, `nfpa_standard`) | Local standard (`local_standard`) | Past report (`marsh_report`) |
| --- | --- | --- | --- |
| `title` | required | required | required |
| `issuingBody` | set from the source type: `FM Global` / `NFPA` | free text per document, optional, up to 100 characters (blank = none); read from the file by labelling (`issuing_body`), never Unconfirmed | set: `Marsh` |
| `edition` | required, a four-digit year, e.g. `2022` | required, as for a standard | absent |
| `standardNumber` | required, the designation without the issuing body, e.g. `13` or `2-81` (IN-07 matching identity; the labeller's `standard_number`) | required, as for a standard, e.g. `CP 52` | absent |
| `metadata.effective_date` | the edition's effective date | the edition's effective date | the report date |
| `metadata.jurisdiction` | two-letter code, or `all` (all countries; the default) | two-letter code only, never `all` (default `SG`) | two-letter code (default `SG`) |
| `metadata.facility_type` | optional; `all` unless the admin picks one | optional; `all` unless the admin picks one | required, one facility type |

`jurisdiction: 'all'` is the only value that isn't a two-letter code; like
`facility_type: 'all'`, retrieval must treat it as matching any site. Every
passage (chunk) in Chroma carries its document's labels (`source_type`,
`jurisdiction`, `facility_type`, `effective_date` as `YYYY-MM-DD`) next to the
pipeline's `doc_id`, `headings`, pages and `bbox`: the worker adds them at
ingest, and a correction rewrites them in place (KB-01). An Unconfirmed detail
(IN-05) is left out of the passage, since Chroma can't store null, so no filter
can match it.

A passage read from a table, formula or picture may also record its **region**: the
part of the original page a citation shows (KB-02). `bbox` can't serve: a table
passage's `bbox` also holds the prose, captions and pictures in its chunk, and a
formula passage's is the whole chunk. Only a described picture's `bbox` is the
picture alone.

| Key | Meaning |
|---|---|
| `region_kind` | `table`, `formula` or `picture`; absent for plain text |
| `region_bbox` | flat `[l, t, r, b, …]` in PDF points from the page's bottom-left, only the boxes to show |
| `region_pages` | the page of each box in `region_bbox`, in the same order |

`bbox`/`bbox_pages` stay as they are (the chat's PDF tab outlines the whole passage
with them). Ingestion writes the region keys (IN-19, `chunker._region`): a table's
passages, every row group included, hold that table item's boxes; a formula holds its
FORMULA item's boxes, or the chunk's when no single item is the equation; a described
picture, or a table reread as one, holds the picture's boxes. A plain text passage, and
the prose left when a table doesn't read, have none. A box Docling measured from the
page's top is flipped with the page's height. Passages ingested before IN-19 have no
region keys: S4 then gives a described picture its `bbox` as its region, and every
other passage none.

Knowledge documents carry no `COPE_dimension` (an exception to the
five-field rule): each passage carries its own `section` instead (IN-05).
During ingestion, a past report's passage gets the template section it sits
in, found from the PDF's fonts: a line in the section-title size whose text
is close to one of the Global PRE template's 12 titles (`Purpose and Scope`
… `Business Interruption`; titles only, never section numbers, since reports
number them differently), taken by the page the passage starts on. Anything
after the report's last section is `Appendix`. Two more values keep "no
section" apart from "unknown section": `Not applicable` for a standard's
passages and a report's pages before its first section (cover, survey
details, contents); `Undefined` for a report passage whose section the rule
can't tell (it runs into a page where a new section starts, the report has no
titles the rule finds, it has no page, or the source type was Unconfirmed at
ingest), meant for a person to label. The rule
is in `microservices/ingestion-service/app/pipeline/sections.py`. A relabel
never sends `section`, so a correction keeps each passage's own.

Each passage also carries `status`: `active`, `withdrawn` (KB-01) or
`needs_review` (IN-05: the document has an Unconfirmed detail; IN-07: it has a
`match`). The rule, in the worker and the gateway alike: `withdrawn` if the
document is withdrawn, else `needs_review` if `unconfirmed` is non-empty or
`match` is set, else `active`. The worker indexes every passage as
`needs_review`, so a document mid-ingest is never searchable, then writes the
final status once the match step has run. A correction, a decision, withdraw and
reinstate rewrite it in place (reinstating a document that still has
Unconfirmed details or a match gives `needs_review`). Retrieval returns only passages that are neither
`withdrawn` nor `needs_review`. Passages indexed before the status label
existed have no `status`; retrieval treats that as active.

#### Automatic labelling (IN-05)

At upload the gateway asks the ingestion service's `POST /label` to read the
PDF's first `LABEL_PAGES` pages (default 20; pages without a text layer in the
first 5 are OCR'd) and fill in the seven details. A detail the models are not
confident about is **Unconfirmed**: stored as `null` in `metadata` (or no
`edition`), the one exception to the CLAUDE.md metadata rule besides
uncategorised observations. The title falls back to the file name, and
`issuingBody` is `null` while the source type is Unconfirmed. Extra fields:

- `unconfirmed`: the Unconfirmed detail names (`source_type`, `title`,
  `edition`, `standard_number`, `effective_date`, `jurisdiction`,
  `facility_type`); a report never lists `edition` or `standard_number`. Non-empty means the document **needs review**. Written by the
  gateway at upload and emptied by a correction (which must give every
  detail); the worker reads it to choose the passages' `status`. The API returns
  it in camelCase.
- `labelling`: `{ labelledAt, details: { <detail>: { value, confidence,
  evidence: { page, quote } | null, model, source } } }`, what labelling found
  (`source: 'auto'`). A correction sets each detail's `value` and `source:
  'admin'`. Absent when labelling failed, in which case every detail is
  Unconfirmed.

- `authorityTier`, `tierSource` (RT-04): the authority tier an admin chose
  (`national_code`, `manufacturer_rating`, `marsh_precedent` or
  `international_standard`) and `'admin'`. Both are absent until an admin saves a
  tier, so there is no migration: the API suggests a tier on read from the source
  type (`local_standard` to national code, `fm_standard` to manufacturer rating,
  `marsh_report` to Marsh precedent, `nfpa_standard` to international standard) and
  sends `tier: { value, source: 'auto' | 'admin' }`, or `tier: null` when the source
  type is Unconfirmed (it ranks last). Kept outside `metadata` and not in Chroma;
  rag-service gets it per request from the gateway. A correction that changes the
  tier also adds a history version carrying the tier before (`authorityTier`).

`status` is `queued` (set by the gateway), or `awaiting_type` when labelling
couldn't read the source type (IN-19): such a document is stored but not
queued until an admin chooses a type (`POST .../source-type`), so it is never
ingested or redacted as an unknown type. Then `processing`, `complete` (with
`result`: `chunksIndexed`, `tablesCaptured`, `imagesCaptured`) or `failed`
(with `error`, the reason shown to the admin), all set by the ingestion worker,
which also records `startedAt` and `finishedAt`. An admin can stop a queued or
processing document; it then ends as `cancelled`, not `failed`, and remains
retryable. `cancelRequestedAt` marks an active run waiting for the worker to
stop at a safe checkpoint, and `cancelledAt` marks terminal cleanup. Rejected
uploads are never stored.

`retryCount` tracks how many times a knowledge admin has pressed Retry on a
failed or cancelled document. It is incremented atomically — inside the same
`failed`/`cancelled → queued` status flip in `retryIngestion` — so it counts
human retries only, never automatic BullMQ re-runs of a stalled job. Its value
is never shown to the user; its sole purpose is to make each retry's ingestion
notification distinct: `retryCount` is carried in `context.attempt` of the
notification payload, which `createNotification`'s dedupe key includes, so a
document that fails, is retried, and fails again produces a second notification
rather than being deduped into silence. Starts at 0; the `knowledge_documents`
schema enforces that with `default: 0`.

A `complete` document is **active**: it is what search can use, and the only
kind the knowledge base lists or lets the admin correct (KB-01). A correction
overwrites the details in place and keeps what it replaced in `history`; the
last save wins. `history` is an embedded list, oldest first, of earlier
versions: `{ title, issuingBody, edition?, standardNumber?, metadata (all five labels),
replacedAt, replacedBy: { id, name } }` (`replacedBy` is the signed-in user).
A save that changes nothing adds no version. Restoring is an ordinary
correction with an old version's details, so the details it replaces become a
new version. The API returns `history` newest first. If the
ingestion service cannot relabel the passages, the gateway writes the old
details and history back (no transactions on standalone MongoDB), so a failed
relabel leaves both on the old labels and records no version. Not covered: two admins saving the same
document at once, or a relabel that succeeds but whose reply is lost.

An active document can be **withdrawn** (KB-01): `withdrawn: { at, by: { id,
name } }` is set (`by` is the signed-in user), and it is absent while the
document is active. `status` stays `complete`. The document is still listed, but
shows as Withdrawn, its passages are skipped by search, and it can't be
corrected. Reinstating removes `withdrawn` and records no one. Only the latest
withdrawal is kept. As with a correction, a failed relabel puts `withdrawn` back
as it was. The API returns `withdrawn` as `{ at, by } | null`.

`handled: { at, by: { id, name } }` (F-10) records who last corrected, decided on
(keep both, supersede, add as older, discard the other), retried or cancelled the
document; it is absent on older documents and the API returns `{ at, by } | null`.
Withdrawing keeps using `withdrawn`. A discarded document is gone, so it has none.
A failed correction or re-queue puts `handled` back as it was.

#### Duplicates and newer editions (IN-07)

Two more fields on `knowledge_documents`:

- `match`: absent or `null`, or `{ kind, documentId, newMatched, newTotal,
  storedMatched, storedTotal }`. `kind` is `newer_edition`, `earlier_edition`,
  `possible_copy` or `replaces_manual` (IN-18: one of the two was entered by hand
  and the other is the same edition); `documentId` is the stored document it
  repeats or updates.
  The four counts always come from the passage check, also for an edition match:
  how many of this document's passages (`newMatched` of `newTotal`) and how many
  of the stored document's (`storedMatched` of `storedTotal`) have a match in the
  other. Written only by the ingestion service's match step (see
  [services.md](services.md) "Matching"). A non-null `match` makes the document
  **needs review** until the admin decides. The API returns it with the matched
  document's `{ id, title, edition }` instead of `documentId`, plus
  `otherNeedsReview` (that document is also waiting).
- `editionFamily`: absent or `null`, or an ObjectId shared by every edition of
  one standard the admin has linked. It is the `_id` of the family's first
  document. Written only by the gateway, when a decision supersedes, adds an
  older edition or replaces a manual entry. The API returns `newerEdition: { id, title, edition } | null` on
  a withdrawn family member when a later edition exists (the family's newest),
  and `reinstateBlockedBy: { id, title, edition } | null`, the active member of
  its family (the one the reinstate 409 names), computed on read.

`keep_both` gives the reviewed document the matched document's status: if the
matched one is withdrawn, the reviewed one is withdrawn too (`{ at, by }`) and
joins its `editionFamily` (when it has one); otherwise it is active. A
correction re-runs `/match` when the source type, standard number or edition
changed, not the title.

#### Manual entry (IN-18)

A standard with no PDF can be entered clause by clause. Its record has
`entryMethod: 'manual'` (absent, or `'upload'`, for every uploaded document) and
no `file`, `fileName` or `original`: those are required only when `entryMethod`
isn't `manual`. The API returns `entryMethod`, and `fileName`, `size`, `sha256`
and `fileUrl` as `null` for a manual document. Its details are typed by the
admin, so `unconfirmed` is `[]` and there is no `labelling`. Only a standard
(FM, NFPA, local) can be entered, never a past report, and edition and standard
number are required, as matching the real PDF later relies on them.

- `status` starts as `draft` (no queue job, no `ingestion_jobs` row) and becomes
  `complete` at Publish. The passage rule above reads `draft` as `needs_review`,
  in the worker and the gateway alike, so a draft is never searched.
- `manualSeq`: the last clause number given in this document (`$inc` per new
  clause), so each clause's `seq` is given once and never reused.
- One manual entry per standard and edition: creating a second, while one is a
  draft or published and not withdrawn, is refused (409), naming it. The gateway
  checks it (body and number tidied as matching tidies them); no index backs it.

**`manual_sections`** holds the clauses, one document each, and is the source of
truth for their passages: saving or re-embedding a clause rebuilds its passages
from it.

| Field | Meaning |
|---|---|
| `documentId` | the `knowledge_documents` record |
| `seq` | its fixed number in the document, from `manualSeq`; never changed. Passage ids are `<documentId>:<seq>`, or `<documentId>:<seq>:part<n>` when the clause is split |
| `order` | its place in the list, in steps of 10; moving a clause changes only this, so its ids and citations stay |
| `clause` | the clause number as typed ("8.6.1"), spaces collapsed, up to 40 characters |
| `headings` | the heading trail, outermost first (up to 20) |
| `text` | the typed text; may be `''` when a screenshot carries the clause |
| `images` | `[{ key, kind, text }]`: each screenshot's S3 key (`knowledge/<documentId>/sections/<uuid>.<ext>`, PNG, JPG or WebP), `table`, `formula` or `picture`, and its OCR text as the admin corrected it |
| `indexed`, `indexError?` | whether its passages are in Chroma as saved; `false`, with the reason, after a save whose embedding failed (the clause is still saved) |
| `checked` | `false` for a clause copied from another edition until an admin saves it; Publish waits for it |
| `copiedFrom?` | `{ documentId, clause }` of a copied clause, for the editor's note only; citation and delete checks never read it |
| `updatedBy`, `createdAt`, `updatedAt` | who saved it last, and when. A change carries the `updatedAt` it was loaded with, and is refused (409) when it is stale |

Unique indexes: `{ documentId, clause }` (a clause number once per document) and
`{ documentId, seq }`. Like passages, a clause carries no labels (an exception to
the five-field rule): its `source_type`, `jurisdiction`, `facility_type` and
`effective_date` are its document's, and knowledge documents have no
`COPE_dimension`.

A clause's **passages** carry the usual labels, `doc_id`, `section: 'Not
applicable'` (a standard has no template section) and `headings`, plus
`entry_method: 'manual'`, `section_id` (the clause's `_id`), `seq`, `order` and
`clause`. A clause with screenshots also has `image_keys` (their keys) and
`region_kind` (the first screenshot's kind) with no `region_bbox`, so it lists
with the right type and no page region is drawn. There is no page or `bbox`.
The searched text is the typed text followed by each screenshot's corrected
text, split at paragraphs into passages of at most `MAX_CHUNK_TOKENS`.

A copy ("Start from" an earlier edition) is a new, independent document: new
`seq`s, so new passage ids, and each screenshot copied to a new key. Deleting a
manual document removes its passages, its `manual_sections` and its screenshots.

#### A redacted report's mapping (PV-05)

`privacyMapping`: absent, or an object from each tag to the client detail it
replaced, e.g. `{ "[PERSON_1]": "John Tan", "[CLIENT_1]": "Acme Pte Ltd" }`, and
`[LITERAL_n]` to placeholder-shaped text the report already held. Written only by
the ingestion worker, when it redacted the report before parsing (protection on,
not a standard), before relabelling makes the passages searchable; removed if the
run fails or is cancelled. Read only by rag-service, which puts a stored
passage's real words back from it (`app/past_reports.py`). It is personal data,
kept here and nowhere else (never in Chroma, never in a log). The schema marks
it `select: false`, so the gateway never loads it unless it asks by name, and no
route or DTO includes it. See [privacy.md](privacy.md) "Ingestion of past reports".

`file.sha256` has a **unique partial index** covering documents that have a
`file.sha256` and whose `status`
is `awaiting_type`, `queued`, `processing` or `complete`, so a failed document's file can be
uploaded again, and manual documents (no file) are left out. It stops two identical files uploaded together both being
stored. `original.sha256` has the same index, limited to documents that have
an `original`, because two conversions of one Word file give different PDFs. The gateway builds it at startup. It can't build while identical files
are already stored: the gateway then logs one error naming how many groups of
identical files there are, and carries on without the index. Remove the extra
copies and restart. The upload's own check still rejects most repeats.

| Route | Does |
| --- | --- |
| `POST /api/knowledge-documents` | Body is the file, up to 100 MB: a PDF, or a Word (DOCX, DOC), PowerPoint (PPTX, PPT), RTF or ODT file, converted to PDF first. The type is read from the file's bytes; `Content-Type` is ignored; `fileName` is the only query value (IN-05: the details are read from the file, a few seconds, longer for a scanned PDF). 201 queued, or 400 `{ error, fields }` / 409 (IN-07: an identical file is stored; `error` names it and its status, e.g. "Already in the knowledge base as NFPA 13 (2019 edition), Withdrawn.") / 413 / 415 / 422 / 503, each with `error` giving the reason. A labelling failure never fails the upload: every detail is then Unconfirmed |
| `GET /api/knowledge-documents` | Recent uploads, newest first: every document awaiting a type, queued or processing, plus complete ones for 24 hours and failed ones for 7 days after `finishedAt`. Older documents stay stored, just not listed |
| `GET /api/knowledge-documents/ingested` | Every ingested document, active or withdrawn, and every manual draft (IN-18), by title A–Z (KB-01) |
| `GET /api/knowledge-documents/:id` | One document as the lists show it (F-10), `knowledge:view`. 200, or 404 (unknown or malformed id) |
| `PUT /api/knowledge-documents/:id` | Corrects a document's details (KB-01): JSON with every detail (`sourceType`, `title`, `effectiveDate`, `jurisdiction`, `facilityType`, and `edition` and `standardNumber` for a standard); partial saves are refused, so a save completes a needs-review document. `facilityType` must be one of the client's `FACILITY_TYPES` (or `all` for a standard), as at upload. 200 with the updated document (its `history` gains the replaced details, if any changed), or 400 `{ error, fields }` / 404 / 409 (not active) / 503 (search not updated, old details and history kept) |
| `POST /api/knowledge-documents/:id/withdraw` | Withdraws an active document (KB-01), no body. 200 with the document (`withdrawn` set), or 404 / 409 (not complete, or already withdrawn) / 503 (search not updated, still active) |
| `POST /api/knowledge-documents/:id/reinstate` | Reinstates a withdrawn document (KB-01), no body. 200 with `withdrawn: null`, or 404 / 409 (not withdrawn, or IN-07: another edition in its `editionFamily` is active, named in `error`) / 503 (search not updated, still withdrawn) |
| `POST /api/knowledge-documents/:id/retry` | Retries a failed or cancelled ingestion without re-uploading (the PDF and all details are kept). Flips `status` to `queued`, clears terminal error/cancellation fields, increments `retryCount`, and re-queues the ingestion job. 202 on accept, 404 unknown, 409 not retryable (someone already retried it), 503 queue unreachable (document is restored to its previous terminal state, counter rolled back). `knowledge:manage` only |
| `POST /api/knowledge-documents/:id/source-type` | Chooses the source type of a document awaiting one (IN-19): JSON `{ sourceType }`. Saves it as the admin's (`labelling.details.source_type.source: 'admin'`), sets the issuing body from it, drops it from `unconfirmed` (a report also drops its edition and standard number), records `handled`, flips `status` to `queued` and queues the job. 200 with the document, 400 a type not on the list, 404 unknown, 409 not awaiting a type (also the second of two choices made together), 503 queue unreachable (the document is put back exactly as it was). `knowledge:manage` only |
| `GET /api/knowledge-documents/:id/comparison` | The document, the document its `match` points to, and their passages side by side (IN-07): `{ document, matched, rows }`. 200, or 404 / 409 (no match, or the matched document is gone) / 503 |
| `POST /api/knowledge-documents/:id/decision` | The admin's decision on a match (IN-07): `{ choice }`, one of `keep_both`, `discard_new`, `discard_other`, `supersede`, `add_as_older`, `replace_manual` (effects in [services.md](services.md)). Needs `knowledge:manage`. 200 `{ document }`, with `document: null` after `discard_new`; or 400 (unknown choice) / 404 / 409 (details still Unconfirmed, no match, the matched document gone, a choice that doesn't fit the match, or `supersede` while another edition in the stored edition's family is still active) / 503 (nothing changed) |
| `GET /api/knowledge-documents/:id/file` | Streams the original PDF from S3; 404 for an unknown ID |
| `POST /api/knowledge-documents/manual` | Starts a manual entry (IN-18): JSON with a standard's details, as for a correction, plus optional `copyFrom` (another edition of the same standard to start from). 201 with the draft; 400 bad details, a past report, or a `copyFrom` that isn't another edition of it; 409 a manual entry of this standard and edition exists (`documentId` names it); 503 the edition to copy couldn't be read. `knowledge:manage` |
| `GET /api/knowledge-documents/:id/sections` | A manual document's clauses in `order`. 200, 404, or 409 for an uploaded document. `knowledge:view` |
| `POST /api/knowledge-documents/:id/sections` | Adds a clause `{ clause, headings, text, images, order? }` (last when no `order`), then indexes it. 201 with the clause (`indexed: false` with `indexError` if ingestion was down); 400; 404; 409 clause number taken, an uploaded document, or a withdrawn one. `knowledge:manage` |
| `PUT /api/knowledge-documents/:id/sections/:sid` | Saves a change, with the `updatedAt` it was loaded with, marks it `checked` and indexes it. 200; 400; 404; 409 clause number taken, saved by someone else meanwhile, or not editable. `knowledge:manage` |
| `DELETE /api/knowledge-documents/:id/sections/:sid` | Deletes a clause: its passages, then the clause, then its screenshots. 204; 404; 409 a report cites one of its passages, or not editable; 503 its passages couldn't be removed (nothing changed). `knowledge:manage` |
| `POST /api/knowledge-documents/:id/sections/:sid/reembed` | Indexes a clause again as saved. 200 (`indexed` says whether it worked), 404, 409. `knowledge:manage` |
| `POST /api/knowledge-documents/:id/sections/screenshots` | Body is a PNG, JPG or WebP image up to 10 MB; `kind` and the heading trail (`context`) in the query. Reads it with OCR and stores it; a clause holds it once saved. 201 `{ key, kind, text, readError }` (`text: ''` with a reason when nothing was read); 400 no kind; 404; 409 not editable; 413; 415 not an image; 422 an image that won't open. `knowledge:manage` |
| `GET /api/knowledge-documents/:id/sections/screenshots/:name` | Streams a screenshot a clause of this document holds; 404 for any other. `knowledge:view` |
| `POST /api/knowledge-documents/:id/publish` | Publishes a manual draft and runs the match. 200 with the document; 404; 409 not a manual draft, or not finished (`unindexed`, `unchecked` count what is left); 503 the match couldn't run (still a draft). `knowledge:manage` |

### Ingestion jobs (`ingestion_jobs`)

One document per ingestion run, written by the ingestion worker and read by the
gateway to enrich the `KnowledgeDocument` DTO (E2). Keyed by `documentId` (unique
index → `knowledge_documents._id`), so the gateway finds a run with one query and
no `$lookup`. Fields: `currentStage` (one of `anonymising`, `parsing`,
`chunking`, `indexing`, `complete`, `failed`; `anonymising` is the redaction
before parsing, only for a protected report, PV-05), `pageCurrent` and
`pageTotal` (the page reached and the document's page count: while parsing, the
last page parsed, `0` as parsing starts, then written after each 10-page batch; while chunking, the page being
chunked, set to the page count once every page has been walked (trailing blank or
image-only pages yield no chunk); while indexing, the furthest page embedded after
each Cohere batch, then the page count — progress is tracked by page because the
chunk total is not knowable up
front; both set back to null at the start of every stage, so one stage's count
never shows under the next), `ocrCurrent` and `ocrTotal` (during chunking's OCR
pass, the table and formula regions read so far and the number queued: `0` of the
total as the pass starts, then one more per region; counted by region because
regions finish out of page order; null until the pass starts, when nothing needs
OCR, and at the start of every stage), `stageLog` (completed stages, each with
`stage`, `startedAt`, `durationMs`), `failedStage` (the stage that was in
progress when ingestion failed, written on failure so it need not be inferred
from `stageLog`; absent otherwise — used by the ingestion notification, IN-10, and by background
work to mark the stage a failed document stopped in, F-11),
`privacy` (`{ enabled, masked_count }`: whether the document was redacted and
how many details, never the mapping, PV-05; written when the run finishes),
`currentStageStartedAt`, `startedAt`, and
`updatedAt` (the worker
sets `updatedAt` itself; the schema has no `timestamps`). Every write is an upsert
on `documentId`, so a worker that crashes and is handed the job again resumes
cleanly. The gateway folds this into the DTO as `progress` only while a document
is `processing`: the worker's final write moves the current stage into `stageLog`
and clears `currentStage`, so a `complete` or `failed` document carries no
`progress`. Elapsed times (`elapsedMs`, `currentStageElapsedMs`) are computed on
read, never stored.

## Notifications

`notifications` holds one document per event a user is told about, read by the
header bell and by the Inbox (F-10). A notification is **shared** by the users it
targets rather than copied per user, so the plan is one document per event and
per-user state held on it as lists of user ids.

Fields: `purpose` (one of `ingestion_status`, `transcription_status`,
`drafting_status`, `knowledge_document_status`, `account_status`,
`assessment_status`, `knowledge_gap_request`, `site_walk_ready`,
`site_walk_failed`, `assessment_assigned`, `assessment_moved`), `kind` (`inbox` or
`bell`), `message` (the line shown), `details` (the longer text behind the row's
expand control, e.g. a failure reason), `targetRole` (a `USER_ROLES` value),
`targetUserIds`, `readBy`, `dismissedBy`,
`createdBy` and `createdByService`, and `context`.

`targetUserIds` names who within the role sees it: user ids, or `['all']` for
every user holding the role. It is required and must be non-empty — Mongoose
treats `[]` as present, so the schema adds its own non-empty validator; without
it a notification would save and then be shown to nobody.

Read paths match `targetRole` against the **session's current role**, never a
copy stored per recipient. That is what makes a role change take effect at once:
a user moved from `knowledge_admin` to `risk_engineer` stops seeing the admin
notifications on their next request, with no migration of existing documents.
For the same reason a producer addresses a person by their **current** role,
looked up (`audienceOf`), never a role written into the code: a site walk
notification addressed to `risk_engineer` would be hidden from an admin who holds
the assessment.

`readBy` and `dismissedBy` exist because the document is shared. Marking as read
adds the caller to `readBy`; "mark all as read" adds them to `readBy` across
everything in their bell; "dismiss" (one row, `POST /api/notifications/:id/dismiss`)
and "dismiss all" add them to `dismissedBy`. None delete,
since deleting a shared document would clear it for everyone else too — so one
user reading or dismissing never changes what another user in the role sees.
"Mark all as read" and "Dismiss all" are the bell's buttons and touch bell items
only; without that, "Dismiss all" would silently wipe someone's Inbox.

### Inbox and bell (F-10)

`kind` says where a notification shows. The Inbox holds what stalls work if the
person ignores it; the bell holds updates. It is set once, when the notification
is created, from one lookup in `notification.service.ts` keyed on `purpose` (and,
for the ingestion worker, `context.status`, so the worker does not change). It is
the only place that decides routing, and a notification posted through
`/api/internal/notifications` goes through it too.

| Purpose | Who gets it | Kind |
|---|---|---|
| `assessment_assigned` | the engineer | inbox |
| `site_walk_ready`, `site_walk_failed` | the assessment's current engineer | inbox |
| `knowledge_gap_request`, no `context.status` (a new request) | all admins | inbox |
| `ingestion_status`, status `failed` or `needs_review` | all admins | inbox |
| `knowledge_gap_request`, status `filled` or `dismissed` | the asker | bell |
| `ingestion_status`, status `complete` | all admins | bell |
| `assessment_moved` | the previous engineer | bell |

A document saved before F-10 has no `kind` and counts as `bell`, so every bell
query matches "kind is not `inbox`", never "kind is `bell`". No migration.

To do and Done are worked out for each person, never stored as a status:

```
To do for me:  kind is inbox, I haven't dismissed it, I'm not in readBy
Done for me:   kind is inbox, I haven't dismissed it, and I'm in readBy
Open:          add me to readBy
Tick:          add me to readBy
Untick:        remove me from readBy
Bin:           add me to dismissedBy; restore removes me
```

Every action is personal: open, tick, untick and bin change only the list of the
person who did them, so a tick by one admin never moves a shared item for another.
Open and tick are the same write, so an Undo of a tick also returns an item the
admin had only opened to their To do. Known gap, accepted: an admin who opens a
request and fills it never ticks it, so the other admin still sees it in To do;
there is no auto-closing on fill. The Inbox checks the item's current state when
it is pressed (`GET /api/knowledge-gaps/:id`, `GET /api/knowledge-documents/:id`).

When an assessment moves to another engineer, the old engineer's Inbox items for
it (found by `context.reference` and a `targetUserIds` naming them) have them
pulled from `targetUserIds`, so they go away for them alone and cannot be brought
back with restore. An item that named only them is left with an empty list: nobody
sees it, and the 90-day expiry drops it.

`createdBy` (a user) and `createdByService` (a service name) are both nullable,
and normally exactly one is set: a notification raised by the ingestion worker
has no user behind it, and there is no system or service role to point at.

`context` is the purpose-specific payload, a string map the client lays rows out
from, e.g. `{ documentId, stage }` for `ingestion_status`, `{ reference, client,
site, reportDue?, sender, assessmentId }` for `assessment_assigned` (`reportDue` is
a snapshot from creation) and `{ reference, sender, newEngineer }` for
`assessment_moved`. A new knowledge request carries `{ requestId, question,
askedBy }`. It is deliberately **not** called `metadata`: in this
codebase that name means the five mandatory label fields (see CLAUDE.md), and
notifications carry none of them — they are not retrieval evidence.

Indexes: `{ targetRole: 1, createdAt: -1 }` for the list query, and a TTL
index on `createdAt` expiring documents after 90 days. The TTL is load-bearing:
nothing else ever deletes a notification, because dismissing is per user. An
Inbox item expires with the rest, even one never opened; nothing is lost, since
the assessment, request or document it points at still exists on its own screen.

Purposes are a closed set so every notification has a known audience and a known
screen to open. Producers today: `ingestion_status` (the ingestion worker),
`knowledge_gap_request`, `site_walk_ready`, `site_walk_failed`,
`assessment_assigned` and `assessment_moved`; the other purposes are agreed but
have no producer yet. Deadline and reminder purposes are absent on purpose:
nothing in the repo schedules work, so nothing could fire them.

## Knowledge gap requests (CB-07)

`knowledge_gap_requests` holds one document per request from a risk engineer that
a knowledge admin add a document the chatbot lacked
(`server/src/models/knowledge-gap-request.model.ts`).

Fields: `question` (≤ 4,000 chars, the chat's limit), `message` (optional, ≤ 1,000,
absent when blank), `askedBy` (user id), `status` (`open`, `filled` or `dismissed`),
`documentIds` (knowledge document ids, set when filled), `incomingDocumentIds`
(F-11: documents an admin uploaded for it while open, added with `$addToSet` only
while `status` is `open`; absent until the first, and filling does not need them),
`reason` (≤ 500, set when dismissed), `closedBy`, `closedAt`, and timestamps.

Closing is atomic: fill and dismiss update only where `status` is `open`, so two
admins acting at once cannot both close it (the second gets 409). Filling and
dismissing also write a `knowledge_gap_request` notification for the asker; a failed
notification is logged and never fails the action, because the request is the record.
Each `knowledge_gap_request` notification's `context` carries the request's parts as
strings, so the bell can lay them out with labels: `requestId` and `question` always;
`askedBy` and `message` (if given) on a new request; `status` plus `documents` (a JSON
array of `{ title, uploadedAt }`) or `reason` on a closed one.

`GET /api/knowledge-gaps/:id` (F-10, `knowledge:manage`) returns one request, open or
closed, with `closed: { at, by: { id, name } } | null` read from `closedAt` and
`closedBy`. `closed` is null while open, or when the closer's account no longer exists.
The list route does not carry it. 404 for an unknown or malformed id.

Index: `{ status: 1, createdAt: -1 }` for the admin's open list.

It carries none of the five mandatory metadata fields: like `notifications`, it is not
retrieval evidence.

References: [Chroma Docker](https://docs.trychroma.com/guides/deploy/docker),
[Cohere RAG](https://docs.cohere.com/docs/rag-complete-example).

## AI-call usage (EV-03)

Collection `ai_calls` (`server/src/models/ai-call.model.ts`). One document per paid AI call, saved by the gateway (`ai-usage.service.ts`) from the `usage` list that the Python services return. The services never write it. Ingestion is the exception to "one per call": its many small calls are summed into one row per document, stage and model (see `callCount`).

| Field | Meaning |
|---|---|
| `feature` | `draft-section`, `retrieval`, `transcribe`, `transcribe-handwriting`, `label-document`, `interpret-photo`, `ocr`, `embed-document`, `chat`, `checklist`, `describe-photo`, `site-walk` (also a manual observation's suggested category and severity, CP-24), `client-intake`, `ask` (AS-01: a question's model call; its Cohere calls are `retrieval`) or `walkthrough` (F-12: any call made on a practice assessment or during a walkthrough's try-it, whatever the task was) |
| `billedService` | who bills us: `anthropic`, `cohere-embed`, `cohere-rerank`, `openai-whisper`, `openai-label`, `typesafe-jev`, `gemini-vision`, `gemini-ocr`, `self-hosted-ocr` |
| `model` | the exact model the provider reported |
| `reportId` | the assessment reference (absent for labelling, ingestion and chat, which have no report) |
| `documentId` | the knowledge document a labelling or ingestion call was for (absent otherwise) |
| `userId` | the signed-in user who sent a chat message (chat only; report calls are attributed to the assessment's assigned engineer when read) |
| `section` | the report section id a draft was for, as in `report_sections.sectionId`: `7`–`12` for drafted sections, `3` for OFIs, `2` for the executive summary (drafting only; absent on rows saved before it existed) |
| `callCount` | how many provider calls the row stands for: 1, except ingestion rows, which sum a document's calls per stage and model |
| `durationMs` | how long the call took (for an ingestion row, the total of its calls) |
| `inputTokens`, `outputTokens`, `cacheReadTokens` | provider-reported; `null` when not reported |
| `searchUnits`, `audioSeconds` | Cohere rerank and Whisper billing units |
| `usageStatus` | `recorded`, or `unavailable` when the provider gave no usage data |
| `estimatedCostUsd`, `pricingBasis` | the estimate and where its price came from; cost is `null` when there is no price or no usage |
| `costParts` | what the cost is made of, at the rates charged when the call was saved (EV-04): one `{ part, unit, quantity, usdPer, per, costUsd, note }` per billed part (`input`, `output`, `cached input`, `searches`, `audio`), where `quantity × usdPer / per = costUsd` and the parts add up to `estimatedCostUsd`. `note` says why a rate is $0 (trial key, self-hosted). `null` when there is no cost; absent on rows saved before rates were kept and not matched by `npm --prefix server run migrate:cost-parts` |

- One draft writes three rows: Claude, Cohere embed and Cohere rerank.
- A draft that fails after its paid calls (refused, cut off) is not recorded: the service raises before it returns the list.
- Prices are list prices in `ai-pricing.service.ts` (Claude and Whisper from the vendors' pages, read 2026-10-08; Gemini from ai.google.dev/gemini-api/docs/pricing, read 2026-10-13, with its announced 2027-01-01 rise applied by call date). Self-hosted OCR costs $0 per call, with that named as its basis. Cohere calls cost $0 while `COHERE_KEY_TIER` is `trial` (the default, even when unset), since a trial key is free (1,000 calls a month), with that named as the basis. With `COHERE_KEY_TIER=production` they are priced from estimates, since Cohere publishes no per-use price: `COHERE_EMBED_USD_PER_1M_TOKENS` and `COHERE_RERANK_USD_PER_1K_SEARCHES`. A row keeps the price in force when it was saved, so switching tiers changes only later rows.
- A failure while saving is logged and ignored, so bookkeeping can never fail a draft or a transcription.
- Rates are stored with each call (`costParts`) so the cost report can show how a cost was made up after prices change; a price-table edit never changes a saved row. `migrate:cost-parts` (one-off, safe to re-run) gives older priced rows today's rates only where those reproduce the stored cost exactly; it carries a frozen copy of labelling's prices for older labelling rows.
- Ingestion rows arrive from the worker through `POST /api/internal/ai-usage` (service key), one per document, feature (`ocr`, `embed-document`), billed service and model, whatever the document's outcome. Their `durationMs` is the sum over `callCount` calls, so the report averages it per call and leaves those rows out of latency percentiles. Calls that reported no usage form their own `unavailable` row. Self-hosted OCR is always $0, even with no token counts.
- A call whose `reportId` is a practice assessment's reference, or whose request is a try-it's marked with the `x-walkthrough` header (F-12; only the `chat` and `new-docs` try-its on their own routes, see docs/areas/services.md), is saved with `feature: 'walkthrough'`, no `reportId` and no `section`, and the user's id (`recordAiCalls`). So practice work never shows under an assessment, and its cost stays visible as one "Walkthrough" group.
- Read by the EV-04 cost report (`usage-report.service.ts`).
- Indexes: `feature`, `billedService`, `reportId`, `documentId`, `userId`, `createdAt`.

### Where each `ai_calls` field comes from (EV-03)

Each provider reports usage differently. The services rename it into one shape (the "wire" item), and the gateway cleans it and saves it.

| Provider field | Wire item (Python to gateway) | Stored field (`ai_calls`) |
|---|---|---|
| Anthropic `usage.input_tokens` | `input_tokens` | `inputTokens` |
| Anthropic `usage.output_tokens` | `output_tokens` | `outputTokens` |
| Anthropic `usage.cache_read_input_tokens` | `cache_read_tokens` | `cacheReadTokens` |
| Cohere embed `meta.billed_units.input_tokens` | `input_tokens` | `inputTokens` |
| Cohere rerank `meta.billed_units.search_units` | `search_units` | `searchUnits` |
| Gemini `usage.total_input_tokens` | `input_tokens` | `inputTokens` |
| Gemini `usage.total_output_tokens` + `total_thought_tokens` (both billed as output) | `output_tokens` | `outputTokens` |
| Self-hosted OCR (OpenAI-style) `usage.prompt_tokens` / `completion_tokens` | `input_tokens` / `output_tokens` | `inputTokens` / `outputTokens` |
| Number of provider calls summed into one ingestion row | `call_count` | `callCount` |
| Whisper `verbose_json` `duration` (seconds) | `audio_seconds` | `audioSeconds` |
| Time around the call (`perf_counter`) | `duration_ms` | `durationMs` |
| Labelling `seconds` (gateway multiplies by 1000) | `duration_ms` | `durationMs` |
| Labelling `cost_usd` (kept as the service's own cost) | `cost_usd` | `estimatedCostUsd` |
| Labelling `input_usd_per_1m` / `output_usd_per_1m` (the rates behind `cost_usd`) | `input_usd_per_1m` / `output_usd_per_1m` | `costParts` |
| Labelling `model`, mapped to its vendor | `billed_service` | `billedService` |
| Which code path made the call | `feature` | `feature` |
| Provider gave nothing | `usage_status: "unavailable"` | `usageStatus` |
| Assessment reference, added by the gateway | not sent | `reportId` |
| Knowledge document id (ingestion sends it; the gateway adds it for labelling) | `document_id` | `documentId` |
| Report section, added by the gateway | not sent | `section` |
| Session user, added by the gateway for chat | not sent | `userId` |
| Price table lookup, added by the gateway | not sent | `estimatedCostUsd`, `pricingBasis`, `costParts` |

What the gateway does on the way in (`ai-usage.service.ts`): non-numbers become `null`; items with an unknown feature or service are dropped; the status becomes `unavailable` when every amount is empty; cost is never computed from partial usage; names change from snake_case to camelCase.

## Saved chats (CB-03)

Two collections hold each engineer's chats with the knowledge assistant. They are the third exception to the CLAUDE.md metadata rule (after Unconfirmed details and knowledge documents' missing `COPE_dimension`): they have **no `metadata` block**, because a chat is the user's own history, not a knowledge or review record. They carry `userId` instead, and every read and write is scoped to it.

`chat_conversations` (`server/src/models/chat-conversation.model.ts`): `userId`, `title` (the first question trimmed to 60 characters; renamed by the user), `activeLeafId` (CB-04: the last message of the version on screen; the chat shows the path from the first question to it), `createdAt`, `updatedAt`. Index `{ userId, updatedAt: -1 }` for the newest-first list.

`chat_messages` (`server/src/models/chat-message.model.ts`): `conversationId`, `userId`, `parentId` (the message it follows; a retry or an edited question (CB-04) is a sibling with the same `parentId`; an answer's `clientId` is the id S4 streamed it under), `clientId` (the id the browser gave it), `role` (`user` or `assistant`), `content` (for an answer, the answer program text S4 streamed), `status` (`complete`, or `stopped` when the answer was cut off), `createdAt`.

- Only the owner can read a chat. An admin cannot, and another user's chat answers 404, the same as a chat that does not exist.
- Deleting a chat is permanent and deletes its messages.
- Search matches the chat's name or any message, case-insensitive and part-word.
- The gateway saves the question before calling S4 and the answer when the stream ends. A question refused by the daily limits is not saved.

## My preferences (CB-05)

One collection holds the lasting facts an engineer keeps for the knowledge assistant. It is the fourth exception to the CLAUDE.md metadata rule, for the same reason as saved chats: it is a user's own settings, not a knowledge or review record, so it has **no `metadata` block**.

`chat_memory_facts` (`server/src/models/chat-memory-fact.model.ts`): `userId`, `text` (1 to 200 characters, typed by the engineer), `createdAt`. Index `{ userId, createdAt: 1 }`. At most 20 per user. The user record gains `chatMemoryEnabled` (absent or true = on; false = off).

- Only the owner can read or change a fact; another user's fact answers 404.
- The gateway adds the facts to S4's `context` after any context the browser sent (never from the browser), and adds none while memory is off. Facts steer an answer; they are never cited, because S4 only cites passages.
- Turning memory off keeps the facts. Chat is not masked yet (PV-03), so the form tells the engineer not to type client names or site details.

## Source priority (RT-04)

`app_settings.sourcePriority`: the four tier ids, highest authority first. Absent
on documents from before RT-04, which read as the default (`national_code`,
`manufacturer_rating`, `marsh_precedent`, `international_standard`). Saved only by
`PUT /api/settings/source-priority` (`settings:manage`); a change appends a
`settings_log` row (`setting: 'sourcePriority'`, `before` and `after` as arrays),
and an unchanged order writes none. `GET /api/settings` returns
`sourcePriority: { order, history }`, history being the last 20 log rows, newest
first. The gateway sends the order to rag-service as `tier_order` on every `/chat`.

## User settings (CP-35)

Removed in CP-36: the note codes and glossary went with the split. The `user_settings`
collection is no longer written or read; documents left in it are ignored.

### The walkthrough record (F-12)

The same document holds `walkthroughs` (optional, a plain object): what this account has done
with each walkthrough.

| Field | Meaning |
|---|---|
| `welcomeAt` | when the Welcome played or was skipped. Absent = a first-time account: the Welcome starts by itself |
| `offers` | `false` once the user switches off "Offer walkthroughs on new screens". Absent = on |
| `seen` | `{ <walkthrough id>: { state: 'played' \| 'skipped' \| 'declined', at } }`. A walkthrough listed here is not offered again |
| `otherWay` | ids of the one-time "other way" offers already made |
| `counts` | small tallies those offers need, e.g. `manual-observation` |
| `practiceRemoved` | `true` after the user removes their practice assessment, so it is not made again at sign-in |

- Read by `walkthroughRecordFor` (`walkthrough-record.service.ts`) and returned as `walkthroughs`
  beside the signed-in user (`GET /api/auth/me`, `POST /api/auth/login`), with `practice`: the
  reference of the user's live practice assessment, or null.
- Written by `PATCH /api/settings/me` with `{ walkthroughs: { welcome?, offers?, seen?, otherWay?,
  count?, clear? } }`, one dotted path at a time, so the practice service's `practiceRemoved` is
  never overwritten. `clear` ("Offer them all again") empties `welcomeAt`, `seen`, `otherWay` and
  `counts` only.
- Walkthrough ids are the client's (`client/src/features/**/*walkthroughs.ts`); the gateway only
  checks their shape (`/^[a-z0-9-]{1,40}$/`, at most 100 a call).

## Practice assessment (F-12)

One made-up assessment per user that the walkthroughs' hands-on steps run on. It is a real
assessment with a real client and site, so every screen and every AI feature works on it
unchanged. Decision record: a practice assessment is hidden by one shared rule, not by a second
data path.

| Collection | Mark | Notes |
|---|---|---|
| `assessments` | `practice: 'live' \| 'hidden' \| 'making'` | `'live'` is the one its owner (`engineer`) can open; `'hidden'` is one they reset or removed; `'making'` is one still being filled, open to no one. Reference `PRACTICE-0001` from the counter `practice`, never an RPT number. A partial unique index allows one live practice assessment per engineer |
| `clients` | `practice: true` | "Harbourline Cold Store (practice)", one per practice assessment, `key` `practice:<user>:<reference>`, kept when its owner renames it, so it can never be found by name |
| `sites` | `practice: true` | its one site; its `code` is the practice reference |

Every other record it owns (observations, checklist, site walk, report sections, review log,
OFIs) is an ordinary one keyed by the assessment, with the required metadata.

- **Left out of everything.** Any query that lists or counts assessments, clients or sites across
  records spreads `NOT_PRACTICE` (`services/practice/filter.ts`, `{ practice: { $exists: false } }`).
  The one exception is the owner's own `GET /api/assessments`, which returns their live one as the
  first row with `practice: true`. `practice-filter.test.ts` reads every list and count endpoint as
  the owner, another engineer and an admin, with and without a practice set, and the answers must
  match. A new cross-record reader must use the filter and join that table.
- **Owner only.** `practiceGate` (`middleware/practice.middleware.ts`) answers 404 under
  `/api/assessments/:reference/**` for anyone else, an admin included, and for a hidden one.
  Archiving or reassigning it answers 409.
- **Never deleted.** Reset and Remove set `practice: 'hidden'`: the review log and section
  versions are append-only. Reset then makes a fresh one from the fixed template
  (`services/practice/template.ts`, prepared text, no AI call).
- **No notifications.** `createNotification` saves nothing for a practice reference.
- **Usage.** Its AI calls are saved under the feature `walkthrough` (see AI-call usage).
- **What the template holds:** 3 locations, 8 observations (1 to check, 1 with a question for the client), a checklist with 1
  item left open, 1
  ready site walk, 3 suggested OFIs, Sections 6 to 12 drafted (5 findings undecided, 1 of them
  unsupported), proposed figures waiting for Sections 4 and 5, stage Generate (set by the real
  re-check at creation).

## Privacy words (PV-09)

`privacy_words` holds the knowledge admin's two lists, one document per word: `list`
(`always` or `never`), `word` as typed, `key` (lower case, spaces collapsed, as
privacy-service compares; unique with `list`), `kind` (`CLIENT`, `SITE`, `ADDRESS` or
`PERSON` on `always`, null on `never`), `reason`, `source` (`default` when seeded from
privacy-service's `allow_list.json`, `admin` when added in Settings), `addedBy`
(`{id, name}`, null for a default) and `at`. It is not a knowledge document, so it has no
labels of its own: `metadata` is the same null-filled block as `app_settings`
(`source_type: "settings"`). Always masked names are client data: only `settings:manage`
reads or writes the collection, through `privacy-words.service.ts`.

`app_settings.privacyWordsSeeded` is set once the defaults were seeded, so a default the
admin removed is never seeded again. Each add and removal appends a `settings_log` row
(`setting: 'privacyWords'`, `before` or `after` `{list, word, kind, reason}`, the other
null). Rows are never edited: removing a word deletes its `privacy_words` document and logs
it; there is no revert.

`GET /api/settings/privacy-words/masked-in-reports` reads `knowledge_documents.privacyMapping`
(`$objectToArray`) and returns each value once with its kind (from the tag) and how many
reports hold it. It is the only route that reads the mapping, and it never returns a tag, a
document id or a title (DECISIONS 2026-11-22).
