# Federated query: an alternative to mirroring

Status: exploration. Nothing is built. This document weighs one alternative to the mirroring design in `sequeless-sync.md` on the same branch line. It does not replace that design. Where it changes a decision of that design, it names the decision (D1 to D17).

Facts were checked against `origin/main` on 2026-12-13 at these commits: sequeless-prototype `27711fd9`, sequeless-query `25d407e`, sequeless-filter `fdb71fe`, sequeless-ontology `6b52ded`, sequeless-store `9857a64`. Facts taken from `sequeless-sync.md` keep the commits recorded there.

## The question

In the baseline design, the starter copies an application's annotated JPA models into Sequeless. Sequeless queries its own copy.

The alternative: the application keeps its objects. The starter serves a standard search and filter contract. Sequeless learns that contract at registration. When a user searches or filters, Sequeless queries the application live. The ontology relates the application's types to the types Sequeless stores itself.

The test case. Projects are stored in Sequeless. Tasks are stored in a separate service. A user wants every Task, filtered by its Project's name, with the Project name shown beside each Task, as a SQL join would give.

## Verdict

Hybrid, with mirroring as the default and federation as an opt-in per type.

The test case works with the Task state left in the service. It needs one call to the service per page of results, plus two queries Sequeless already knows how to run on its own store. The prototype already runs the same plan against its own store, so most of the planning exists. It is bounded: the Project filter must match at most a set number of Projects (1,000 in the prototype today; configurable under this design), and the list cannot be sorted by Project name. Sorting by Project name does not work on Sequeless's own store either.

Federation is a poor fit for any type that Sequeless must run behaviour on: states and transitions, triggers, timers, rollups and knowledge deduction all read state that Sequeless holds. Those types should stay mirrored.

## Review answers (2026-12-13)

The first draft ended with six questions. The answers, and where this document now reflects them:

1. **Behaviour on federated types: not required.** Federated types are browsed, read and sent actions only. The service does not push events. See section 7.
2. **The join limit: must be configurable, and removable.** See section 5.
3. **Identity: the contract requires the application to publish its ontology, entities and value objects, and standardises the entity ID: its IRI, its shape, and so on.** See section 3.
4. **Latency budget: configurable.** See section 6.
5. **Behaviour when the service is down: configurable, declared in the registration handshake as part of the published ontology.** See sections 4 and 6.
6. **Open standard, and the existing SPI.** See section 4. The short answer: OData is the open standard for this kind of query contract, SPARQL is the open standard for federated queries over RDF, and SHACL is the open standard for the shapes. Sequeless already has the SPI: the query ports (`BrowsePort`, `ReadPort`), with a contract testkit. A remote source is one more adapter of that SPI.

### Second round (2026-12-13)

- **Identity.** An entity's key can be composite, made of parts of its state, so the ID cannot be assumed to be a UUID that the service stores. Section 3 now derives the UUID from the composite key, and states what happens when a key part can change.
- **Wire protocol: not OData.** The wire is the filter library's JSON form (section 1). OData stays in the comparison only.
- **Value objects.** Section 3 explains flattening, with an example.
- **Availability.** The mirroring contract (`mirrored-fallback`) is deferred. Its intent is recorded in `sequeless-mirroring-intent.md`, written in ASD-STE100 Simplified Technical English.
- **Settings.** The join limit is one global Sequeless setting. It is not set per application or per relationship. A separate spec documents that change.

## Verified facts

| Area | Fact | Source (origin/main) |
|---|---|---|
| Filter JSON | `FilterNode` already has a JSON form: a `type` discriminator with the values `field`, `any`, `and` and `or`. | filter `filter-core/.../api/FilterNode.java:12-18` |
| Filter leaf | A leaf is `path`, `op`, `value`. `op` is the canonical operator name. `value` is a JSON node. | filter `FieldFilter.java:15` |
| List operator | `is in` (alias `in`) is a built-in operator and takes a JSON array. | filter `BuiltinOperatorContributor.java:29`; `OperatorDefinition.java` (`listValued`) |
| No negation node | The node types are `field`, `any`, `and` and `or`. There is no `not`. | filter `FilterNode.java:18` |
| Field capabilities | A field can carry an allowlist of operators. | filter `FieldDefinition.java` (`permittedOperators`) |
| Three operator vocabularies | The REST `filter[prop][op]` form uses short names (`eq`, `in`, `startswith`, `isnull`). The filter language uses canonical names (`is`, `is in`, `starts with`). The ontology uses `sq:eq`, `sq:in`, `sq:startsWith`. | prototype `ObjectsController.java:197-203`; filter `BuiltinOperatorContributor.java`; ontology `sq-schema.ttl:177-197` |
| Browse input | A browse takes an optional `FilterNode`, optional free text, sort keys, a page and facet paths. | query `query-core/.../api/BrowseQuery.java:24-25` |
| Browse output | A browse returns the items, an exact `long` total and facet buckets. | query `BrowseResult.java:19` |
| Page size | The query port accepts pages of 1 to 500. Offset paging only. The REST browse caps the size at 200. | query `Page.java:25`; prototype `ObjectsController.java:207` |
| Traversal in the port | Field paths can cross a relationship (`FieldPath.isTraversing`). The browse port refuses a traversal path as a filter, sort or facet path. | query `FieldPath.java`; `BrowsePort.java:72-79,101-104`; postgres adapter `BrowseValidation.java:79-80,92-93` |
| Traversal in the prototype | The prototype accepts a one-hop filter such as `assignedTo.name is 'Ada'`. It browses the target type for matching IDs, then filters the source with one `IN` on the relationship. More than 1,000 matching targets is refused. No match gives a filter that matches nothing. | prototype `sequeless-app/.../query/filter/PathResolver.java:24-36,94-105,114-122`; used at `DefaultObjectQueryService.java:159` |
| Showing related data | `expand` returns related objects for each item: at most three relationships and 200 distinct targets per request. Reference labels come from the target type's `sq:displayLabel` property, one read per distinct target. | prototype `related/RelatedObjects.java:34-43`; `ReferenceLabelResolver.java:29-36` |
| Reference sort | A sort on a reference field orders by the target's ID, not by any property of the target. | query `BrowsePort.java:43-44` |
| Reference integrity | A write is refused when a referenced object does not exist, or has the wrong type. | store `StructuralValidator.java:242-248` |
| Walkability | The schema adapter treats every relationship as walkable. Traversal depth defaults to 3. | query `SchemaFieldSource.java:35`; `TraversalConfig.java` (`defaults`) |
| Capabilities in the ontology | `sq:searchable`, `sq:displayLabel`, `sq:filterable` and `sq:sortable` are annotation properties. Filterable defaults to true. Sortable defaults to true for single-valued properties. | ontology `sq-schema.ttl:47,57,62-72` |
| Query capability record | The query layer models four independent capabilities per field: filterable, facetable, searchable, sortable. | query `query-field/.../api/Capabilities.java:38` |
| Port and principal | The browse port takes no authorization scope. The field-scope request carries an optional principal. The prototype authorizes the target type of a one-hop path before browsing it. | query `BrowsePort.java:25-28`; `FieldScopeRequest.java`; prototype `DefaultObjectQueryService.java:455-460` |
| Authentication | Permit-all, one tenant, an anonymous principal. | from `sequeless-sync.md`, verified facts |
| Join limit is a constant | `MAX_TARGETS = 1000` and `PAGE_SIZE = 500` are `static final` fields. Nothing configures them. The resolver reads page 0 and, when needed, page 1, never more. | prototype `PathResolver.java:33,36,94-105` |
| The query SPI | The query ports are an SPI. One implementation is wired at a time, chosen by `sequeless.query.adapter`. The prototype's architecture docs name OpenSearch and a SPARQL endpoint as plausible other adapters. Every `BrowsePort` adapter is expected to pass the testkit's `BrowseContract`. | query `BrowsePort.java:10-19`; `query-testkit/.../BrowseContract.java:55-62`; prototype `docs/architecture/01-overview.md:96`, `docs/architecture/query-port.md:9` |
| No SPARQL endpoint in the app | ADR 0001: the app adds no SPARQL endpoint and no RDF store. Turtle is a view of one response. | prototype `docs/adr/0001-one-body-for-json-and-json-ld.md:16` |
| Object IRI, validation | For SHACL validation, an object becomes the IRI `urn:uuid:<id>`. A reference becomes `urn:uuid:<target>`. | ontology `ShaclDataGraphBuilder.java:25-30,71,86` |
| Object IRI, JSON-LD | The JSON-LD response uses the object's URL, `/objects/<type>/<id>`, as `@id`. | prototype `rest/jsonld/JsonLdDecorator.java:87` |
| Shapes | SHACL shapes live in the ontology document and are checked by a `ShapeValidationPort` backed by Jena SHACL. | ontology `ShaclValidationPort.java:19-32` |
| Object ID | Sequeless object identity is a UUID by design, not a key derived from the ontology, so that a reference needs no target type. | kernel `kernel-values/.../ObjectId.java:7-10` (commit `2a39eeb`) |
| Value types | A property value is one of text, integer, decimal, boolean, date-time, date, reference or list. There is no structured value, so no value object. | kernel `kernel-values/.../Value.java:22-23` |

## 1. The wire format

Decided in review: the wire format is the filter language's JSON form, not OData. That form already exists, through Jackson annotations. A Task search could carry:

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

What must be added:

- **One operator vocabulary on the wire.** Three exist today (see the facts). Use the filter library's canonical names, since its JSON form is the one that already exists. The contract version pins the operator set.
- **A published schema for the JSON.** The Jackson form is an implementation detail today. The contract needs a JSON Schema for it, versioned, so a non-Java service can implement it.
- **Value encoding.** References as lowercase UUID strings. Dates and date-times as ISO 8601 strings, matching the `date` and `date-time` formats the operators already know.
- **Limits.** The service declares its largest `is in` list and its largest filter (node count). Sequeless splits or refuses a query that is larger.
- **Single-segment paths only.** The service never follows a path into Sequeless. `any` nodes are expanded by Sequeless before sending (the library has `AnyFilterExpander`), or refused.
- **POST, not GET.** A list of 1,000 UUIDs does not fit in a query string.
- **A Java implementation for the starter.** The starter can depend on `filter-core` to parse and validate. `filter-sql-adapter` already translates a filter to SQL. A JPA Criteria translator would be new.

No `not` node is needed for the test case. `is not` and `does not exist` cover most uses.

## 2. Where the join goes

The query layer has no cross-source join, and its browse port refuses traversal paths outright. The prototype's application layer has a one-hop semi-join (`PathResolver`) that sits above the port: browse the target type for IDs, then rewrite the path into `IN` on the source. That is the plan federation needs.

The join belongs in a federation layer above the browse port, not in the port and not in the ontology:

- **The query layer** keeps its port per source. A remote source is one more `BrowsePort` adapter that translates a `BrowseQuery` into the wire contract. The port contract does not change.
- **The semantic layer** (the ontology) says which source holds each type, and which relationship links them. It plans nothing and runs nothing.
- **A federation layer** routes each type to its port and runs the join. It is `PathResolver` generalised: the source and the target can sit behind different ports. It also merges labels for display, which `expand` and `ReferenceLabelResolver` do today for one store.

A field scope whose concrete types span two sources (a class hierarchy split between Sequeless and a service) must be refused. The port matches all `concreteTypes` in one call.

## 3. The ontology contract and the entity ID

Decided in review: the contract requires each application to publish its ontology, naming its entities and its value objects, and it standardises the entity ID. This section proposes that standard.

### What the application publishes

- **Entities.** Each entity type is an `owl:Class` in the application's namespace, with a SHACL node shape (`sh:targetClass`). Each must conform to a shape that Sequeless publishes in its `sq:` vocabulary, for example `sq:EntityShape` (new).
- **Value objects.** A value object (for example Money or Address) is an `owl:Class` marked as a value object (new term, for example `sq:ValueObject`). It has no ID. It exists only inside an entity, through a property whose range is the value-object class.
- **Properties.** Data properties with XSD ranges. Object properties whose range is an entity class are references. Object properties whose range is a value-object class are embedded values.
- **Query capabilities and availability.** As `sq:` annotations in the same document. See section 4.

### The entity ID standard

An entity has two identifiers. They do different jobs.

- **The key** is what the application uses: one property, or several (a composite key). It can be made of parts of the entity's state, for example `(projectCode, taskNumber)`.
- **The ID** is what Sequeless uses: one UUID. Sequeless needs it because its object identity is a UUID by design (`ObjectId.java:7-10`). A reference holds only a UUID, with no type beside it.

The application never has to store the ID. The starter computes it from the key. A composite key therefore fits.

| Part | Rule |
|---|---|
| Key declaration | The standard OWL 2 axiom `owl:hasKey` on the entity class, with an ordered list of its key properties: `:Task owl:hasKey ( :projectCode :taskNumber )`. One property or many. The list order is the order of the parts in the canonical key. No new `sq:` term is needed. External, not verified in repo: `owl:hasKey` is defined in OWL 2 (W3C), and two individuals with equal values for every key property are the same individual, which is the meaning this contract needs. `owl:hasKey` is not used in any Sequeless repository today. |
| Key rules | Each entity class has exactly one `owl:hasKey`. Each key property is single-valued (`sh:minCount 1`, `sh:maxCount 1` in the entity's shape). A key property's value must not change (see below). Every key property is therefore treated as immutable; no separate "immutable" term is needed. The existing `sq:readOnly` (`sq-schema.ttl:52`) means something else and is not reused. |
| Canonical key | The key parts in declared order, each written in a fixed text form (canonical lowercase UUID, ISO 8601 date, decimal without trailing zeros, and so on), joined with a separator that is escaped inside values. The spec of this form is part of the contract, so the starter and Sequeless compute the same text. |
| ID value | A name-based UUID of the type IRI and the canonical key. This is the D5 calculation. External, not verified in repo: name-based UUIDs (versions 3 and 5) are defined in RFC 9562. On the JSON wire, the ID is the lowercase canonical string. |
| Identity IRI | `urn:uuid:<id>`. This is already the form the SHACL validator gives every object and every reference (`ShaclDataGraphBuilder.java:71,86`). |
| Key IRI (optional) | The application may also publish a readable IRI built from the key, for example `https://tasks.example.com/id/task/APOLLO/42`. It is a second name for the same entity, not the identity. |
| Locator | The HTTP URL `/objects/<type>/<id>` is where an object can be fetched. It is not its identity. |
| Type IRIs | Absolute IRIs in a namespace the application declares at registration. Sequeless refuses a namespace that overlaps the tenant's or another registration's. This also gives D4 its rule that a token is scoped to the application's own types. |
| Shape of `sq:EntityShape` | The node is an IRI matching `^urn:uuid:[0-9a-f-]{36}$`, has exactly one type in the declaring application's namespace, and has a value for every key part. |

**When a key part can change.** The ID is computed from the key, so a new key gives a new ID. To Sequeless that is a delete and a create: references to the old ID dangle, and a saved link stops working. Two ways to handle it:

1. **Key parts must not change.** The contract requires it, and the application refuses an update to a key part. This is the recommended rule.
2. **The application keeps a surrogate.** If a key part must change, the application stores a key that does not change (a UUID column, or a sequence) and declares that as the key instead.

A key that is the whole state of the entity (every property is a key part) is a value, not an entity. It should be modelled as a value object.

**What "the JSON-LD `@id` changes" means.** Today, a JSON-LD response gives each object `@id` = its URL, for example `https://host/api/objects/task/0b6c…` (`JsonLdDecorator.java:87`). The SHACL validator names the same object `urn:uuid:0b6c…`. If the standard says identity is `urn:uuid`, then the JSON-LD response must say so too: `@id` becomes `urn:uuid:0b6c…`, and the URL moves to another field, for example `url`. A client that today reads `@id` to follow a link would have to read `url` instead. That is the change. The other choice keeps `@id` as the URL and accepts that one object has two names across Sequeless. Either way, the two must be linked in one documented place.

### Value objects and flattening

A value object is a group of values with no identity of its own, for example Money (`amount`, `currency`) on a Task's `price`.

Sequeless cannot store a group today. A property value is one text, number, boolean, date, reference or list (`Value.java:22-23`). "Flattening" means storing each part of the group as its own property of the entity:

| The application has | Flattened in Sequeless |
|---|---|
| `Task.price = Money(amount 120.00, currency EUR)` | `Task.priceAmount = 120.00`, `Task.priceCurrency = "EUR"` |
| `Task.site = Address(street, city, postcode)` | `Task.siteStreet`, `Task.siteCity`, `Task.sitePostcode` |

What flattening loses:

- **The grouping.** Sequeless no longer knows that `priceAmount` and `priceCurrency` belong together. A rule such as "amount is valid only with a currency" must be written as a shape on the entity.
- **Absent versus empty.** `price` absent and `price` with both parts empty look the same.
- **Lists of value objects.** A Task with several Addresses cannot be flattened into fixed properties. It needs a structured value in the kernel, or the value objects become entities.

For federated types this matters less: the service evaluates `price.currency is 'EUR'` itself. But the query layer reads a dotted path as a traversal across a relationship, and the browse port refuses traversal (`BrowsePort.java:72-79`). The field model needs a second kind of path segment, "into a value object", that a remote port may accept. For mirrored types, the choice is open: flatten, or add a structured value to the kernel.

The `sq:` vocabulary has none of the new terms (`sq:EntityShape`, `sq:ValueObject`, `sq:heldBy`). Keys use the standard `owl:hasKey`.

### The relation in the test case

The test case has the reference on the remote side: each Task holds the ID of its Project. That is the easy direction.

- The service's ontology declares `Task.project` as an object property whose range is Sequeless's `Project` class. The join key is the property value: a `urn:uuid` IRI in RDF, a UUID string on the wire. If the service stores the Project's key rather than its ID, the starter computes the ID from that key (section 3).
- The service owns the relation, because it stores the key. Sequeless validates at registration that the range class exists, and records that the registration depends on it. A later change to `Project` that removes the class marks the registration stale (D3).
- The ontology marks `Task` as held by a remote source, for example `sq:heldBy <registration>`.

Because every entity on both sides has an ID in one form, a join on business keys is no longer needed: a service that stores a project code can still publish the Project ID, if it can compute or look it up. A bridge on business keys stays deferred.

One harder case is also deferred: **native objects that reference remote ones** (a Project with a `lead` Task). The store refuses a reference to an object it cannot find (`StructuralValidator.java:242`). It would need a check against the remote source on write, or an unchecked reference type.

## 4. What the service publishes at registration

Registration stays pull-based (D2). Decided in review: the query capabilities and the availability settings are part of the handshake, published inside the application's ontology as `sq:` annotations, not in a separate document. One document then carries the types, the shapes, what can be asked of them and how they behave when the service is down. The D3 fingerprint covers all of it.

Some of these terms exist already. `sq:filterable`, `sq:sortable`, `sq:searchable` and `sq:facet` are annotation properties in `sq-schema.ttl` (lines 37, 47, 62, 68), and the operators exist as individuals (`sq:eq` to `sq:notNull`, lines 177-197). The rest are new.

| Item | Level | Term | Why the planner needs it |
|---|---|---|---|
| Filterable, sortable, searchable, facetable | property | exists | The same four flags the query layer uses (`Capabilities.java:38`). |
| Operators allowed | property | new, for example `sq:allowedOperator sq:eq` | Mirrors `FieldDefinition.permittedOperators`. Lets the planner refuse rather than send. |
| Key properties and their order | type | `owl:hasKey` (OWL 2, section 3) | To compute the ID. |
| Unique tie-break sort key | type | new | Stable pages need a total order, as the native port guarantees. |
| Largest page size | type | new | So Sequeless never asks for more. |
| Largest `is in` list, largest filter | type | new | So Sequeless splits or refuses (section 5). |
| Total count: exact, estimated or none | type | new | So the UI can say "about" or hide the page count. |
| Paging: offset, cursor or both | type | new | Cursor paging makes the split plan cheaper. |
| Suggested deadline | type | new | A default for the latency budget (section 6). |
| Availability mode | type | new, for example `sq:availability` | What Sequeless does when the service is down (section 6). |

The join limit is not in this table. It is one global Sequeless setting (section 5).
| Auth scheme and token scope | registration | handshake, not ontology | Secrets stay out of the ontology text (D4). |

The application proposes these values. The tenant administrator approves them with the registration (D2), and may override the deadline and the availability mode on the Sequeless side.

### Open standards, and the SPI Sequeless already has

There is no single open standard that covers the whole contract: an ontology, a query protocol with capability discovery, and joins across sources. There are open standards for each part. Claims marked external were not checked in any Sequeless repository.

| Part | Open standard | Fit |
|---|---|---|
| Types and relations | OWL and RDF (W3C). | Already used. The application's ontology is OWL in Turtle. |
| Shapes, including the entity ID shape | SHACL (W3C). | Already used: shapes live in the ontology and Jena SHACL checks them (`ShaclValidationPort.java:19-32`). |
| The query protocol | OData 4.01 (OASIS; also published as ISO/IEC 20802). External. | Not chosen (review decision). The closest match. `$filter`, `$orderby`, `$top`, `$skip`, `$count`, `$search`, server-driven paging, `in` lists, and aggregation (`$apply=groupby`) for facets. Its Capabilities vocabulary (filter, sort and count restrictions per property) is the same idea as the table above. A query can be sent in a request body, which a 1,000-ID list needs. External. Java server libraries exist for JPA (Apache Olingo). External. |
| Joins across sources | SPARQL 1.1 Federated Query (W3C), the `SERVICE` keyword. External. | The right standard in theory, since Sequeless thinks in RDF. In practice it means every application serves a SPARQL endpoint over its JPA data, through a mapping such as R2RML (W3C) and a virtualising engine. External. ADR 0001 already ruled out a SPARQL endpoint in the Sequeless app itself (`0001-one-body-for-json-and-json-ld.md:16`). Asking every adopter for one is heavier still. |
| Documentation of the endpoint | OpenAPI. External. | Describes the endpoint. Has no filter grammar or capability flags, so it cannot be the contract. |

The other systems compared in the first draft are not open standards but show the same design. All external:

- **GraphQL federation** (Apollo style) relates types across services with a `@key`, and a router fetches entities by key in batches. Same as section 3: the owning service declares the key; the router joins on key lists.
- **PostgreSQL foreign data wrappers** send a condition to the remote only when the remote can evaluate it, and apply the rest locally. Sequeless should refuse instead of fetching everything.
- **Trino and Calcite connectors** let each connector accept or decline a filter, a limit and a top-N. Same lesson: capabilities per operator and per property.

**The SPI Sequeless already has.** The query side is an SPI: `ReadPort`, `BrowsePort` and `IndexPreparationPort`, chosen by `sequeless.query.adapter`, with a contract testkit (`BrowseContract`) that any adapter must pass. The prototype's architecture docs already name a SPARQL endpoint as a plausible adapter (`query-port.md:9`). A remote source is one more adapter of this SPI: it translates a `BrowseQuery` into the wire protocol, and back. Two things change around it:

- **Routing.** Today exactly one implementation is wired (`BrowsePort.java:10-13`). Federation needs a routing port that sends each type to its source. The routing port and the join planner form the federation layer (section 2).
- **The contract testkit.** A remote adapter can pass most of `BrowseContract` against a test service. Some clauses need a capability switch: a source that declares no facets, or estimated totals, cannot meet the clauses that assume them.

**Decision.** The description stays in the open standards Sequeless already uses: OWL for types, SHACL for shapes, `sq:` annotations for capabilities. The query protocol on the wire is Sequeless's own: the filter library's JSON form (section 1), with paging, sorting, text and facets beside it. OData was considered and not chosen. SPARQL is not required from adopters.

## 5. Query plans for the test case

The Task service stores `project` as a Sequeless Project ID.

**Plan A: Tasks where the Project name contains "Apollo", Project name shown, sorted by due date.**

1. Sequeless browses its Projects: `name contains 'Apollo'`. It keeps the IDs. This is exactly `PathResolver.resolve`. At most the join limit (1,000 by default), read in pages of 500.
2. If no Project matches, the answer is empty. No call is made to the service.
3. Sequeless calls the service: `project is in [ids]` and any Task conditions, sorted by `dueDate` then the key, page `p` of size `n`. The service returns the page and its total.
4. Sequeless reads the distinct Project IDs on the page (at most `n`) and takes each one's `sq:displayLabel`. It merges the names into the rows. A Project that has since been deleted shows an empty label, as `ReferenceLabelResolver` does today.

Cost per page: one remote call and two native queries. Step 4 should be one browse with `id is in [...]`, not one read per ID as `ReferenceLabelResolver` does now.

**Plan B: the same list without a Project filter.** Steps 3 and 4 only.

**Plan C: the reverse, Projects that have an open Task.** The service is asked for a facet on `project` with `status is 'OPEN'`. The buckets are the Project IDs. Sequeless then browses Projects with `id is in [buckets]`. This needs the service to support facets, and the bucket count is bounded the same way.

**What bounds this.**

- The join limit: how many Projects the native filter may match. 1,000 today.
- The service's largest `is in` list.
- The page size: the smaller of the native cap and the service's cap.

**The join limit is one global Sequeless setting.** Decided in review. Today it is a constant (`PathResolver.java:36`). The fix makes it a setting of the Sequeless instance, default 1,000, which can be raised or removed. It is not set per application, per registration or per relationship, and a registered application cannot change it. A separate spec on `sequeless-home` documents the change.

Raising or removing the limit has consequences that the design must carry:

- **Reading the IDs.** The native port returns at most 500 objects per page (`Page.java:25`), and the resolver reads at most two pages (`PathResolver.java:94-105`). A higher limit needs a loop, and offset paging over a large set gets slower page by page. A query that returns IDs only, with keyset paging, is the better tool.
- **Sending the IDs.** Above the service's own `is in` limit, the single call becomes the split plan below. So raising the limit past a service's `is in` limit means building the split plan. The two limits do different jobs: the service's limit is a fact about the service, declared in its ontology; the join limit is Sequeless's policy about cost, set once for the instance.
- **Size.** A UUID is 36 characters as text, so 1,000 IDs is about 36 kB per call, and 100,000 IDs is about 3.6 MB. This is a calculation, not a measurement.
- **The last stop.** With no join limit, a filter that is too broad ends at the request deadline (section 6) instead of a refusal. The user should see the two differently: "narrow the filter" against "the search took too long".

**Plans by size of the native side.** With `L` the join limit and `S` the service's `is in` limit:

1. **Up to `S` matches:** one call to the service.
2. **Between `S` and `L`:** split. Send `k` calls of up to `S` IDs, each sorted the same way, and merge them. Each Task has one Project, so the totals add up exactly. With offset paging, page `p` needs `(p + 1) × n` rows from each call. With cursor paging, each call returns only `n`.
3. **Above `L`:** refuse, with a message to narrow the filter.

Two other options were considered and rejected:

- **Push the Project name to the service.** The service keeps a copy of the name. This is mirroring in the other direction, and it reopens every freshness question.
- **Fetch all Tasks and filter in Sequeless.** It moves the whole table on every query.

## 6. The hard parts

- **Sorting across sources.** Sorting Tasks by Project name needs an order that only Sequeless knows. It is refused. The native port refuses it too (`BrowsePort.java:72-79`), and a sort on a reference orders by target ID only (`BrowsePort.java:43-44`). So federation loses nothing here that the native store has today.
- **Paging.** One remote call per page in plans A and B. With the split plan, deep pages get expensive under offset paging. The contract should offer cursor paging.
- **Total counts.** The service gives the total. With the split plan the totals add. If the service only estimates, the UI must say so.
- **Facets.** Facets over Task properties come from the service. A facet across both sources is not offered.
- **The service is down.** What happens is configurable per type, declared in the application's ontology and approved at registration (review answer 5). Modes for v1:
  - `live` (default): a browse whose root type is remote fails with a typed "source unavailable" error, never an empty list. A native list that expands a remote relationship returns its own rows, with the remote part marked unavailable.
  - `live-or-cached`: Sequeless serves pages it has read before, marked with their age. The cache is keyed by principal and query, and holds only what was asked for, so it is never complete.
  A third mode, `mirrored-fallback`, keeps a copy through the sync path and reads it when the service is down. It is deferred. Its intent is in `sequeless-mirroring-intent.md`.
  Retrying a read once is enough in every mode. A circuit breaker per registration stops a dead service from holding every request.
- **Latency.** Each page waits for the service. The native steps add two queries. Configurable (review answer 4): the application suggests a deadline per type in its ontology, the administrator can override it, and a Sequeless setting caps the whole request. Defaults are not chosen yet.
- **Load.** Every user search becomes a query on the service. The service must index what it declares filterable and sortable. Sequeless should not cache results across principals (section 8).

## 7. Freshness and consistency

- **Live reads are current when read.** There is no replica to lag. The mirrored design shows a Task change only after the outbox and the workflow have delivered it.
- **After an action.** An action on a Task becomes a call to the service. If the service commits before it answers, the next read shows the new state. In the mirrored design, the user may see the old state until replication catches up.
- **No snapshot across sources.** The Project names in step 4 are read after the Task page in step 3. A rename in between shows the new name beside a row that was matched on the old one. This is acceptable for display.
- **No Sequeless behaviour on a remote type.** Decided in review: none is required. States and transitions, `ON_CHANGE` triggers, timers, rollups (`sq:derivedBy`, for example an open-Task count on Project) and knowledge deduction all read state that Sequeless holds, so they are not offered on federated types. The ontology merge refuses a behaviour declaration that targets a type held by a service, and a rollup whose `sq:over` is one. The service needs no event feed. Actions still go to the service as webhooks.

## 8. Security

- **Which principal the service sees.** Today, only Sequeless itself: there is no user authentication, so there is no user to pass on. The service sees the registration token (D4). When Sequeless gains users, the request carries the principal as a signed claim, which D1 already reserves.
- **Each source enforces its own authorisation.** Sequeless authorises the type, as the prototype does before a one-hop browse (`DefaultObjectQueryService.java:455-460`). The service filters rows for the principal it is given. Neither trusts the other's filtering.
- **Caching.** A cached remote page must be keyed by principal. The field-scope stamp warns about the same risk for facet lists (`TraversalConfig.java`, `rbacFiltersFacets`).
- **What leaves the application.** Only the rows of the page asked for, and only the properties the type declares. Less leaves than with mirroring, which copies every row.
- **What leaves Sequeless.** The `is in` list sends Sequeless Project IDs to the service, and the user's filter values (including free text) go with it. The service already stores those IDs. The filter values are new.
- **Address restriction.** Sequeless now calls the service on every search, not only at registration. The D4 rule that restricts the addresses Sequeless may call applies to every call.

## 9. Changes to the baseline design, for a federated type

Mirrored types keep the baseline unchanged. For a type marked as held by a service:

| Decision | Change |
|---|---|
| D1 Sequeless changes | Client-supplied IDs are not needed. The stale flag is still needed. The webhook still needs an object ID and a version, now the service's ID and ETag. The reserved principal field matters more: it is also sent on queries. New: the federation layer (a routing port and the join planner), a remote `BrowsePort` and `ReadPort` adapter, and the new `sq:` terms of sections 3 and 4. |
| D2 Registration | Still pull-based. The ontology now also carries the entity shapes, the capabilities, the deadline and the availability mode. The administrator approves them and may override some. The merge checks every cross-source range and every entity shape, refuses behaviour on remote types, and must not prepare indexes for remote types (`IndexPreparationPort` prepares them per root class). |
| D3 Startup check | The fingerprint covers the capability annotations as well. On a mismatch, queries on the type are refused, instead of sync pausing. There is no backlog to replay. |
| D5 Object IDs | Not needed for storage. The ID standard (section 3) requires a UUID for every entity, so the D5 calculation becomes part of the contract: a name-based UUID from the type IRI and the canonical, possibly composite, key. The re-creation counter is not needed, because Sequeless keeps no soft-deleted copy of a remote object. |
| D6 Architecture, D7 Change capture | No outbox, no per-object workflow, no entity listeners. This is the largest saving. The deferred `mirrored-fallback` mode would bring them back for one type. |
| D8 Deletes | Not applicable. |
| D9 Version, D10 Stale replay | No replication version. The version is the service's own, used only for optimistic checks on actions. |
| D11 Echo, D12 Ordering | Not applicable. |
| D13 Refused actions | Simpler. A transition on a remote type is a command to the service. A refusal is the outcome: there is no Sequeless state to undo. |
| D14 Outbound errors | Applies to actions only. Reads retry once at most, within the request budget. |
| D15 Scale | Nothing is copied. Scale becomes query load on the service. |
| D16 Modules | The starter gains a query endpoint (the filter JSON contract, section 1) and publishes the extended ontology. The Temporal adapter is not needed for federated types. |

## 10. A rule for choosing

Apply per type. **Mirror** the type when any of these hold:

1. Sequeless runs behaviour on it: states, transitions, triggers, timers, rollups or knowledge deduction. Federated types do not support behaviour.
2. Objects stored in Sequeless refer to it and need the reference checked on write.
3. Users need it sorted or filtered by a property of a type held elsewhere, and the join limit or its cost is not acceptable.
4. It must be fully readable while its application is down.
5. It is small (thousands of rows, not millions) and joined often. Copying it is cheaper than calling for it.

**Federate** the type only when none of those hold, and the application owns its lifecycle. Typical cases are large or fast-changing types owned by another team, which Sequeless browses, shows and sends actions to.

In the test case, Projects stay native and Tasks can be federated.

## Proposed decisions

- **F1.** Mirroring stays the default. Federation is an opt-in per type.
- **F2.** Federated types carry no Sequeless behaviour. The ontology merge refuses it.
- **F3.** Every application publishes its ontology: entity classes, value-object classes, SHACL shapes, key parts, and the `sq:` capability, deadline and availability annotations. The administrator approves it at registration and may override the deadline and the availability mode.
- **F4.** An entity's identity is `urn:uuid:<uuid>`, where the UUID is name-based, from the type IRI and the canonical key. The key may be composite. Key parts must not change. The URL is a locator.
- **F5.** The wire protocol is Sequeless's own: the filter library's JSON form. Not OData.
- **F6.** A remote source is an adapter of the existing query SPI (`BrowsePort`, `ReadPort`), tested with the query testkit. A routing port and the join planner, generalised from the prototype's `PathResolver`, form the federation layer. The port contract does not change.
- **F7.** v1 supports one hop, from a remote type to a native one, through a reference that holds a Sequeless ID.
- **F8.** The join limit is one global Sequeless setting, default 1,000, which can be raised or removed. Between a service's `is in` limit and the join limit, the planner splits the call. Above the join limit, it refuses.
- **F9.** A sort on a property of another source is refused.
- **F10.** Availability is per type: `live` (default) or `live-or-cached`. An unavailable source never gives an empty result. `mirrored-fallback` is deferred; its intent is recorded.

## Unverified

- Whether the native browse can filter on `id is in [...]`. Step 4 of plan A assumes it. Not checked.
- Whether `filter-core` can be used from a Spring Boot 4 starter without conflicts. Its annotations show Jackson and Lombok. Its full dependency set was not checked.
- Whether the Jackson form of `FilterNode` round-trips every operator value without loss. The DSL round-trip is documented (`FilterSerializer`); the JSON round-trip was not checked.
- Everything said about OData, SPARQL Federated Query, R2RML, Apache Olingo, RFC 9562, OpenAPI, GraphQL federation, PostgreSQL FDW, Trino and Calcite is external.
- Latency, load and request sizes. Nothing is measured.

## Questions for a person

1. Identity: is `urn:uuid` the identity, which changes the JSON-LD `@id` from the URL to `urn:uuid` and moves the URL to another field? Or does `@id` stay the URL, with `urn:uuid` documented as a second name?
2. Value objects in mirrored types: flatten them, or add a structured value to the kernel? Lists of value objects need the second.
3. Is "key parts must not change" acceptable as a contract rule, with a surrogate key as the way out?
