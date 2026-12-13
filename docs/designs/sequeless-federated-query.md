# Federated query: an alternative to mirroring

Status: exploration. Nothing is built. This document weighs one alternative to the mirroring design in `sequeless-sync.md` on the same branch line. It does not replace that design. Where it changes a decision of that design, it names the decision (D1 to D17).

Facts were checked against `origin/main` on 2026-12-13 at these commits: sequeless-prototype `27711fd9`, sequeless-query `25d407e`, sequeless-filter `fdb71fe`, sequeless-ontology `6b52ded`, sequeless-store `9857a64`. Facts taken from `sequeless-sync.md` keep the commits recorded there.

## The question

In the baseline design, the starter copies an application's annotated JPA models into Sequeless. Sequeless queries its own copy.

The alternative: the application keeps its objects. The starter serves a standard search and filter contract. Sequeless learns that contract at registration. When a user searches or filters, Sequeless queries the application live. The ontology relates the application's types to the types Sequeless stores itself.

The test case. Projects are stored in Sequeless. Tasks are stored in a separate service. A user wants every Task, filtered by its Project's name, with the Project name shown beside each Task, as a SQL join would give.

## Verdict

Hybrid, with mirroring as the default and federation as an opt-in per type.

The test case works with the Task state left in the service. It needs one call to the service per page of results, plus two queries Sequeless already knows how to run on its own store. The prototype already runs the same plan against its own store, so most of the planning exists. It is bounded: the Project filter must match at most a fixed number of Projects (1,000 in the prototype today), and the list cannot be sorted by Project name. Sorting by Project name does not work on Sequeless's own store either.

Federation is a poor fit for any type that Sequeless must run behaviour on: states and transitions, triggers, timers, rollups and knowledge deduction all read state that Sequeless holds. Those types should stay mirrored.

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

## 1. The wire format

The filter language can serve as the wire format. Its JSON form already exists and round-trips through Jackson. A Task search could carry:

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

## 3. The relation in the ontology

The test case has the reference on the remote side: each Task holds the ID of its Project. That is the easy direction.

- The service's ontology declares `Task.project` as an object property whose range is Sequeless's `Project` class. The join key is the property value, which is a Sequeless object ID.
- The service owns the relation, because it stores the key. Sequeless validates at registration that the range class exists, and records that the registration depends on it. A later change to `Project` that removes the class marks the registration stale (D3).
- The ontology marks `Task` as held by a remote source. This needs a new annotation, for example `sq:heldBy <registration>`. Nothing in the `sq:` vocabulary says this today.

Two harder cases are deferred:

- **Native objects that reference remote ones** (a Project with a `lead` Task). The store refuses a reference to an object it cannot find (`StructuralValidator.java:242`). It would need a check against the remote source on write, or an unchecked reference type.
- **Joins on business keys** (the service stores a project code, not a Sequeless ID). This needs a bridge declared in the tenant ontology, owned by the tenant administrator, mapping a local property to a remote one.

## 4. What the service publishes at registration

Registration stays pull-based (D2). Beside its ontology, the service publishes a capability document. Per type:

| Item | Why the planner needs it |
|---|---|
| Key property and its type | To read one object and to merge results. |
| Each property: JSON Schema type and format | To validate filter values before sending. |
| Each property: filterable, sortable, searchable, facetable | The same four flags the query layer already uses. |
| Operators allowed per property | Mirrors `FieldDefinition.permittedOperators`. Lets the planner refuse rather than send. |
| Sortable keys and a unique tie-break key | Stable pages need a total order, as the native port guarantees. |
| Largest page size | So Sequeless never asks for more. |
| Largest `is in` list and largest filter | So Sequeless splits or refuses. |
| Total count: exact, estimated, or none | So the UI can say "about" or hide the page count. |
| Paging: offset, cursor, or both | Cursor paging makes the split plan in section 5 cheaper. |
| Free-text search: yes or no | The native port matches text against searchable fields. |
| Auth scheme and token scope | Section 8. |
| Contract version and a fingerprint | D3: a mismatch makes the type unavailable. |

How this compares with existing standards. All claims in this list are external and were not checked in any Sequeless repository.

- **OpenAPI** describes endpoints and parameters, but has no standard filter grammar or capability flags. It could document the contract. It cannot be the contract.
- **OData** has the closest match: `$filter`, `$orderby`, `$top`, `$skip`, `$count`, and a capabilities vocabulary (filter and sort restrictions per property) published in `$metadata`. It is worth borrowing the capability terms, not adopting the protocol.
- **GraphQL federation** (Apollo style) relates types across services with a `@key` directive, and a router fetches entities by key in batches. This is the same idea as section 3: the owning service declares the key, and the router joins by key lists.
- **PostgreSQL foreign data wrappers** let the planner ask a remote source which conditions it can evaluate and what a scan costs. `postgres_fdw` sends a condition to the remote only when it uses built-in operators. Conditions it cannot send are applied locally after the fetch. This is the model for "refuse or split" in Sequeless, with one difference: Sequeless should refuse rather than fetch everything and filter locally.
- **Trino and Calcite connectors** let each connector accept or decline a filter, a limit and a top-N. Whatever the connector declines stays in the engine. Same lesson: the capability document must be per operator and per property.

## 5. Query plans for the test case

The Task service stores `project` as a Sequeless Project ID.

**Plan A: Tasks where the Project name contains "Apollo", Project name shown, sorted by due date.**

1. Sequeless browses its Projects: `name contains 'Apollo'`. It keeps the IDs. This is exactly `PathResolver.resolve`. At most 1,000 IDs, read in pages of 500.
2. If no Project matches, the answer is empty. No call is made to the service.
3. Sequeless calls the service: `project is in [ids]` and any Task conditions, sorted by `dueDate` then the key, page `p` of size `n`. The service returns the page and its total.
4. Sequeless reads the distinct Project IDs on the page (at most `n`) and takes each one's `sq:displayLabel`. It merges the names into the rows. A Project that has since been deleted shows an empty label, as `ReferenceLabelResolver` does today.

Cost per page: one remote call and two native queries. Step 4 should be one browse with `id is in [...]`, not one read per ID as `ReferenceLabelResolver` does now.

**Plan B: the same list without a Project filter.** Steps 3 and 4 only.

**Plan C: the reverse, Projects that have an open Task.** The service is asked for a facet on `project` with `status is 'OPEN'`. The buckets are the Project IDs. Sequeless then browses Projects with `id is in [buckets]`. This needs the service to support facets, and the bucket count is bounded the same way.

**What bounds this.**

- The number of Projects the native filter matches (1,000 today).
- The service's largest `is in` list.
- The page size: the smaller of the native cap and the service's cap.

**When the Project side is large.** A filter such as `name contains 'a'` can match tens of thousands of Projects. Three options:

1. **Refuse,** with a message to narrow the filter. This is what the prototype does natively today. It is the recommended v1 behaviour.
2. **Split the list.** Send `k` calls of up to the service's `is in` limit, each sorted the same way, and merge them. Each Task has one Project, so the totals add up exactly. The cost grows with the page number: page `p` needs `(p + 1) × n` rows from each call with offset paging. With cursor paging, each call returns only `n`. Cap `k`.
3. **Push the Project name to the service.** The service keeps a copy of the Project name. This is mirroring in the other direction, and it reopens every freshness question.

Fetching all Tasks and filtering in Sequeless is not an option. It moves the whole table on every query.

## 6. The hard parts

- **Sorting across sources.** Sorting Tasks by Project name needs an order that only Sequeless knows. It is refused. The native port refuses it too (`BrowsePort.java:72-79`), and a sort on a reference orders by target ID only (`BrowsePort.java:43-44`). So federation loses nothing here that the native store has today.
- **Paging.** One remote call per page in plans A and B. With the split plan, deep pages get expensive under offset paging. The contract should offer cursor paging.
- **Total counts.** The service gives the total. With the split plan the totals add. If the service only estimates, the UI must say so.
- **Facets.** Facets over Task properties come from the service. A facet across both sources is not offered.
- **The service is down.** A browse whose root type is remote fails with a typed "source unavailable" error, never an empty list. A native list that expands a remote relationship returns its own rows with the remote part marked unavailable. Retrying a read once is enough. A circuit breaker per registration stops a dead service from holding every request.
- **Latency.** Each page waits for the service. The native steps add two queries. Each source gets a deadline, and the whole request a budget. The numbers are not settled.
- **Load.** Every user search becomes a query on the service. The service must index what it declares filterable and sortable. Sequeless should not cache results across principals (section 8).

## 7. Freshness and consistency

- **Live reads are current when read.** There is no replica to lag. The mirrored design shows a Task change only after the outbox and the workflow have delivered it.
- **After an action.** An action on a Task becomes a call to the service. If the service commits before it answers, the next read shows the new state. In the mirrored design, the user may see the old state until replication catches up.
- **No snapshot across sources.** The Project names in step 4 are read after the Task page in step 3. A rename in between shows the new name beside a row that was matched on the old one. This is acceptable for display.
- **What Sequeless can no longer do on a remote type.** States and transitions, `ON_CHANGE` triggers, timers, rollups (`sq:derivedBy`, for example an open-Task count on Project) and knowledge deduction all read state that Sequeless holds. For a remote type they need the service to push events, or they are not available. This is the main cost of federation.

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
| D1 Sequeless changes | Client-supplied IDs are not needed. The stale flag is still needed. The webhook still needs an object ID and a version, now the service's ID and ETag. The reserved principal field matters more: it is also sent on queries. New: the federation layer, a remote `BrowsePort` and `ReadPort` adapter, and a `heldBy` annotation. |
| D2 Registration | Still pull-based. Sequeless also fetches the capability document. The merge must check every cross-source range, and must not prepare indexes for remote types (`IndexPreparationPort` prepares them per root class). |
| D3 Startup check | The fingerprint covers the capability document as well. On a mismatch, queries on the type are refused, instead of sync pausing. There is no backlog to replay. |
| D5 Object IDs | Not needed for storage. A remote object still needs a Sequeless-shaped ID if anything outside the service refers to it. The D5 calculation (a deterministic UUID from type and key) can supply it. |
| D6 Architecture, D7 Change capture | No outbox, no per-object workflow, no entity listeners. This is the largest saving. Optional: an event feed from the service so triggers can run (section 7). |
| D8 Deletes | Not applicable. |
| D9 Version, D10 Stale replay | No replication version. The version is the service's own, used only for optimistic checks on actions. |
| D11 Echo, D12 Ordering | Not applicable. |
| D13 Refused actions | Simpler. A transition on a remote type is a command to the service. A refusal is the outcome: there is no Sequeless state to undo. |
| D14 Outbound errors | Applies to actions only. Reads retry once at most, within the request budget. |
| D15 Scale | Nothing is copied. Scale becomes query load on the service. |
| D16 Modules | The starter gains a query endpoint and a capability document. The Temporal adapter is not needed for federated types. |

## 10. A rule for choosing

Apply per type. **Mirror** the type when any of these hold:

1. Sequeless runs behaviour on it: states, transitions, triggers, timers, rollups or knowledge deduction.
2. Objects stored in Sequeless refer to it and need the reference checked on write.
3. It is the filter side of a join and a filter on it can match more objects than the `is in` limit (1,000 today).
4. Users need it sorted or filtered by a property of a type held elsewhere.
5. It must be readable while its application is down.
6. It is small (thousands of rows, not millions) and joined often. Copying it is cheaper than calling for it.

**Federate** the type only when none of those hold, and the application owns its lifecycle. Typical cases are large or fast-changing types owned by another team, which Sequeless browses, shows and sends actions to.

In the test case, Projects stay native and Tasks can be federated, as long as no Sequeless behaviour runs on Tasks.

## Proposed decisions

- **F1.** Mirroring stays the default. Federation is an opt-in per type.
- **F2.** The wire filter is the filter library's JSON form, with canonical operator names, under a published JSON Schema.
- **F3.** The join runs in a federation layer above the browse port, generalised from the prototype's `PathResolver`. The browse port contract does not change.
- **F4.** v1 supports one hop, from a remote type to a native one, through a reference that holds a Sequeless ID. The other cases are deferred.
- **F5.** A join whose native side matches more than the limit is refused, not split.
- **F6.** A sort on a property of another source is refused.
- **F7.** An unavailable source gives a typed error, never an empty result.

## Unverified

- Whether the native browse can filter on `id is in [...]`. Step 4 of plan A assumes it. Not checked.
- Whether `filter-core` can be used from a Spring Boot 4 starter without conflicts. Its annotations show Jackson and Lombok. Its full dependency set was not checked.
- Whether the Jackson form of `FilterNode` round-trips every operator value without loss. The DSL round-trip is documented (`FilterSerializer`); the JSON round-trip was not checked.
- All statements about OpenAPI, OData, GraphQL federation, PostgreSQL FDW, Trino and Calcite in section 4 are external.
- Latency and load. Nothing is measured.

## Questions for a person

1. Must Sequeless behaviour (states, triggers, rollups) run on federated types? If yes, the service must push events, and most of the saving is lost.
2. Is the 1,000-object limit on a join acceptable to users, or must the split plan be built?
3. Who owns a cross-source relation when the key is a business key: the service, or the tenant administrator?
4. What latency budget is acceptable for a page that includes a remote call?
5. When the service is down, is "unavailable" acceptable to users, or must some types be readable offline (which means mirroring them)?
6. Should the contract be Sequeless's own, or follow OData's terms closely enough that existing OData services can register?
