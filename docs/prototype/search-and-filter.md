# Sequeless: how Browse finds and filters objects

Status date: 2026-12-12.
The backend text describes the sequeless-prototype repository, commit 4ac9c2e (origin main).
The browse pages for the prototype are in the sequeless-prototype repository, branch prototype/ux-variants, commit 778f34b.
The text is written from code reading. No test was run. No application was started.
Some storage facts come from compiled released libraries. The versions are in sequeless-bom 0.6.0. The source of those versions is not in this repository.

## 1. Terms

Use the terms of the project glossary.

- **Browse**: a request for the objects of one type. The answer has rows, a total count, facets and one page.
- **Text search**: a match on the words of the searchable properties. The request parameter is `q`.
- **Filter clause**: one condition on one property. The request sends it as `filter[property][operator]`.
- **Operator**: the part of a filter clause that states the test. For example, `eq` means equal.
- **Facet**: the count of each value of one property. The counts are for the objects that match a Browse.
- **Facet bucket**: one value of a facet, with its count.
- **Property**: one named field of an object type.
- **Object row**: one row of the table `sq_object`. Each object is one row.
- **Materialised value**: a derived value that the system stores in the object row.
- **Port**: a Java interface that the core calls.
- **Adapter**: a class that implements a port with one technology.

## 2. Summary

- One request does one Browse. The endpoint is `GET /api/objects/{type}`.
- The answer has the rows, the total count, the page numbers and the facet counts.
- One PostgreSQL table holds the objects of all types.
- The browser address holds the state of the browse page.
- The backend checks every filter clause before it runs a query.

## 3. The request

| Parameter | Meaning | Rule |
|---|---|---|
| `page` | The page number | It starts at 0. The default is 0. |
| `size` | The number of rows on a page | The default is 20. The maximum is 200. |
| `q` | Text search | A blank value is ignored. |
| `sort` | The sort keys | A comma list. A `-` before a key gives descending order. |
| `facets` | The properties to count | A comma list. |
| `filter[property][operator]` | One filter clause | You can repeat the parameter. All clauses must match. |

An example request:

```
GET /api/objects/Task?page=0&size=20&q=cat&sort=-priority&facets=status,assignedTo&filter[status][eq]=Open
```

The answer has this shape:

```json
{
  "items": [],
  "page": 0,
  "size": 20,
  "totalItems": 48,
  "totalPages": 3,
  "facets": {
    "status": [ { "value": "Open", "count": 12 } ]
  }
}
```

The keys of `facets` are the short names of the properties.

## 4. The user interface

The production browse page is `SqObjectBrowse`. It is in `sequeless-ui/projects/objects/src/lib/browse/object-browse.ts`.

On branch prototype/ux-variants, the route `/objects/:type` loads a prototype host.
Without a `variant` parameter, the host shows the production page.
The values `?variant=A`, `?variant=B` and `?variant=C` show three prototype layouts.

```mermaid
flowchart TD
  A["User acts: facet click, chip removal, sort, page or search submit"] --> B["BrowseQueryStateService.update"]
  B --> C["router.navigate with new query parameters"]
  C --> D["queryParamMap emits a new value"]
  D --> E["State signal changes"]
  E --> F["Effect calls load"]
  F --> G["ObjectsClient.browse sends GET /api/objects/{type}"]
  G --> H["Rows, total and facets are set"]
  H --> A
```

Rules of the production page:

- A change to the filters, the sort or `q` sets the page to 0.
- The page sends the facet names with each request. It does not store them in the address.
- Text search starts only when the user submits the form. The page does not wait for typing to stop.
- The page does not cancel an older request. A late answer can replace newer rows.
- The page has no loading indicator. It has no empty-state message.
- After an error, the old rows stay under the error banner.

The type definition controls what the user can do.

| Element | Source in the type definition |
|---|---|
| Columns | The properties that are not hidden, in the `order` sequence |
| Sort on a column | The maximum cardinality is 1. The property is not a derived property that is not materialised. |
| Facet panel | The same condition as sort, and the property has the `facet` flag |
| Operators in the add-filter form | The datatype of the property. See section 6. |

## 5. The backend path

```mermaid
sequenceDiagram
  participant C as ObjectsController
  participant S as DefaultObjectQueryService
  participant A as ReleasedBrowsePortAdapter
  participant Q as QueryService released
  participant P as PostgresBrowsePort
  participant D as PostgreSQL
  C->>S: browse with raw strings
  S->>S: read schema, resolve type and authorize BROWSE
  S->>S: validate every filter, sort and facet
  alt violations found
    S-->>C: InvalidQueryException, HTTP 400
  else all valid
    S->>A: BrowsePort.browse
    A->>A: map clauses to FieldFilter and AndFilter
    A->>Q: browse
    Q->>Q: check filterable, sortable and facetable
    Q->>P: browse
    P->>D: count, page and one query for each facet
    D-->>P: rows and buckets
    P-->>A: result
    A->>A: replace reference ids with labels
    A-->>S: QueryResult
    S->>S: apply materialised values to the page rows
    S-->>C: items, total and facets
  end
```

The service refuses a request in these cases:

1. The property name is unknown.
2. The property can have more than one value.
3. The property is derived and not materialised.
4. The operator does not apply to the datatype.
5. A facet names a property that has no `facet` flag.

The service collects all violations before it returns. The user interface shows each violation on its filter chip.

If the requested type is abstract, the service replaces it with the set of its concrete subtypes.

The main classes are:

- `sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java`: the endpoint.
- `sequeless-app/src/main/java/org/sequeless/app/query/DefaultObjectQueryService.java`: the checks.
- `sequeless-app/src/main/java/org/sequeless/app/query/ReleasedBrowsePortAdapter.java`: the adapter to the released query service.
- `sequeless-app/src/main/java/org/sequeless/spi/query/BrowsePort.java`: the port.

## 6. Filter clauses and operators

A filter clause has three parts: the property, the operator and the value.
The request form is `filter[property][operator]=value`.

| Operator | Datatypes | SQL that the adapter writes |
|---|---|---|
| `eq` | All single-value properties | `= ?` |
| `ne` | All single-value properties | `IS DISTINCT FROM ?` |
| `in` | All single-value properties | `IN (?, ...)` |
| `lt`, `lte`, `gt`, `gte` | Integer, long, decimal, double, date and date-time | `<`, `<=`, `>`, `>=` |
| `contains` | String only | `ILIKE '%value%'` |
| `startswith` | String only | `ILIKE 'value%'` |
| `isnull` | All single-value properties | `IS NULL`. Any value is ignored. |
| `notnull` | All single-value properties | `IS NOT NULL`. Any value is ignored. |

Rules of the request form:

- All clauses must match. The backend joins the clauses with AND.
- A repeated key with the same operator is a second clause. For example, two `eq` values on one property must both match. The result is usually empty.
- To match any of several values, use one `in` clause. Separate the values with commas.
- The value of an `in` clause cannot contain a comma.
- The request form has no OR between clauses.
- A key that does not match the form, such as `filter[title]=x` without an operator, is skipped. No error is returned.

```mermaid
flowchart LR
  A["filter[dueDate][gte]=2026-02-01"] --> B["Clause: property, operator and raw text value"]
  B --> C["Criterion: property IRI, GTE and typed date value"]
  C --> D["FieldFilter: path, is greater than or equal to, JSON value"]
  D --> E["SQL: (props -> iri ->> date)::date >= ?"]
```

## 7. Storage

Each object is one object row. The column `props` holds the values as JSONB.
The adapter reads each property with a typed expression. For example, an integer property uses `->> 'integer'` and a cast to bigint.

Each query starts with the same base condition:

```sql
tenant_id = ? AND type_iri IN (...) AND deleted_at IS NULL
```

The adapter runs the queries in one read-only transaction. The isolation level is REPEATABLE READ. The count and the page therefore use the same snapshot.

1. A count of the matching rows gives the total.
2. A select with `ORDER BY`, `LIMIT` and `OFFSET` gives the page.
3. One `GROUP BY` query for each requested facet gives the buckets.

The offset is the page number multiplied by the page size.

## 8. Sort order

```mermaid
flowchart TD
  A{"Are sort keys present?"} -->|Yes| B["Use the sort keys, then id. Nulls are last for ascending and first for descending."]
  A -->|No| C{"Is q present?"}
  C -->|Yes| D["Use ts_rank descending, then created_at, then id"]
  C -->|No| E["Use created_at, then id"]
```

A text sort uses the collation C. Ids compare as unsigned bytes.

## 9. Facet counts

A facet counts the values of one property. The count rule is:

- The count obeys all filter clauses and `q`.
- The count ignores the filter clauses on the same property.

This rule lets the user see the other values that remain possible.

```mermaid
flowchart LR
  F["Active clauses: status = Open and priority >= 3"]
  F --> R["Rows and total: status and priority"]
  F --> S["Facet for status: priority only"]
  F --> T["Facet for assignedTo: status and priority"]
```

Rules of the facet buckets:

- Buckets are sorted by count, largest first. Equal counts are sorted by value.
- A null value gets no bucket.
- A reference to an object that is deleted or absent is not counted.
- There is no limit on the number of buckets.

For a reference property, the bucket value is the display label of the target object.
The host adapter reads each target object once for each distinct target among all matching rows, not only the rows on the page.

## 10. Text search

```mermaid
flowchart TD
  subgraph Write["When an object row is written"]
    W1["INSERT or UPDATE on sq_object"] --> W2["Trigger reads the searchable text properties"]
    W2 --> W3["to_tsvector with the simple configuration fills search_vector"]
  end
  subgraph Read["When q is present"]
    R1["q has the value cat food"] --> R2["search_vector matches plainto_tsquery of cat food"]
    R2 --> R3["A row matches when it contains all the words"]
  end
  W3 -. "GIN index" .-> R2
```

Rules of text search:

- Only the properties with the `searchable` flag are indexed. In the reference ontology these are `title` and `description`.
- Numeric and date properties are not part of the text.
- The configuration is `simple`. It does no stemming. A search for `cat` does not find `cats`.
- All searchable properties have the same weight.
- The trigger runs in the same transaction as the write. A new object can be found at once.

## 11. Indexes

When an ontology is prepared, the adapter creates one expression index for each single-value property of a supported type.
Date and date-time properties do not get an index.
The index is created with a plain `CREATE INDEX` inside the preparation transaction. A plain index build blocks writes to the table while it runs.

The `indexed` flag from the ontology is not read by any released class.
The only readers in this repository are the metadata responses of the type endpoints.

## 12. Limits

- The controller limits `size` to 200. The default is 20.
- A `size` of 0 or less, or a negative `page`, is not handled by the controller. See section 13.
- The page number has no upper limit. A deep page costs more, because the offset grows.
- The number of filter clauses, sort keys and facets has no limit.
- No statement timeout is set in the code of this repository.
- All user values are bound parameters. The request text is never put into the SQL.
- The property name must match a known field. The operators and sort directions come from fixed lists.

## 13. Known gaps

These gaps come from code reading. No one has reproduced them.

| # | Gap | Where to look |
|---|---|---|
| 1 | The production facet panel sends each selected value as a separate `eq` clause. The clauses are joined with AND. Two selected values therefore probably give an empty result. Prototype variant B sends one `in` clause, which gives the correct result. | `sequeless-ui/projects/objects/src/lib/browse/filter-panel.ts`, `ObjectsController.java` |
| 2 | A reference facet bucket contains the display label. The production panel sends that label as the `eq` value. The backend expects the object id. | `filter-panel.ts`, `ReferenceFacetLabels.java` |
| 3 | A `size` of 0 or a negative `page` raises `IllegalArgumentException`. No handler covers it, so the response is probably HTTP 500. | `ObjectsController.java` |
| 4 | An `in` value that contains a comma cannot be sent. The request and the service both split on commas. | `DefaultObjectQueryService.java` |
| 5 | The production page can show an older answer after a newer one. It has no loading state and no empty state. | `object-browse.ts` |
| 6 | The add-filter form lets the user choose a multi-valued property. The backend then returns HTTP 400. The prototype variant B checks the capability before the choice. | `filter-panel.ts` |
| 7 | A materialised value is removed by a property write until the next recompute. With the shipped configuration, no recompute path was found in the code. | `BusinessObjectStoreCommandPort.java`, `OutboxRelay.java` |
| 8 | The route test for `:type` expects the production page. On the prototype branch the route loads the prototype host, so this test probably fails. | `objects.routes.spec.ts` |
| 9 | The document `docs/architecture/query-port.md` in sequeless-prototype is out of date. It names an old class, a SQL self-join for reference labels and index creation from the `indexed` flag. The code does none of these. | `docs/architecture/query-port.md` |

## 14. Sources

Backend, sequeless-prototype repository, commit 4ac9c2e. Paths are relative to that repository:

- `sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java`
- `sequeless-app/src/main/java/org/sequeless/app/query/DefaultObjectQueryService.java`
- `sequeless-app/src/main/java/org/sequeless/app/query/CriterionMapper.java`
- `sequeless-app/src/main/java/org/sequeless/app/query/ReleasedBrowsePortAdapter.java`
- `sequeless-app/src/main/java/org/sequeless/app/query/ReferenceFacetLabels.java`
- `sequeless-app/src/main/java/org/sequeless/spi/query/BrowsePort.java`
- `sequeless-app/src/main/java/org/sequeless/spi/query/Query.java`

Frontend, sequeless-prototype repository, branch prototype/ux-variants, commit 778f34b. Paths are relative to that repository:

- `sequeless-ui/projects/objects/src/lib/browse/object-browse.ts`
- `sequeless-ui/projects/objects/src/lib/browse/browse-query-state.service.ts`
- `sequeless-ui/projects/objects/src/lib/browse/filter-panel.ts`
- `sequeless-ui/projects/objects/src/lib/browse/prototype/object-browse-prototype.ts`
- `sequeless-ui/projects/core-api/src/lib/query/browse-query.ts`
- `sequeless-ui/projects/core-api/src/lib/clients/objects-client.ts`

Released libraries: query-core 0.2.2, query-postgres-jsonb-adapter 0.2.2, filter-core 0.1.6 and store-core 0.1.0, as pinned by sequeless-bom 0.6.0.
