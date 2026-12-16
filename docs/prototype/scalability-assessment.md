# sequeless-prototype: scalability assessment

This document assesses how the prototype design can scale up to a large enterprise and scale down to home use. The text follows Simplified Technical English (ASD-STE100) style. Each sentence has one idea. Technical terms keep one meaning each.

The assessment starts from [architecture-and-behaviour.md](architecture-and-behaviour.md) and [vocabulary-schema-behaviour-automation.md](vocabulary-schema-behaviour-automation.md). Each claim was then checked against the released code. The application, its tests and load tests were not run. All findings come from a static reading of the code.

## 1. Summary

- The hexagon is sound. The core does not import Jena, PostgreSQL, JEXL or Temporal types. ArchUnit rules and contract testkits keep the boundaries.
- The scale risks are not in the shape of the hexagon. They are in areas that the ports do not cover: the outbox relay, the automation default, tenancy, authorization and ontology activation across instances.
- The shipped configuration runs no automation. `application.yaml` sets no automation adapter. The relay then claims no outbox row, and the outbox grows.
- The relay has one queue for all tenants and one thread. Its claim transaction stays open during the recompute and the automation call.
- Each write of a related object recounts all related objects of its owner. A busy owner changes version often, so its editors get more 409 responses.
- One table holds the objects of all tenants. A new facet or sort field blocks writes to this table for all tenants while its index builds.
- The storage tables have a tenant column. The REST layer and the Jena port use one tenant only.
- Home use needs PostgreSQL and a JDK 25 JVM. Temporal is optional. The light `inprocess` adapter keeps timers in memory, so a restart loses them.

The following diagram shows where the risks are. Each label `Rn` refers to a row in the risk register in section 6.

```mermaid
flowchart LR
  C["Client"] --> REST["REST API<br/>R5 tenant pinned<br/>R6 no identity"]
  REST --> CORE["Core use cases<br/>R11 expressions unbounded"]
  CORE --> ONT["JenaOntologyPort<br/>R7 one state per instance"]
  CORE --> ST["Object store<br/>R8 hot owner objects"]
  CORE --> QR["Query side<br/>R9 counts, facets, index builds"]
  ST --> OB[("Outbox table<br/>R10 no retention")]
  OB --> RL["Outbox relay<br/>R2 one queue, one thread"]
  RL --> AP["AutomationPort<br/>R1 no default adapter<br/>R3 outage dead-letters rows"]
  AP --> WH["Webhook receiver<br/>R4 no idempotency key"]
  AP --> TM["Timers<br/>R12 in memory for inprocess"]
```

## 2. Scope and method

This document uses these terms:

- **Scale up**: many tenants, many instances, large tables, high write rates and strict access control.
- **Scale down**: one household, one small computer, one instance, few objects and no operator.
- **Instance**: one running `sequeless-app` process.
- **Claim transaction**: the database transaction in which the relay claims, dispatches and marks one outbox row.

The method had four steps:

1. Read the two architecture documents.
2. Find the versions that `sequeless-bom` 0.10.0 pins.
3. Read each module at its release tag. The local checkouts are on feature branches, so they were not used.
4. Read the prototype at `origin/main` (`4ac9c2e`).

| Repository | Version read |
|---|---|
| `sequeless-prototype` | `origin/main` at `4ac9c2e` |
| `sequeless-store` | `store-core-v0.2.0`, `store-postgres-jsonb-adapter-v0.4.0` |
| `sequeless-query` | `query-core-v0.3.0`, `query-postgres-jsonb-adapter-v0.5.0` |
| `sequeless-automation` | `automation-core-v0.1.2`, `automation-inprocess-adapter-v0.1.2`, `automation-temporal-adapter-v0.1.3`, `automation-spring-boot-autoconfig-v0.1.3` |
| `sequeless-ontology` | `ontology-jena-adapter-v0.7.0`, `ontology-postgres-adapter-v0.4.0` |
| `sequeless-expression` | `expression-api-v0.1.4`, `expression-jexl-adapter-v0.1.5` |

## 3. What the hexagon gives

- Each external concern is behind a port. A configuration property selects the adapter.
- `AutomationPort` has two adapters, `inprocess` and `temporal`. The prototype has end-to-end tests for both.
- Every other port family has one adapter that a property can select.
- The testkits also have in-memory adapters, for example `InMemoryObjectStorePort`. These adapters are for tests only. No property selects them.
- A deployment selects one adapter for each port. The selection applies to all tenants.

The hexagon makes a change of adapter possible. It does not make the change correct at scale. Only the automation port proves a swap in production code.

## 4. Corrections to the architecture document

The static reading found four differences from [architecture-and-behaviour.md](architecture-and-behaviour.md). This change corrects that document.

| Topic | Architecture document said | Code does |
|---|---|---|
| Automation default | `temporal` is the default adapter. | `application.yaml` sets no automation adapter. Neither adapter matches when the property is not set. No automation runs. |
| Automation adapters | Only Temporal was named. | An `inprocess` adapter also exists. |
| Outbox relay | The relay claims one row. | The relay claims one row at a time. It repeats the claim until the queue is empty or a dispatch fails. |
| Browse | The query port runs one query. | A browse runs a count query, a page query and one query for each facet, in one read-only transaction. |

The prototype's decision record DR-09 also names Temporal as the default. The comment in the prototype's `docker-compose.yml` states that `application.yaml` does not set it.

## 5. Risk areas

### 5.1 No automation in the shipped configuration (R1)

The code does this:

- Each automation auto-configuration matches only one value of `sequeless.automation.adapter`. Neither uses `matchIfMissing`.
- `application.yaml` does not set the property. It is the only configuration file. It has no profiles.
- With no `AutomationPort` bean, `OutboxRelay.pollOnce` returns before it claims a row.

Effect on scale up: an instance with a missing property runs no automation. Nothing reports the problem. The outbox grows.

Effect on scale down: a home installation as shipped has no timers, no actions and no webhooks.

Re-assess:

1. Decide the default adapter for each deployment size.
2. Make the application stop at start, or log a warning, when the ontology declares actions or timers and no adapter is set.

### 5.2 Outbox relay and the claim transaction (R2)

The code does this:

- One `@Scheduled` method polls with a fixed delay of 1000 ms. It is the only scheduled task in the prototype. The prototype does not set the scheduler pool size.
- The claim SQL is `... WHERE kind IN (...) AND processed_at IS NULL AND dead_lettered_at IS NULL ORDER BY occurred_at LIMIT 1 FOR UPDATE SKIP LOCKED`. It has no tenant predicate. All tenants share one queue.
- `PostgresOutboxPort.claimNext` runs the claim, the handler and the mark in one transaction. The `OutboxPort` contract requires this.
- The handler runs the derivation recompute and then `AutomationPort.ingest`.
- The recompute commits its changes in a new transaction (`REQUIRES_NEW`) on a second connection. The claim transaction stays open during that commit.
- The `inprocess` adapter runs actions and webhooks on the calling thread. It sets no HTTP timeout. It makes 3 attempts, 200 ms apart, for each status that is not 2xx.
- The `temporal` adapter sends a workflow start request inside the transaction. The webhook then runs as a Temporal activity, outside the relay.

```mermaid
sequenceDiagram
  participant R as Outbox relay
  participant DB as PostgreSQL
  participant D as Derivation recompute
  participant A as AutomationPort
  participant W as Webhook receiver
  rect rgb(255, 235, 235)
    Note over R,DB: Claim transaction on connection 1
    R->>DB: Claim oldest row of any tenant, FOR UPDATE SKIP LOCKED
    R->>D: Recompute derived values
    D->>DB: Commit owner changes in a new transaction on connection 2
    R->>A: Ingest the Store event
    A->>W: HTTP request with no timeout, inprocess only
    W-->>A: Response, or no response
    A-->>R: Return
    R->>DB: Mark the row processed and commit
  end
  R->>R: Repeat until the queue is empty or a dispatch fails
```

Effect on scale up:

- With `inprocess`, one webhook receiver that does not answer stops automation for all tenants. The relay also keeps one database connection and one row lock.
- One thread for each instance limits throughput. More instances help, because `SKIP LOCKED` lets each instance claim a different row. The rows then do not complete in strict order.
- One large tenant can fill the queue. The other tenants wait.
- During a recompute, the relay holds two database connections. Size the connection pool for this.

Effect on scale down: the same hang stops all home automation. A home user cannot see the cause.

Re-assess:

1. Move each external call out of the claim transaction. Claim the row with a lease or an in-flight status. Call the adapter with no open transaction. Mark the row in a second, short transaction.
2. Set a connect timeout and a request timeout on each HTTP client.
3. Add a bounded worker pool. Divide the queue by tenant, or claim rows fairly across tenants.

### 5.3 Failures and dead letters (R3)

The code does this:

- A failed dispatch rolls back the claim transaction. A second transaction counts the failure.
- After 3 failures, the relay dead-letters the row.
- The relay stops the tick at the first failure. The next tick claims the same row again.
- No code puts a dead-lettered row back in the queue.
- The Temporal adapter catches only `WorkflowExecutionAlreadyStarted`. A Temporal outage therefore counts as a failure of the row.

```mermaid
flowchart TD
  T["Relay tick"] --> C["Claim the oldest row"]
  C --> S["Send workflow start to Temporal"]
  S -->|"Temporal answers"| OK["Mark the row processed"]
  OK --> C
  S -->|"Temporal does not answer"| F["Roll back the claim<br/>count one failure"]
  F --> N{"Three failures?"}
  N -->|"No"| WT["Wait 1000 ms"]
  N -->|"Yes"| DL["Dead-letter the row<br/>no requeue"]
  DL --> WT
  WT --> T
```

Effect on scale up: during a Temporal outage, the oldest row fails once in each tick. With the default delay, the relay dead-letters approximately one row every 3 seconds. A long outage dead-letters many rows. These rows do not return without manual SQL.

Effect on scale down: a home instance that uses `temporal` loses automation in the same way when the Temporal server stops.

Re-assess:

1. Keep failures of the infrastructure apart from failures of a row. Do not count a failure when the adapter cannot reach its server. Use a circuit breaker.
2. Add an operation that puts dead-lettered rows back in the queue.
3. Show dead-lettered rows to the operator.

### 5.4 Delivery guarantees (R4)

The code does this:

- The Temporal adapter uses the outbox row ID as the workflow ID. The reuse policy is `REJECT_DUPLICATE`. A second ingest of the same row does nothing.
- The Temporal webhook activity has a start-to-close timeout of 30 s. It makes up to 5 attempts, with a backoff that starts at 1 s.
- Neither adapter sends an idempotency header. `ResolvedWebhookRequest` holds only the URL, the method and the body.
- The `inprocess` adapter keeps its sets of seen IDs in memory. A restart clears them. Its own documentation names a commit window in which a transition is lost.

Effect on scale up: a receiver can get the same webhook more than once. For example, an attempt can time out after the receiver accepted it. Without a key, the receiver cannot find the duplicate.

Effect on scale down: a restart of a home instance can repeat an action or lose it.

Re-assess:

1. Add an idempotency key to each webhook request. Make the key from the outbox row ID and the action index.
2. Write down the delivery guarantee of each adapter.

### 5.5 Tenancy (R5)

The code does this:

- The storage tables are tenant-aware. `sq_object`, `sq_ontology_document` and `sq_outbox` have a `tenant_id` column. A partial unique index allows one active ontology for each tenant.
- One table, `sq_object`, holds the objects of all tenants. Its primary key is `id` only. The table has no partitions.
- `Scope` carries the tenant into each port call.
- The REST layer pins `TenantId.DEFAULT` in 18 lines of code in 16 files. 12 of these files are controllers. It pins `Principal.ANONYMOUS` in the same way.
- `JenaOntologyPort` holds one state in one `volatile` field. `schema(TenantId)` ignores its argument.
- The outbox claim has no tenant predicate.

```mermaid
flowchart LR
  REST["REST controllers<br/>pin TenantId.DEFAULT"] --> SC["Scope<br/>tenant and principal"]
  SC --> ONT["JenaOntologyPort<br/>one state, tenant ignored"]
  SC --> DOC[("sq_ontology_document<br/>one active row per tenant")]
  SC --> OBJ[("sq_object<br/>all tenants in one table")]
  OBJ --> OB[("sq_outbox<br/>tenant_id column")]
  OB --> RL["Relay claim<br/>no tenant predicate"]
```

Effect on scale up:

- Multi-tenant operation needs changes in three places: the REST edge, the ontology port and the relay.
- Data residency needs a database for each tenant or each region. A deployment selects one adapter for each port. So the design needs a routing adapter or a new routing port.
- All tenants share the indexes, the locks and the size of `sq_object`. Section 5.9 shows the effect.

Effect on scale down: one tenant is the only path that the code runs today. This path fits home use.

Re-assess:

1. Get the tenant from the request at the edge, for example from a token.
2. Hold one ontology state for each tenant in the ontology port.
3. Decide where tenant routing goes: in each adapter, or in a new port.
4. Keep the default tenant free of extra cost for home use.

### 5.6 Authorization (R6)

The code does this:

- The default `AuthorizationPort` adapter is `permit-all`.
- The check is at the type level. Browse calls `decide(scope, BROWSE, typeIri)` before the query runs. A relationship filter also checks the type of its target.
- The `BrowsePort` contract takes no authorization scope. No method of `BrowsePort` or `ReadPort` takes an access predicate. The Postgres query adapter uses only the tenant of the scope.
- A caller can add a row condition to the `BrowseQuery` filter tree. The condition can use direct fields only. The contract refuses traversal paths, `like` and `AnyFilter` there. The prototype does not do this.
- The query side has an option, `rbacFiltersFacets`, that uses the principal for facets. The prototype does not set it.
- The prototype has no Spring Security dependency. The REST layer reads no `Authorization` header.
- The relay runs automated writes as the principal in the row payload, or as `system`. The principal has no roles.

```mermaid
flowchart TB
  subgraph NOW["Now"]
    A1["Browse request"] --> A2["Type-level check<br/>permit-all"]
    A2 --> A3["SQL query"]
    A3 --> A4["Page and facets"]
  end
  subgraph TARGET["Target"]
    B1["Browse request"] --> B2["AuthorizationPort<br/>returns an access predicate"]
    B2 --> B3["SQL query<br/>with the predicate"]
    B3 --> B4["Page and facets<br/>with correct counts"]
  end
```

Effect on scale up: enterprise access rules apply to rows and fields, not only to types. A filter after the query gives wrong page sizes and wrong facet counts. The counts can also show data that the user must not see.

Effect on scale down: `permit-all` fits one household.

Re-assess:

1. For a first step, let the core add the access predicate to the `BrowseQuery` filter tree. This works for direct fields.
2. Then let the query ports accept an access predicate as a separate argument. The predicate can then use traversal paths. The query adapter adds the predicate to the SQL of the count, the page and each facet.
3. Decide which principal automation uses, and what that principal can do.
4. Add authentication at the REST edge.

### 5.7 Ontology activation across instances (R7)

The code does this:

- `POST /api/ontology` parses, reasons, activates and prepares indexes in the HTTP request.
- The activation commits before index preparation starts. If index preparation fails, the new ontology stays active.
- The reasoner is `OWL2_DL_MEM_RULES_INF`. It runs in memory, over the types only.
- Each instance holds one ontology state. The state reloads at start and on `POST /api/types/reload` only. Nothing tells the other instances about a new version.

```mermaid
sequenceDiagram
  participant Op as Operator
  participant N1 as Instance 1
  participant DB as PostgreSQL
  participant N2 as Instance 2
  Op->>N1: POST /api/ontology with Turtle
  N1->>N1: Parse and reason
  N1->>DB: Activate version n+1 and commit
  N1->>DB: Prepare indexes
  N1-->>Op: 200
  Note over N2: Still holds version n
  N2->>DB: Validate and write with version n
  Op->>N2: POST /api/types/reload
  N2->>DB: Read active version n+1
```

Effect on scale up: the instances disagree after each activation. One instance can accept a write that the new ontology refuses. Each instance also holds the full reasoned model in memory.

Effect on scale down: one instance has no disagreement. The memory that the reasoner needs on small hardware is not known. Measure it.

Re-assess:

1. Tell each instance about a new version. Two options are PostgreSQL `LISTEN/NOTIFY` and a version check on each request.
2. Make activation and index preparation one unit, or record a failed preparation.
3. Move long index work out of the HTTP request.

### 5.8 Derived values and hot objects (R8)

The code does this:

- The relay recomputes derived values for each object change. The recompute runs before the automation ingest.
- The recompute is not incremental. One `GROUP BY` query aggregates all related objects of the owner again.
- This query filters `sq_object` on `(props -> via ->> 'ref')::uuid`. This assessment did not confirm that an index serves this lookup. Index preparation creates an expression index only for a facetable or sortable field.
- The recompute finds the owner from the current value of the `sq:via` relationship.
- When the value changes, the recompute writes the owner through `ObjectStorePort.commit`. The owner version increases by one. The write adds an `ObjectUpdated` row to the outbox.
- On a version conflict, the recompute tries again, up to 8 times. Then it fails, and the outbox counts one failure for the row.

The following diagram uses the `ex:openTaskCount` rollup from the reference ontology.

```mermaid
flowchart TD
  W["Client closes one Task<br/>of a Project with many Tasks"] --> OB[("Outbox row<br/>ObjectUpdated for the Task")]
  OB --> RC["Relay recompute<br/>GROUP BY over all Tasks of the Project"]
  RC --> CH{"Value changed?"}
  CH -->|"No"| END["No write"]
  CH -->|"Yes"| UP["Update the Project<br/>version n+1"]
  UP --> OB2[("New outbox row<br/>ObjectUpdated for the Project")]
  UP --> C409["A client that holds version n<br/>of the Project gets 409"]
```

Effect on scale up:

- The cost of each write grows with the number of related objects of the owner.
- A busy owner changes version often. Clients that edit the owner get more 409 responses.
- Each change of a derived value adds one more outbox row. A chain of rollups adds one row for each level.
- When conflicts continue, a row can fail three times. The relay then dead-letters it.

Effect on scale down: the risk is low. An owner has few related objects.

Re-assess:

1. Make `count` and `sum` incremental. Keep the full recount as a repair task.
2. Index the relationship that each rollup uses.
3. Keep derived values apart from the version that clients edit, so that a recompute does not cause a 409.
4. Load test an owner with many related objects.

### 5.9 Browse, facets and indexes (R9)

The code does this:

- A browse runs an exact `count(*)`, a page query with `LIMIT` and `OFFSET`, and one `GROUP BY` query for each facet. The queries run in one read-only `REPEATABLE READ` transaction.
- A facet count does not apply the filters on its own field. The user can then see the other values of that facet.
- Text search uses `search_vector @@ plainto_tsquery('simple', ?)`. A GIN index serves it.
- A GIN index on `props` (`jsonb_path_ops`) changes at each write. No pinned query uses it.
- Index preparation creates one B-tree expression index for each facetable or sortable root field. It uses `CREATE INDEX IF NOT EXISTS`. It does not use `CONCURRENTLY`.
- The index name contains the tenant. The index covers the full table. So each tenant gets its own identical copy of the index.
- Index preparation runs in the activation request. It shares one transaction with the search vector backfill. The backfill updates all objects of the tenant.

```mermaid
sequenceDiagram
  participant Op as Operator
  participant App as Instance
  participant T as sq_object table
  participant U as Other tenant
  Op->>App: Activate an ontology with a new facet
  App->>T: BEGIN, then CREATE INDEX on the full table
  U->>T: Write an object
  Note over U,T: The write waits for the lock
  App->>T: Backfill search_vector for the tenant
  App->>T: COMMIT
  T-->>U: The write completes
  App-->>Op: 200
```

Effect on scale up:

- An exact count and a deep `OFFSET` read all matching rows. The cost grows with the table.
- Each facet adds one more query over the matching rows.
- A new facet or sort field blocks writes to `sq_object` for all tenants. The block lasts for the index build and the backfill.
- Each tenant that activates a field adds one more index over the full table. Each write then updates all copies.
- The unused GIN index adds cost to each write.

Effect on scale down: the risk is low. Small tables make each query and each index build fast.

Re-assess:

1. Build indexes with `CREATE INDEX CONCURRENTLY`. Run the build outside the request and outside a transaction.
2. Name each index by field, not by tenant. Alternatively, add the tenant to the index predicate, or divide `sq_object` into partitions by tenant.
3. Offer keyset pages and an estimated count for large results.
4. Remove the GIN index on `props`, or use it in a query.
5. For large tenants, keep facet counts in a read model.

### 5.10 Run history and outbox growth (R10)

The code does this:

- The run history query joins `sq_outbox` and `sq_automation_failure` with `UNION ALL`. It filters on fields inside the JSON payload.
- It pages with `LIMIT` and `OFFSET`. A second query counts the full union.
- The outbox has an index on `tenant_id` and a partial index for the claim. It has no index on the run filter fields.
- A comment in the store adapter says that each query scans the rows of the tenant, and that this is acceptable at the expected size.
- No code deletes, archives or partitions processed outbox rows. The run history reads these rows, so they are also the audit record of runs.

Effect on scale up: the run views read all outbox rows of a tenant. The cost grows with the history. The outbox grows with no limit.

Effect on scale down: the outbox also grows with no limit. With no automation adapter (R1), no row is ever processed.

Re-assess:

1. Keep runs in their own table, with indexes on the run filter fields.
2. Then add a retention period or an archive for processed outbox rows.

### 5.11 Expressions (R11)

The code does this:

- The JEXL engine is strict. A permission list blocks classes such as `Runtime`, `System`, `ProcessBuilder`, `Thread`, `Class` and `ClassLoader`.
- The adapter sets no evaluation time limit. It sets no `JexlFeatures` limits.
- The adapter sets no cache. It parses the source again at each evaluation.
- The evaluation runs on the thread of the caller. For a transition, this is the HTTP request thread.
- The prototype refuses expression source longer than 2000 characters.

Effect on scale up: one slow guard holds one request thread. Each tenant author can add load to threads that all tenants share. The parse at each evaluation adds CPU cost.

Effect on scale down: the risk is low.

Re-assess:

1. Add a cache of parsed expressions.
2. Limit loops in the Dialect, or add an evaluation time limit.

### 5.12 Deployment footprint (R12, R13)

The prototype needs these parts:

- JDK 25 and Spring Boot 4.1.1.
- PostgreSQL 18. The store, query and outbox adapters work only with PostgreSQL.
- Apache Jena and its reasoner, in the same JVM.
- Temporal, only when `sequeless.automation.adapter` is `temporal`. The compose file runs a Temporal development server that keeps its data in a SQLite file.

The repository has no Dockerfile. It sets no heap size and no connection pool size.

```mermaid
flowchart TB
  subgraph HOME["Home: smallest set that runs automation"]
    H1["sequeless-app<br/>JDK 25, Jena in the JVM"] --> H2[("PostgreSQL 18")]
    H1 --> H3["inprocess automation<br/>timers in memory"]
  end
  subgraph ENT["Enterprise: target"]
    E1["sequeless-app<br/>many instances"] --> E2[("PostgreSQL<br/>tenant routing")]
    E1 --> E3["Temporal cluster<br/>with its own persistence"]
    E1 --> E4["Identity provider"]
  end
```

Effect on scale down:

- PostgreSQL is necessary. A home user must run a database server.
- The light automation choice is `inprocess`. It keeps timers in memory. A restart loses each pending timer, for example a 72-hour timer.
- The memory that the JVM needs is not known.

Effect on scale up:

- Each instance needs a heap size and a connection pool size.
- Production Temporal needs its own persistence. The compose development server is not for production.

Re-assess:

1. Make a light automation adapter that keeps timers in a PostgreSQL table. The relay can poll the table. This removes Temporal from home use and keeps timers after a restart.
2. Write down heap and pool settings for a small and a large deployment.

### 5.13 Other findings

These findings are not about scale. They came from the same reading.

- The recompute updates only the current owner. The `ObjectUpdated` payload does not hold the old value of the relationship. When a related object moves from owner A to owner B, the derived value on owner A stays old. This assessment found no test for this case.
- The Temporal timer workflow ID is `objectId|state|transition`. The reuse policy is `REJECT_DUPLICATE`. An object that enters the same timed state a second time can get no new timer while the old workflow is in retention. The `inprocess` adapter arms the timer again. Write a test for this case.
- Nothing cancels a Temporal timer when an object leaves the state. The timer fires, and the evaluator discards it because the state changed. Many stale timers add load to Temporal.

## 6. Risk register

| ID | Risk | Effect on scale up | Effect on scale down | Priority |
|---|---|---|---|---|
| R1 | No automation adapter in the shipped configuration | Automation stops with no report | No timers, actions or webhooks | High |
| R2 | One queue, one thread, external calls in the claim transaction | All tenants stop on one bad receiver | All home automation stops | High |
| R3 | An outage dead-letters rows, with no requeue | Actions are lost | Actions are lost with `temporal` | High |
| R4 | No webhook idempotency key | Receivers get duplicates | Duplicates after a restart | Medium |
| R5 | Tenant pinned at the edges | Blocks multi-tenancy | None | High for scale up |
| R6 | Type-level authorization only | Blocks enterprise access control | None | High for scale up |
| R7 | Ontology state differs across instances | Writes against an old ontology | None | Medium |
| R8 | Full recount of derived values on each write | Write cost grows with related objects. More 409 responses on the owner. | Low | Medium |
| R9 | Exact counts, facet queries and blocking index builds | Slow browse. Index builds block writes for all tenants. One index copy for each tenant. | Low | High for scale up |
| R10 | Run history scans the outbox. No outbox retention. | Slow run views. The outbox grows with no limit. | The outbox grows with no limit | Medium |
| R11 | Expressions with no limit and no cache | CPU and thread load | Low | Medium |
| R12 | `inprocess` timers in memory | Not used at this scale | Timers lost on restart | High for scale down |
| R13 | PostgreSQL and JDK 25 necessary | No effect | Larger footprint | Low |

## 7. Recommended order

1. R1 and R12. Decide the automation default. Make a light adapter with durable timers.
2. R2 and R3. Move external calls out of the claim transaction. Add HTTP timeouts. Keep outages apart from row failures. Add a requeue operation.
3. R5 and R6. Put the tenant and the access predicate into the port signatures before more adapters exist.
4. R9. Build indexes concurrently and outside the request. Stop the copy of each index for each tenant.
5. R7. Tell each instance about a new ontology version.
6. R8, R10 and R11. Run a load test with a synthetic tenant. Use an owner object with many related objects, a large browse and a long run history.

## 8. Limits

- The application, its tests and load tests were not run.
- The default pool size of the Spring Boot scheduler comes from Spring Boot, not from this repository.
- The JDK `HttpClient` has no response timeout when none is set. The connect time is then limited only by the operating system.
- The dead-letter rate in section 5.3 comes from the default settings. The real rate also depends on the time of each tick.

## Sources

- `sequeless-prototype` (`origin/main`, `4ac9c2e`): `sequeless-app/src/main/resources/application.yaml`, `docker-compose.yml`, `pom.xml`, `docs/architecture/02-decision-records.md`, `sequeless-app/src/main/java/org/sequeless/app/automation/OutboxRelay.java`, `app/config/CoreConfiguration.java`, `app/config/RequiresNewCommitObjectStore.java`, `app/query/DefaultObjectQueryService.java`, `app/query/ReleasedBrowsePortAdapter.java`, `app/config/IndexPreparingOntologyAdministration.java`, `app/config/IndexPreparation.java`, `app/rest/TypesController.java`, `app/rest/OntologyController.java`, `app/rest/ApiExceptionAdvice.java`, `app/expression/ExpressionChecker.java`, `adapter/ontology/jena/JenaOntologyAutoConfiguration.java`
- `sequeless-store` (`store-core-v0.2.0`): `OutboxPort.java`, `DefaultDerivationRecomputer.java`, `DefaultBusinessObjectService.java`
- `sequeless-store` (`store-postgres-jsonb-adapter-v0.4.0`): `PostgresOutboxPort.java`, `PostgresObjectStore.java`, `PostgresQueryStore.java`, `PostgresAutomationHistory.java`, `db/migration/sequeless/postgres/V1__objects_ontology_outbox.sql`, `V6__search_vector_command.sql`, `V10__outbox_dead_letter_index.sql`
- `sequeless-query` (`query-core-v0.3.0`, `query-postgres-jsonb-adapter-v0.5.0`): `BrowsePort.java`, `PostgresBrowsePort.java`, `BrowseSql.java`, `PostgresIndexPreparation.java`, `FieldExpressions.java`
- `sequeless-automation` (`automation-spring-boot-autoconfig-v0.1.3`, `automation-inprocess-adapter-v0.1.2`, `automation-temporal-adapter-v0.1.3`, `automation-core-v0.1.2`): `InProcessAutomationAutoConfiguration.java`, `TemporalAutomationAutoConfiguration.java`, `InProcessAutomationPort.java`, `InProcessAutomationProperties.java`, `InProcessTimerScheduler.java`, `TemporalAutomationPort.java`, `TimerWorkflowImpl.java`, `ActionActivitiesImpl.java`, `DefaultTriggerEvaluator.java`
- `sequeless-ontology` (`ontology-jena-adapter-v0.7.0`, `ontology-postgres-adapter-v0.4.0`): `JenaOntologyPort.java`, `ReasonerSetting.java`, `PostgresOntologyDocumentStore.java`
- `sequeless-expression` (`expression-jexl-adapter-v0.1.5`): `JexlExpressionPort.java`
- `sequeless-build` (`sequeless-bom-v0.10.0`): `sequeless-bom/pom.xml`
