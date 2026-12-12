# sequeless-prototype: architecture and behaviour

This document describes the prototype in Simplified Technical English (ASD-STE100) style. Each sentence has one idea. Technical terms keep one meaning each. The source is the prototype's architecture documents and code. The application and its tests were not run to write this document. Some claims come from documents that state their behaviour was not re-checked against the code.

## 1. Purpose

The prototype is the full Sequeless system. The released Sequeless modules were extracted from it. The prototype is one Spring Boot application, `sequeless-app`. It serves a REST API under `/api` and an Angular user interface at `/` [DR-17].

The business types are not compiled into the application. An OWL ontology defines the types. The ontology is stored as Turtle and loaded at run time [DR-02, DR-03].

## 2. Architecture

### 2.1 Modules

The root POM has one module, `sequeless-app`. This module uses released artifacts. These artifacts come from other repositories.

```mermaid
flowchart LR
  APP["sequeless-app<br/>Spring Boot host"]
  K["kernel-identity<br/>kernel-values"]
  O["ontology-core<br/>ontology-jena-adapter"]
  S["store-core<br/>store-postgres-jsonb-adapter"]
  Q["query-core<br/>query-schema-adapter<br/>query-postgres-jsonb-adapter"]
  E["expression-api<br/>expression-spring-boot-autoconfig"]
  A["automation-api<br/>automation-core<br/>automation-temporal-adapter"]
  APP --> K
  APP --> O
  APP --> S
  APP --> Q
  APP --> E
  APP --> A
```

### 2.2 Hexagon

The domain core does not depend on any technology. Each external concern is a port. Each port has one default adapter. A configuration property selects the adapter. Spring Boot auto-configuration loads the adapter.

| Port | Default adapter | Property |
|---|---|---|
| `OntologyAdministration`, `SchemaSource`, `BehaviourSource`, `AutomationSource` | `jena` | `sequeless.ontology.adapter` |
| `ValidationPort` | `shacl` | `sequeless.validation.adapter` |
| `ObjectStorePort` | `postgres` | `sequeless.persistence.adapter` |
| `ReadPort`, `BrowsePort`, `QueryPort` | `postgres` | `sequeless.query.adapter` |
| `ExpressionPort` | `jexl` | `sequeless.expression.adapter` |
| `AutomationPort` | None set. The options are `inprocess` and `temporal`. | `sequeless.automation.adapter` |
| `AuthorizationPort` | `permit-all` | `sequeless.authz.adapter` |

The prototype's decision record DR-09 names `temporal` as the default automation adapter. The shipped `application.yaml` does not set `sequeless.automation.adapter`. So no automation adapter loads, and the outbox relay claims no row.

```mermaid
flowchart LR
  REST["REST API<br/>(inbound)"] --> CORE["Domain core<br/>use cases"]
  CORE --> P["Ports"]
  P -.-> J["Jena, SHACL"]
  P -.-> PG["PostgreSQL JSONB"]
  P -.-> JX["JEXL"]
  P -.-> T["In-process or Temporal"]
  P -.-> PA["Permit-all"]
```

ArchUnit tests enforce the boundaries. Four rules matter most:

- The SPI packages import only Java, the kernel and the released ontology packages.
- No adapter imports another adapter.
- Only `sequeless-app` uses Spring MVC.
- Lombok is not allowed in the SPI packages.

## 3. Behaviour

### 3.1 Ontology activation

An operator sends Turtle to `POST /api/ontology`. The Jena adapter parses the document. It runs the OWL reasoner over the types. It resolves imports and the `sq:` vocabulary. The core then reads three immutable records: Schema, Behaviour and Automation. After activation, the index preparation port prepares the query indexes.

```mermaid
flowchart TD
  T["Turtle document"] --> J["Jena parses and reasons"]
  J --> R["Schema, Behaviour and<br/>Automation records"]
  R --> C["Core reads through<br/>read ports"]
  R --> I["Index preparation<br/>after activation"]
```

### 3.2 Object write

The write endpoint is `PUT /api/objects/{type}/{id}`. The client must send a version. The version comes from the request body or from the `If-Match` header:

- Neither is present. The API returns 428.
- Both are present and differ. The API returns 400.
- The stored version differs from the expected version. The API returns 409.

The core validates the object through the validation port. A failed check returns 400. A valid object is committed through the object store port. The commit is atomic.

```mermaid
sequenceDiagram
  participant C as Client
  participant API as REST API
  participant Core as Core
  participant V as ValidationPort
  participant S as ObjectStorePort
  C->>API: PUT object with version or If-Match
  API->>API: Resolve expected version
  API->>Core: Edit object
  Core->>V: Validate object
  V-->>Core: Valid
  Core->>S: Commit object change
  S-->>Core: New version
  Core-->>API: Object and ETag
  API-->>C: 200
```

### 3.3 Transition

A transition moves an object from one state to another. The endpoint is `POST /api/objects/{type}/{id}/transitions/{name}`. A dry-run endpoint checks the transition without a commit.

The core evaluates each guard through the expression port. A guard is a JEXL expression. If the guards pass, the core commits two things in one change set:

1. The new state of the object.
2. One `TransitionFired` row in the outbox table.

The two writes succeed together or fail together. No state change exists without its outbox row.

The outbox relay runs on a schedule. The default poll interval is 1000 ms. The relay claims one row with `FOR UPDATE SKIP LOCKED`. It sends the row to the automation port. It marks the row processed in the same transaction. It then claims the next row. It stops when the queue is empty or when a dispatch fails. A row that fails three dispatches is dead-lettered [DR-23].

The `TransitionFired` row holds a snapshot of the object properties, taken when the transition fires. A retry reads this snapshot. A retry never reads the current object. A retry therefore gives the same result as the first attempt [automation.md §2].

```mermaid
sequenceDiagram
  participant C as Client
  participant Core as Transition service
  participant E as ExpressionPort
  participant S as ObjectStorePort
  participant R as Outbox relay
  participant A as AutomationPort
  C->>Core: POST transition
  Core->>E: Evaluate guards
  E-->>Core: Guards pass
  Core->>S: Commit state and TransitionFired row
  S-->>Core: Committed
  Core-->>C: 200
  R->>S: Claim next outbox row
  R->>A: Ingest TransitionFired row
  A->>A: Run actions by index
  R->>S: Mark row processed
```

A signal is different from a transition. `POST /api/objects/{type}/{id}/signals/{name}` runs the named transition in the request. The signal writes no outbox row. The `TransitionFired` row of that move carries the actions and the timers [DR-26].

The state machine itself is data in the ontology. The following diagram shows a generic example. It is not a real type.

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Review: submit, guard passes
  Review --> Draft: return
  Review --> Done: approve, guard passes
  Done --> [*]
```

### 3.4 Browse and read

`GET /api/objects/{type}` returns a filtered, sorted and paged list. The request can include criteria, a text search term, sorts, a page and facet properties. The query port runs a count query, a page query and one query for each facet against the JSONB table. These queries run in one read-only transaction. A browse of an abstract type includes all of its concrete subtypes.

Facet buckets sort by count, highest first. Ties sort by value, in Unicode code point order [DR-22].

```mermaid
flowchart LR
  REQ["GET /api/objects/type<br/>filters, sort, page, facets"] --> MAP["Map request to Query"]
  MAP --> QP["QueryPort<br/>PostgreSQL JSONB"]
  QP --> RES["Items, total,<br/>facet buckets"]
  RES --> OUT["JSON response"]
```

`GET /api/objects/{type}/{id}` reads one object through the read port.

### 3.5 Failures

The automation runs are visible through `GET /api/automation/{type}/runs` and `/summary`. A failed Temporal activity is recorded. It is not lost [DR-28]. The failure record is part of the Store contract [DR-36].

## 4. Status and limits

- The CQRS extraction is closed. Specs 1 to 19 are complete. There are no open pull requests [handoff.md, 2026-11-28].
- Open issues: #1, #9 and #10 (meta-model evolution), #53 (owner action: Maven Central namespace), and #67 (dependency dashboard).
- The build gate is `mvn spotless:apply && mvn -B -Prelease verify` on JDK 25.
- The prototype consumes released artifacts. Breaking changes in those artifacts reach this application when it upgrades. The namespace change from `sequeless.dev` to `sequeless.org` is the most important one.
- The application was not run for this document. The diagrams show intended behaviour from the documents and the code structure. The automation document states that its behaviour was not re-checked.
- [scalability-assessment.md](scalability-assessment.md) checks this document against the released code. It assesses the risks to scale up and to scale down.

## Sources

- `sequeless-prototype`: `docs/architecture/01-overview.md`, `02-decision-records.md`, `automation.md`, `query-port.md`, `docs/module-map.md`, `docs/agents/handoff.md`
- `sequeless-prototype`: `sequeless-app/src/main/java/org/sequeless/app/rest/ObjectsController.java`, `app/automation/OutboxRelay.java`
