# Sequeless sync starter

Status: proposed. Nothing is built. The repository `sequeless-sync` does not exist yet.

This document is the design source for a Spring Boot starter that connects an application to a Sequeless instance. It holds the decisions, the facts they rest on, what was ruled out, and the open items.

It consolidates three earlier documents. They stay in git history:

- The first sync design, which copied (mirrored) the application's models into Sequeless: commit `cedf373`.
- The source provider contract and DSL for that design: commit `f6cefef`.
- The federated query exploration and its review rounds (2026-12-13), which this document now follows.

**Direction.** Version 1 is federated: the application keeps its state, and Sequeless queries it live. Mirroring is deferred. Its intent, and what the earlier mirroring work leaves for a later design, is in `sequeless-mirroring-intent.md`.

## Goal

An application that uses the starter keeps working on its own. Its objects stay in its own database. Sequeless discovers the application's types when it registers, queries the application when a user searches, filters or reads one of those objects, and relates them to the objects Sequeless stores itself through the ontology. The application must keep running when Sequeless is unavailable.

**The test case.** Projects are stored in Sequeless. Tasks are stored in a separate service. A user wants every Task, filtered by its Project's name, with the Project name shown beside each Task, as a SQL join would give. Version 1 supports this. The query plan is under "Design notes".

## Verified facts

Facts were checked against `origin/main` of the sibling repositories, in two rounds:

- 2026-12-07: sequeless-prototype `c17ee2a`, sequeless-store `4920241`, sequeless-automation `5deaa45`, sequeless-expression `189d813`, sequeless-ontology `3e78383`.
- 2026-12-13: sequeless-prototype `27711fd9`, sequeless-query `25d407e`, sequeless-filter `fdb71fe`, sequeless-ontology `6b52ded`, sequeless-store `9857a64`, sequeless-kernel `2a39eeb`.

### Query, filter and ontology (2026-12-13)

| Area | Fact | Source |
|---|---|---|
| Filter JSON | `FilterNode` has a JSON form: a `type` discriminator with the values `field`, `any`, `and` and `or`. `and` and `or` carry `operands`. | filter `filter-core/.../api/FilterNode.java:12-18`; `AndFilter.java:11` |
| Filter leaf | A leaf is `path`, `op`, `value`. `op` is the canonical operator name. `value` is a JSON node. | filter `FieldFilter.java:15` |
| List operator | `is in` (alias `in`) is a built-in operator and takes a JSON array. | filter `BuiltinOperatorContributor.java:29` |
| No negation node | There is no `not` node. | filter `FilterNode.java:18` |
| Operators per field | A field can carry an allowlist of operators. | filter `FieldDefinition.java` (`permittedOperators`) |
| Three operator vocabularies | REST `filter[prop][op]` uses `eq`, `in`, `startswith`, `isnull`. The filter language uses `is`, `is in`, `starts with`. The ontology uses `sq:eq`, `sq:in`, `sq:startsWith`. | prototype `ObjectsController.java:197-203`; filter `BuiltinOperatorContributor.java`; ontology `sq-schema.ttl:177-197` |
| Browse | A browse takes an optional `FilterNode`, optional free text, sort keys, a page and facet paths. It returns the items, an exact total and facet buckets. | query `BrowseQuery.java:24-25`; `BrowseResult.java:19` |
| Page size | The query port accepts pages of 1 to 500, offset paging only. The REST browse caps the size at 200. | query `Page.java:25`; prototype `ObjectsController.java:207` |
| Traversal in the port | Field paths can cross a relationship. The browse port refuses a traversal path as a filter, sort or facet path. | query `FieldPath.java`; `BrowsePort.java:72-79,101-104`; `BrowseValidation.java:79-80,92-93` |
| Traversal in the prototype | A one-hop filter such as `assignedTo.name is 'Ada'` browses the target type for matching IDs, then filters the source with one `IN`. More than 1,000 targets is refused. No match gives a filter that matches nothing. | prototype `query/filter/PathResolver.java:24-36,94-105,114-122`; `DefaultObjectQueryService.java:159` |
| Join limit is a constant | `MAX_TARGETS = 1000` and `PAGE_SIZE = 500` are `static final`. The resolver reads page 0 and, when needed, page 1, never more. | prototype `PathResolver.java:33,36,94-105` |
| Related data | `expand` returns related objects: at most three relationships and 200 targets per request. Reference labels come from the target type's `sq:displayLabel`, one read per target. | prototype `related/RelatedObjects.java:34-43`; `ReferenceLabelResolver.java:29-36` |
| Reference sort | A sort on a reference orders by the target's ID. | query `BrowsePort.java:43-44` |
| Reference integrity | A write is refused when a referenced object does not exist or has the wrong type. | store `StructuralValidator.java:242-248` |
| Capabilities | `sq:facet`, `sq:searchable`, `sq:displayLabel`, `sq:filterable`, `sq:sortable` are annotation properties. The query layer models filterable, facetable, searchable and sortable as four independent flags. | ontology `sq-schema.ttl:37,47,57,62-72`; query `Capabilities.java:38` |
| The query SPI | `ReadPort`, `BrowsePort`, `IndexPreparationPort` are an SPI. One implementation is wired at a time, chosen by `sequeless.query.adapter`. Every `BrowsePort` adapter is expected to pass the testkit's `BrowseContract`. The architecture docs name OpenSearch and a SPARQL endpoint as plausible adapters. | query `BrowsePort.java:10-19`; `query-testkit/.../BrowseContract.java:55-62`; prototype `docs/architecture/01-overview.md:96`, `query-port.md:9` |
| No SPARQL endpoint | ADR 0001: the app adds no SPARQL endpoint and no RDF store. | prototype `docs/adr/0001-one-body-for-json-and-json-ld.md:16` |
| Object ID | Object identity is a UUID by design, not a key from the ontology, so a reference needs no target type. | kernel `ObjectId.java:7-10` |
| Object IRI | SHACL validation names an object `urn:uuid:<id>`, and a reference `urn:uuid:<target>`. The JSON-LD response uses the URL `/objects/<type>/<id>` as `@id`. | ontology `ShaclDataGraphBuilder.java:25-30,71,86`; prototype `rest/jsonld/JsonLdDecorator.java:87` |
| Shapes | SHACL shapes live in the ontology document and are checked by Jena SHACL. | ontology `ShaclValidationPort.java:19-32` |
| Value types | A value is text, integer, decimal, boolean, date-time, date, reference or list. There is no structured value. | kernel `Value.java:22-23` |
| `owl:hasKey` | Not used in any Sequeless repository. | `git grep` over ontology, prototype, query, store |
| Port and principal | The browse port takes no authorization scope. The field-scope request carries an optional principal. The prototype authorizes the target type of a one-hop path before browsing it. | query `BrowsePort.java:25-28`; `FieldScopeRequest.java`; prototype `DefaultObjectQueryService.java:455-460` |

### Registration, ontology, webhooks and authorization (2026-12-07)

| Area | Fact | Source |
|---|---|---|
| Ontology import | `POST /api/ontology` replaces the whole tenant ontology. | prototype `OntologyController.java:64-66`; `DefaultOntologyAdministration.java:57` |
| Ontology checks | No precondition, no breaking-change check. A dry-run validation exists in the ontology library, and no app code calls it. | ontology `OntologyAdministration.java:128` |
| Ontology versioning | Prior versions are deactivated. The next version is the tenant maximum plus one, under an advisory lock. | ontology `PostgresOntologyDocumentStore.java:75-90` |
| Ontology ETag design | `ETag`, `If-Match`, `mode=dryRun`, 409 and 428 are specified, not built. | prototype `docs/specs/ux-implementation/A-IMPORT-ontology-import-errors-dry-run-etag.md:13,58-75` |
| Webhook context | The template exposes `selfProperties`, `selfState` and `principalId` only. | expression `ExpressionContext.java:31` |
| Webhook request | Method, URL and optional body. No headers, signature, idempotency key or timeout. | automation `InProcessAutomationPort.java:227-229`; `ActionActivitiesImpl.java:164-167` |
| Webhook retries | In-process: 3 attempts, 200 ms. Temporal: up to 5 with backoff. Both retry 4xx. | automation `InProcessAutomationProperties.java:25,31`; `TemporalAutomationProperties.java:69-75` |
| Failed webhooks | Dead-lettered (in-process) or written to `sq_automation_failure` (Temporal). Only tests read them. | store `PostgresOutboxPort.java:133-143`; `PostgresAutomationFailureRecorder.java` |
| Authorization | Permit-all. Tenant and principal are hard-coded to the default tenant and an anonymous principal. | prototype `application.yaml:11`; `ObjectsController.java:560` |

The store facts that only matter to mirroring (object create, duplicate create, version counter, outbox order, soft delete) are kept in `sequeless-mirroring-intent.md`.

## Decisions

The numbers are new. The table under "What changed" maps every earlier decision to its new place or status.

### D1. Federation first; mirroring deferred

The application's objects stay in the application. Sequeless reads them live through the query contract. Version 1 has no replication, no outbox, no workflows and no change capture. Mirroring is deferred, with its intent recorded in `sequeless-mirroring-intent.md`.

### D2. No Sequeless behaviour on application types

States, transitions, `ON_CHANGE` triggers, timers, rollups (`sq:derivedBy`) and knowledge deduction read state that Sequeless holds. They are not offered on a type held by an application. The ontology merge refuses a behaviour declaration that targets one, and a rollup whose `sq:over` is one. The application pushes no events.

Behaviour on native types still runs, and its webhooks may call the application (D14).

### D3. Registration is pull-based, and the ontology is the handshake

The user gives Sequeless the application's address and a one-time registration code. Sequeless fetches the application's ontology and merges its types into the tenant ontology. The application and Sequeless then exchange a token and a signing secret. The application stores its registration record through a state persister SPI supplied by the host.

The ontology carries everything Sequeless needs to plan queries: the types and shapes (D4), the keys (D5), the query capabilities (D6), the suggested deadline and the availability mode (D11). The tenant administrator approves it, and may override the deadline and the availability mode. The merge:

- checks every reference whose range is a class held elsewhere, and records the dependency;
- checks every entity shape against `sq:EntityShape`;
- refuses behaviour on application types (D2);
- prepares no indexes for application types (`IndexPreparationPort` prepares them per root class).

`POST /api/ontology` replaces the whole tenant ontology, so the merge needs its own route or a merge mode (D15, open item 7).

### D4. The ontology contract

Each application publishes:

- **Entities.** An `owl:Class` in the application's namespace with a SHACL node shape that conforms to `sq:EntityShape` (new).
- **Value objects.** An `owl:Class` marked `sq:ValueObject` (new). No ID. It exists only inside an entity, through a property whose range is the value-object class.
- **Properties.** Data properties with XSD ranges. An object property whose range is an entity class is a reference. One whose range is a value-object class is an embedded value.
- **Namespace.** Declared at registration. Sequeless refuses a namespace that overlaps the tenant's or another registration's.
- **Held by.** Each type is marked `sq:heldBy <registration>` (new).

The application's ontology owns its property types. This answers the earlier question of who owns them.

### D5. The entity ID standard

An entity has a **key** and an **ID**.

- **The key** is what the application uses. It may be composite and made of parts of the state, for example `(projectCode, taskNumber)`. It is declared with the OWL 2 axiom `owl:hasKey`, with the key properties in order: `:Task owl:hasKey ( :projectCode :taskNumber )`. Each entity class has exactly one. Each key property has exactly one value (`sh:minCount 1`, `sh:maxCount 1`).
- **The ID** is what Sequeless uses: a name-based UUID of the type IRI and the canonical key. The canonical key is the key parts in declared order, each in a fixed text form, joined with an escaped separator. The starter and Sequeless compute the same UUID. The application never stores it.
- **The identity IRI** is `urn:uuid:<id>`, the form SHACL validation already uses. The HTTP URL is a locator, not the identity. The application may publish a readable key IRI as a second name.
- **Rule: key values never change.** Once an entity exists, the value of each of its key properties is fixed. An application that breaks this rule does not meet the contract. A new key would give a new ID, which Sequeless would see as a delete and a create, and every reference to the old ID would break.
  - An application whose natural key can change declares a key that does not change instead, for example a UUID column or a sequence, and keeps the natural key as an ordinary property.
  - An entity whose whole state is its key is a value object, not an entity.
  - The starter refuses an update that changes a key property, when the key is not the JPA identifier. External, not verified in repo: JPA does not let an application change an entity's identifier, so a key taken from `@Id`, `@IdClass` or `@EmbeddedId` is already fixed.
  - Sequeless does not try to detect a changed key. It has no earlier state to compare with.

The starter derives `owl:hasKey` from the JPA identifier by default (`@Id`, `@IdClass`, `@EmbeddedId`), and the declaration (D18) can override it. External, not verified in repo: the JPA composite identifier annotations, `owl:hasKey` in OWL 2, and name-based UUIDs in RFC 9562.

Open: whether the JSON-LD `@id` changes from the URL to `urn:uuid` (question 1).

### D6. Query capabilities in the ontology

| Item | Level | Term |
|---|---|---|
| Filterable, sortable, searchable, facetable | property | exist: `sq:filterable`, `sq:sortable`, `sq:searchable`, `sq:facet` |
| Operators allowed | property | new, for example `sq:allowedOperator sq:eq`, reusing the operator individuals |
| Key properties | type | `owl:hasKey` (D5) |
| Unique tie-break sort key | type | new |
| Largest page size | type | new |
| Largest `is in` list, largest filter | type | new |
| Total count: exact, estimated or none | type | new |
| Paging: offset, cursor or both | type | new |
| Suggested deadline | type | new |
| Availability mode | type | new, for example `sq:availability` |

Auth scheme and token scope are part of the handshake, not the ontology, so secrets stay out of exportable text (D13).

### D7. The wire format is the filter library's JSON form

Sequeless sends a query to the application as JSON, by POST:

```json
{
  "filter": {"type": "and", "operands": [
    {"type": "field", "path": "project", "op": "is in", "value": ["0b6c…", "7f21…"]},
    {"type": "field", "path": "status", "op": "is", "value": "OPEN"}
  ]},
  "sort": [{"path": "dueDate", "direction": "asc"}],
  "page": {"number": 0, "size": 50}
}
```

- Canonical operator names of the filter library. The contract version pins the operator set.
- A published, versioned JSON Schema for the request and the response, so a non-Java service can implement it.
- References as lowercase UUID strings. Dates as ISO 8601.
- Single-segment paths, plus paths into a value object. Sequeless expands `any` nodes before sending, or refuses them.
- The starter can use `filter-core` to parse and validate. A JPA Criteria translator is new.

### D8. A federation layer over the existing query SPI

- **A remote adapter** implements `BrowsePort` and `ReadPort` and translates a `BrowseQuery` into the wire format. It is tested with the query testkit. Clauses that assume capabilities a source does not declare (facets, exact totals) need a capability switch in the testkit.
- **A routing port** sends each type to its source. Today one implementation is wired for everything.
- **A join planner** runs a one-hop join across sources. It generalises the prototype's `PathResolver`, so the source and target can sit behind different ports. It also merges labels for display, in one browse with `id is in [...]` rather than one read per ID.
- **The ontology** says which source holds each type and which relationship links them. It plans nothing.

The port contract does not change. A field scope whose concrete types span two sources is refused. The field model needs a path segment kind "into a value object", which a remote port may accept and the native port refuses.

### D9. One hop, from an application type to a native type

Version 1 joins through a reference held by the application type, whose value is a Sequeless ID (the Task holds its Project's ID). If the application stores the target's key instead, the starter computes the ID (D5).

Deferred: native objects that refer to application objects. The store refuses a reference to an object it cannot find (`StructuralValidator.java:242`).

### D10. The join limit is one global Sequeless setting

The limit on how many native objects a join may match is a setting of the Sequeless instance: `sequeless.query.join.max-targets`. Default 1,000. The value `0` removes the limit. It is not set per application, per registration or per relationship, and a registered application cannot change it. The limit protects the server's memory and database work. A per-tenant value would let one tenant use the budget of the whole server.

Today the limit is a constant, `MAX_TARGETS = 1000`, in the prototype's `PathResolver` (`PathResolver.java:36`). The resolver reads page 0, and page 1 only when more than 500 match. Raising the constant alone is wrong: a raised limit would return the first 1,000 IDs with no error. The change must read every page of 500 until every ID is read. If a page comes back empty before the total is reached, the read fails. It never returns a partial list, and the failure is not the "narrow the filter" refusal.

With `S` a service's declared `is in` limit and `L` the join limit:

1. Up to `S` matches: one call to the service.
2. Between `S` and `L`: split into calls of up to `S` IDs, each sorted the same way, and merge.
3. Above `L`: refuse, with a message to narrow the filter.

With no limit, a filter that is too broad ends at the request deadline. The user sees "the search took too long", not "narrow the filter".

### D11. Availability and latency are declared per type

The application declares a mode per type in its ontology. The administrator approves it at registration and may override it.

- `live` (default): a browse whose root type is unavailable fails with a typed "source unavailable" error, never an empty list. A native list that expands a reference to an unavailable type returns its own rows, with that part marked unavailable.
- `live-or-cached`: Sequeless serves pages it has read before, marked with their age. The cache is keyed by principal and query.

The application suggests a deadline per type. The administrator may override it. A Sequeless setting caps the whole request. A read is retried once at most. A circuit breaker per registration stops a dead service from holding every request. Defaults are not chosen.

### D12. Sorting across sources is refused

A sort on a property of a type held by another source is refused. The native port refuses traversal sorts too, so nothing is lost against today.

### D13. Trust

Version 1 has no enforcement. Sequeless has no authentication layer, so the token and secret are exchanged and stored but not checked.

Requirements for the future trust model:

- The token is scoped to the application's own namespace (D4).
- Each source enforces its own authorization. Sequeless authorizes the type. The application filters rows for the principal it is given.
- When Sequeless has users, every query and webhook carries the principal as a signed claim.
- A cached page is keyed by principal.
- Webhook signatures cover the timestamp and the event ID, not only the body.
- Re-registration rotates both secrets. Secrets are kept in the registration store, not in the ontology text.
- All traffic uses TLS.
- Registration codes are single-use and short-lived. The ontology endpoint requires the same token.
- Sequeless restricts the addresses it may call, on every call, not only at registration.

What leaves the application: only the rows of the page asked for, and only declared properties. What leaves Sequeless: native IDs in `is in` lists, and the user's filter values.

### D14. Webhooks into the application

Behaviour on native types may call the application through webhooks. The webhook contract reserves these fields: object ID, version, event ID, timestamp, token scope and principal. 5xx responses and transport failures are retried with backoff. Any 4xx is final and recorded.

Open: whether the application may publish commands on its own types that a user can start from Sequeless (question 3). Without them, a user changes a Task only in the Task application.

### D15. Sequeless changes for version 1

All through ports and adapters:

- Registration endpoints: the registration record, the outbound fetch of the ontology, the token and secret exchange, and a stale flag.
- An ontology merge for one registration, with the checks of D3.
- The new `sq:` terms: `sq:EntityShape`, `sq:ValueObject`, `sq:heldBy`, `sq:allowedOperator`, the type-level capability terms, `sq:availability`.
- The federation layer of D8 and the remote adapter.
- The global join limit of D10, and a loop over all pages in `PathResolver`.
- The reserved webhook fields of D14.

Not needed any more: client-supplied object IDs on create.

### D16. Startup check

At startup the starter compares its ontology with the one registered for it. The fingerprint covers types, shapes, keys and capability annotations.

- On a match, the query endpoint serves normally.
- On a mismatch, the application still starts. The query endpoint answers "registration stale". The starter tells Sequeless, with the registration ID and the new fingerprint. Sequeless refuses queries on the application's types until the user re-approves.

There is no backlog to replay.

### D17. Repository and modules

Repository: `sequeless-sync` (the name is open, question 4). Modules:

- `sync-api`: the declaration types and public types. No Spring.
- `sync-core`: ontology generation, ID calculation, query execution over JPA. No Spring.
- `sync-spring-boot-autoconfig`: auto-configuration, the YAML binding (D18), the query endpoint, the ontology endpoint, the registration flow, the state persister SPI.

No Temporal adapter. Deferred: a starter aggregate module and a test kit.

### D18. Declarations are YAML over plain models

The application declares which JPA models it exposes in `sequeless.sync.models`, bound to a `SyncDeclaration` in auto-configuration. Domain classes carry no starter imports. Per model: the JPA type, key override, value objects, capability overrides, deadline and availability.

Version 1 has one source kind, `jpa`. Other kinds (queues, files) cannot be queried live, so they wait for mirroring.

Annotations and a fluent builder stay possible later forms that compile to the same `SyncDeclaration`.

### D19. Platform

Spring Boot 4.x only. Release target Java 21. Build on JDK 25. Spring Boot 3.x is deferred.

### D20. Scale and adopters

Nothing is copied. Scale is query load on the application, which must index what it declares filterable and sortable. Not measured. Adopters: internal only in version 1.

## Design notes

### Query plans for the test case

**Plan A: Tasks where the Project name contains "Apollo", Project name shown, sorted by due date.**

1. Sequeless browses its Projects: `name contains 'Apollo'`, and keeps the IDs. At most the join limit.
2. If no Project matches, the answer is empty and the service is not called.
3. Sequeless calls the Task service: `project is in [ids]` and any Task conditions, sorted by `dueDate` then the tie-break key, page `p` of size `n`. The service returns the page and its total.
4. Sequeless reads the Projects on the page in one browse and merges their `sq:displayLabel` into the rows. A deleted Project shows an empty label.

One remote call and two native queries per page.

**Plan B: no Project filter.** Steps 3 and 4.

**Plan C: Projects that have an open Task.** The service returns a facet on `project` with `status is 'OPEN'`. The buckets are Project IDs. Sequeless browses Projects with `id is in [buckets]`.

### Paging, totals and facets

- One remote call per page in plans A and B. Under the split plan, deep pages cost `(p + 1) × n` rows per call with offset paging, `n` with cursor paging.
- The service gives the total. Split totals add, since each Task has one Project. An estimated total is shown as estimated.
- Facets over application properties come from the application. A facet across sources is not offered.

### Freshness

- Reads are current when made. There is no replica.
- The Project names in step 4 are read after the Task page. A rename in between shows the new name. Acceptable for display.

### Value objects

For an application type, the application evaluates a path into a value object (`price.currency is 'EUR'`) itself. Sequeless needs no runtime form for it. A mirrored type would need one: flattening (`priceAmount` and `priceCurrency` as separate properties, which loses the grouping, the difference between absent and empty, and lists of value objects) or a structured kernel value. That choice is deferred with mirroring.

### What "the JSON-LD `@id` changes" means

Today a JSON-LD response gives `@id` = the URL, and SHACL validation names the same object `urn:uuid:…`. If identity is `urn:uuid`, the JSON-LD `@id` becomes `urn:uuid:…` and the URL moves to another field, for example `url`. Clients that follow links through `@id` change. The alternative keeps `@id` as the URL and documents `urn:uuid` as a second name.

### Open standards compared

Claims marked external were not checked in any Sequeless repository.

| Part | Open standard | Status |
|---|---|---|
| Types and relations | OWL and RDF (W3C) | Used. |
| Shapes | SHACL (W3C) | Used. |
| Keys | `owl:hasKey`, OWL 2 (W3C). External. | Used (D5). |
| Query protocol | OData 4.01 (OASIS, ISO/IEC 20802). External. | Ruled out in review. |
| Joins across sources | SPARQL 1.1 Federated Query (W3C). External. | Ruled out: every adopter would serve SPARQL. |
| Endpoint documentation | OpenAPI. External. | May document the endpoint. Not the contract. |

Not standards, same design (all external): GraphQL federation joins by key lists; PostgreSQL foreign data wrappers and Trino or Calcite connectors accept or decline each condition. Sequeless refuses what a source declines, rather than filtering locally.

## What changed

### Earlier decisions

The first sync design (D1 to D17), the source provider document (its D18 and corrections), and the federated exploration (F1 to F10):

| Earlier | Now |
|---|---|
| Sync D1 Sequeless changes | Replaced by D15. Client-supplied IDs dropped. Webhook fields kept in D14. |
| Sync D2 Registration pull-based | Kept as D3, extended with the ontology handshake. |
| Sync D3 Startup check and pause | Kept as D16. No sync to pause, no backlog. |
| Sync D4 Trust | Kept as D13, extended. |
| Sync D5 IDs computed by the starter | Kept as D5, now the ID standard, composite keys included. The re-creation counter is deferred with mirroring. |
| Sync D6 Architecture (Temporal, outbox) | Deferred with mirroring. |
| Sync D7 Change capture | Deferred with mirroring. |
| Sync D8 Deletes | Deferred with mirroring. |
| Sync D9 Object version | Deferred. Found wrong: outbox IDs are random UUIDs (see the intent document). |
| Sync D10 Stale replay | Deferred with mirroring. |
| Sync D11 Echo | Deferred with mirroring. |
| Sync D12 Ordering | Deferred with mirroring. |
| Sync D13 Refused actions | Deferred. Depends on question 3 (commands). |
| Sync D14 Outbound errors | Kept in D14 for webhooks. The rest deferred. |
| Sync D15 Scale and adopters | Replaced by D20. |
| Sync D16 Modules | Replaced by D17. No Temporal adapter. |
| Sync D17 Platform | Kept as D19. |
| Source provider contract | Deferred with mirroring. |
| Source provider D18 (YAML DSL) | Kept as D18, JPA only. |
| Source provider corrections to D7 and D9 | Kept as input in the intent document. |
| F1 Mirroring default, federation opt-in | Ruled out. Federation first (D1). |
| F2 No behaviour on federated types | Kept as D2. |
| F3 Ontology handshake | Kept as D3 and D4. |
| F4 Entity ID | Kept as D5. |
| F5 Wire format | Kept as D7. |
| F6 Federation layer over the SPI | Kept as D8. |
| F7 One hop | Kept as D9. |
| F8 Join limit | Kept as D10. |
| F9 No cross-source sort | Kept as D12. |
| F10 Availability modes | Kept as D11. `mirrored-fallback` deferred. |

### Ruled out

- **Mirroring as the default.** Federation is first (D1).
- **OData as the wire protocol.** Review decision. The wire is Sequeless's own (D7).
- **SPARQL from adopters.** Too heavy for every application.
- **JSON-LD and Hydra as the full contract.** Ruled out before this document. A JSON-LD export stays an option.
- **A join limit per application or per relationship.** One global setting (D10).
- **A business-key bridge.** Not needed: every entity has an ID computed from its key (D5).
- **Keys that change.** Key values are fixed once an entity exists (D5).
- **Sequeless behaviour on application types** (D2).
- **Pushing native values into the application** (the Project name into the Task service). It is mirroring in reverse.
- **Fetching all application rows and filtering in Sequeless.**
- **An admin applies a generated ontology.** Replaced by registration (D3).
- **A pending-row claim for object IDs.** Replaced by the ID calculation (D5).
- **Annotations or a builder as the only DSL.** YAML is the primary form (D18).

### Deferred

- Mirroring in all forms, including the `mirrored-fallback` availability mode, the source provider contract and non-JPA sources. See `sequeless-mirroring-intent.md`.
- Native objects that refer to application objects.
- Joins of more than one hop.
- A structured value in the kernel.

## Open items

1. **Fingerprint.** Define what the startup check compares, and how it is computed.
2. **Token exchange protocol.** Define the exchange, the secret format and rotation.
3. **HTTP adapter location.** In `sync-spring-boot-autoconfig`, or its own module.
4. **Stale-status surface.** How Sequeless shows a stale registration and refuses its queries.
5. **Canonical key text form.** Write the exact rules per XSD type and the separator escape.
6. **Default deadlines and request budget.**
7. **Ontology merge route.** A merge per registration, since the import replaces the whole tenant ontology.

## Unverified

- Whether the native browse can filter on `id is in [...]`. Plans A and C assume it.
- Whether `filter-core` works in a Spring Boot 4 starter without conflicts.
- Whether the JSON form of `FilterNode` round-trips every operator value without loss.
- Everything marked external: OWL 2 `owl:hasKey`, RFC 9562, JPA composite identifiers, OData, SPARQL, OpenAPI, GraphQL federation, PostgreSQL FDW, Trino, Calcite.
- Latency, load and request sizes. Nothing is measured.

## Questions for a person

1. Is `urn:uuid` the identity, so the JSON-LD `@id` changes from the URL? Or does `@id` stay the URL, with `urn:uuid` as a second name?
2. Should the administrator be able to override a type's availability mode and deadline, or only accept or refuse them as published?
3. May an application publish commands on its own types that users start from Sequeless? Without them, Sequeless is read-only for application types.
4. Is `sequeless-sync` still the right name, now that nothing is synced in version 1?
