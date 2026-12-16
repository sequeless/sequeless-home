# sequeless-prototype: how the application is assembled

This document follows the ASD-STE100 writing rules as closely as the author could. It is not a checked STE document.

The source is the `main` branch of `sequeless-prototype` at commit `835442dd`. The prototype is one Spring Boot module, `sequeless-app`. Its core use cases come from released Sequeless artifacts. For those, the code was read from a checkout of `sequeless-store`. The released versions can differ from that checkout. The application was not started and the tests were not run.

## 1. Terms

| Term | Meaning in this document |
|---|---|
| Port | An interface. The core calls it (outbound) or is called through it (inbound). |
| Adapter | An implementation of a port that uses one technology. |
| Use case | A class that does one business operation. It holds no technology code. |
| Bean | An object that Spring creates and connects. |
| Store | The place where objects are kept. Only Store Commands change it. |
| Store Command | A request to add, edit or delete an object, or to fire a transition. |
| Outbox | Rows written in the same transaction as an object change. A relay reads them later. |
| Relay | The `OutboxRelay` class. It reads outbox rows on a timer. |

## 2. Layers and relationships

The prototype has one Maven module, `sequeless-app`. It is a Spring Boot application. The REST layer calls use cases. The use cases call ports. Adapters implement the ports.

**Figure 1. Layers, use cases, ports and adapters.** Solid arrows are calls. Dotted arrows are "implemented by".

```mermaid
flowchart LR
  client["API client or SPA"] -->|"HTTP /api"| rest["REST controllers<br/>app.rest"]

  subgraph uc["Use cases"]
    oqs["ObjectQueryService<br/>app.query"]
    meta["MetaModelService<br/>app.admin"]
    bos["BusinessObjectService<br/>released store-core"]
    ts["TransitionService<br/>released store-core"]
    dp["DerivationPlanner<br/>wired in CoreConfiguration"]
    dr["DerivationRecomputer<br/>wired in CoreConfiguration"]
    relay["OutboxRelay<br/>app.automation, timer"]
  end

  subgraph ports["Ports"]
    schema["SchemaSource, BehaviourSource,<br/>AutomationSource, OntologyAdministration"]
    authz["AuthorizationPort"]
    validation["ValidationPort"]
    store["ObjectStorePort"]
    qport["QueryPort"]
    outbox["OutboxPort"]
    readp["BrowsePort, ReadPort"]
    expr["ExpressionPort"]
    autop["AutomationPort<br/>optional"]
  end

  subgraph adapters["Adapters"]
    jena["JenaOntologyPort"]
    shacl["ShaclValidationPort"]
    permit["PermitAllAuthorizationPort"]
    pg["PostgresObjectStore<br/>PostgresQueryStore<br/>PostgresOutboxPort"]
    qsvc["Released QueryService<br/>Postgres JSONB"]
    jexl["JEXL expression adapter"]
    temporal["inprocess or temporal<br/>automation adapter"]
  end

  rest --> oqs & meta & bos & ts
  oqs --> schema & authz & readp & dp
  meta --> schema & authz
  bos --> schema & authz & validation & store
  ts --> schema & authz & store & expr
  dp --> qport
  dr --> store
  relay --> outbox & dr & autop

  schema -.->|"implemented by"| jena
  validation -.->|"implemented by"| shacl
  authz -.->|"implemented by"| permit
  store -.->|"implemented by"| pg
  qport -.->|"implemented by"| pg
  outbox -.->|"implemented by"| pg
  readp -.->|"implemented by"| qsvc
  expr -.->|"implemented by"| jexl
  autop -.->|"implemented by"| temporal

  jena --> ttl[("classpath:ontology/reference.ttl")]
  pg --> db[("PostgreSQL 18")]
```

## 3. Adapter selection by configuration

`application.yaml` sets a property for each port slot. Each adapter configuration class is guarded by `@ConditionalOnProperty` on the matching property. The local adapter configuration classes are listed in `AutoConfiguration.imports`.

**Table 1. Properties and the beans they create**

| Property | Accepted value | Beans created | Where it comes from |
|---|---|---|---|
| `sequeless.authz.adapter` | `permit-all` | `AuthorizationPort` | Local, `adapter/authz/permitall` |
| `sequeless.ontology.adapter` | `jena` | `JenaOntologyPort`, which implements four ports | Local config, released Jena class |
| `sequeless.validation.adapter` | `shacl` | `ValidationPort` (needs the Jena adapter) | Local, `adapter/ontology/jena` |
| `sequeless.persistence.adapter` | `postgres` | DataSource, `ObjectStorePort`, `QueryPort`, `OutboxPort`, `AutomationFailureRecorder` | Local, `store/postgres` |
| `sequeless.query.adapter` | `postgres` (default) | `QueryPort` | Local, `store/postgres` |
| `sequeless.outbox.adapter` | `postgres` (default) | `OutboxPort` | Local, `store/postgres` |
| (none; always on) | n/a | `BrowsePort`, `ReadPort`, `IndexPreparationPort` | Local `ReleasedQueryConfiguration`, wraps released `QueryService` |
| `sequeless.expression.adapter` | `jexl` | `ExpressionPort` | Released starter; set in `application.yaml` |
| `sequeless.automation.adapter` | `inprocess`, `temporal`, or unset | `AutomationPort`; unset means none | Released starters; not set in `application.yaml` |

## 4. Use case wiring

`CoreConfiguration` builds each use case from ports. Each port parameter is wrapped in `@Lazy`. This breaks construction cycles and defers port lookup.

**Table 2. Use case wiring**

| Use case | Ports it receives |
|---|---|
| `WhoAmI` | `AuthorizationPort` |
| `MetaModelService` | `SchemaSource`, `BehaviourSource`, `OntologyAdministration`, `IndexPreparation`, `AuthorizationPort` |
| `DerivationPlanner` | `QueryPort` |
| `BusinessObjectService` | `SchemaSource`, `BehaviourSource`, `ObjectStorePort`, `ValidationPort`, `AuthorizationPort`, `Clock` |
| `ObjectQueryService` | `SchemaSource`, `BehaviourSource`, `AuthorizationPort`, `ReadPort`, `BrowsePort`, `DerivationPlanner`, `FilterValueSource` |
| `TransitionService` | `SchemaSource`, `BehaviourSource`, `AutomationSource`, `ObjectStorePort`, `AuthorizationPort`, `ExpressionPort`, `Clock` |
| `DerivationRecomputer` | `SchemaSource`, `BehaviourSource`, `ObjectStorePort`, `DerivationPlanner`, DataSource |
| `OutboxRelay` | `OutboxPort`, `DerivationRecomputer`, `AutomationPort` (looked up on each poll) |

## 5. Startup sequence

**Figure 2. Startup.** Spring Boot runs the `ApplicationRunner` after the context refreshes.

```mermaid
sequenceDiagram
  autonumber
  participant Boot as Spring Boot
  participant AC as Auto-configurations
  participant Ctx as Bean factory
  participant PR as PortRegistry
  participant OSV as OntologyStartupValidator
  participant Jena as Schema and Behaviour sources
  participant IP as IndexPreparation

  Boot->>AC: Evaluate the four local imports and released starters
  AC->>Ctx: Register beans whose sequeless.*.adapter property matches
  Ctx->>Ctx: Create singletons, @Lazy proxies defer port lookup
  Ctx->>PR: afterSingletonsInstantiated()
  PR->>PR: Check four slots: property set, adapter known, SPI version, one bean
  alt A slot fails
    PR-->>Boot: PortBindingException, startup stops
  end
  Boot->>OSV: run() as ApplicationRunner
  OSV->>Jena: schema(default tenant)
  Jena-->>OSV: Schema, an inconsistent ontology stops startup
  OSV->>IP: prepare(tenant, ontologyVersion)
  Note over Ctx: @EnableScheduling starts the OutboxRelay timer
```

## 6. Write sequence: add an object

Edit and delete calls use the same use case as add. Transition calls use `TransitionService`.

**Figure 3. Write path: `POST /api/objects/{type}`.** The object row and its outbox row commit in one transaction.

```mermaid
sequenceDiagram
  autonumber
  actor C as Client
  participant R as ObjectsController
  participant BOS as BusinessObjectService
  participant S as SchemaSource and BehaviourSource
  participant A as AuthorizationPort
  participant V as ValidationPort (SHACL)
  participant O as ObjectStorePort (Postgres)
  participant DB as PostgreSQL
  participant M as MetaModelService

  C->>R: POST /api/objects/{type} with properties
  R->>BOS: add(scope, type, properties)
  BOS->>S: schema(), behaviour()
  BOS->>A: authorize(ADD, type)
  BOS->>BOS: coerce values, structural checks (may read the store)
  BOS->>V: validate(schema, candidate)
  BOS->>O: commit(scope, Create + outbox row KIND_OBJECT_CREATED)
  O->>DB: One transaction: insert object, insert outbox row
  DB-->>O: Commit
  O-->>BOS: CommitResult
  BOS-->>R: BusinessObject
  R->>M: describeType(scope, type)
  R-->>C: Response body
```

If a check fails, the core throws `ValidationException`. No row is written.

## 7. Read sequence: browse and read

**Figure 4. Read path: browse and read.** Authorization runs before the query adapter is called. A denied request never reaches the query adapter.

```mermaid
sequenceDiagram
  autonumber
  actor C as Client
  participant R as ObjectsController
  participant Q as DefaultObjectQueryService
  participant S as SchemaSource and BehaviourSource
  participant A as AuthorizationPort
  participant B as BrowsePort or ReadPort
  participant D as DerivationPlanner

  C->>R: GET request
  R->>Q: browse(scope, type, query) or read(scope, type, id)
  Q->>S: schema(), behaviour()
  Q->>Q: Resolve type, parse filter, build criteria, sorts, facets
  Q->>A: authorize(BROWSE or READ, type), then each path target
  Q->>B: browse(scope, schema, query) or read(scope, id)
  B-->>Q: Stored rows, total, facets
  Q->>D: apply(scope, schema, behaviour, type, rows)
  D-->>Q: Rows with derived values
  Q-->>R: QueryResult or ObjectView
  R-->>C: JSON (JSON-LD when enabled)
```

## 8. Asynchronous sequence: outbox relay

**Figure 5. Outbox relay: `OutboxRelay.pollOnce()`, run on a timer.**

```mermaid
sequenceDiagram
  autonumber
  participant T as @Scheduled timer
  participant OR as OutboxRelay
  participant OP as OutboxPort (Postgres)
  participant DR as DerivationRecomputer
  participant AP as AutomationPort
  participant F as AutomationFailureRecorder

  T->>OR: pollOnce()
  OR->>OR: Is an AutomationPort bean present?
  alt No automation adapter (the default)
    OR-->>T: Return. Rows stay unclaimed.
  else Automation adapter present
    loop Until the queue is empty
      OR->>OP: claimNext(kinds, handler)
      alt Unstamped TransitionFired row
        OR->>F: Record the failure, claim as done
      else Object created, updated or deleted
        OR->>DR: recompute(scope, entry)
        OR->>AP: ingest(scope, StoreEvent)
      end
    end
    Note over OR,OP: On an exception the drain stops. A later tick retries the row. A row that keeps failing is dead-lettered.
  end
```

## 9. Points to check

1. **The default setup has no automation adapter.** `application.yaml` does not set `sequeless.automation.adapter`. In that case `pollOnce()` returns at once, and outbox rows stay unclaimed. In this code, the only caller of `DerivationRecomputer` is `OutboxRelay`. So stored derived values are not recomputed after a commit by default. Read-time derivation still runs in `DefaultObjectQueryService`. The system glossary says the Store recomputes derived values after a commit, without a Store Command. Check whether the released Store does this without the relay.
2. **The docs disagree about the default automation adapter.** `docs/architecture/01-overview.md` in `sequeless-prototype` lists `temporal` as the default. `docs/configuration.md` and `README.md` say an unset property wires no adapter. The code matches the second.
3. **`PortRegistry` checks four slots only:** authorization, ontology, persistence and validation. It does not check query, outbox, expression or automation at startup.
4. **Version check:** the core code read here is from the sibling `sequeless-store` checkout. Confirm that it matches the released artifacts pinned by `sequeless-bom` 0.10.2 before relying on a step detail.
