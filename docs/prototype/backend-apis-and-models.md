# Sequeless: backend APIs and models

Status date: 2026-12-12.
The text describes the sequeless-prototype repository at commit 4ac9c2e (origin main).
The text is written from code reading. No test was run. No application was started.

## 1. Terms

Use the terms of the project glossary.

- **Browse**: a request for one page of the objects of one type.
- **Read**: a request for one object by its identity.
- **Version**: a number that counts the stored changes of one object. Each change gives a higher number.
- **Expected version**: the version that a client sends with an edit or a transition. The API compares it with the stored version.
- **Transition**: a change of an object from one state to another state.
- **Signal**: a name that a client sends. It fires the transition that declares this name.
- **Wire model**: a JSON shape that the API receives or returns.
- **Port**: a Java interface that the core calls.
- **Adapter**: a class that implements a port with one technology.

## 2. Summary

The backend is a Spring Boot application. Its module is `sequeless-app`.
It serves a REST API under the path `/api`.
The API browses, reads, creates, edits and deletes objects of any type.
It also fires transitions and receives signals.

The types come from an Ontology. The Ontology is a Turtle file. The backend loads it into Apache Jena.

The API has no authentication yet. Every request runs as tenant `default` and principal `anonymous`.

## 3. Architecture

The backend uses ports and adapters. Each port has one active adapter. The property `sequeless.<port>.adapter` selects the adapter.

```mermaid
flowchart LR
  client["Client: UI or HTTP caller"]
  subgraph app["sequeless-app: Spring Boot"]
    rest["REST controllers under /api"]
    uc["Use cases: BusinessObjectService, ObjectQueryService, TransitionService, MetaModelService, OntologyAdministration"]
  end
  subgraph ports["Ports"]
    onto["Ontology"]
    val["Validation"]
    store["Persistence"]
    qry["Query"]
    expr["Expression"]
    authz["Authorization"]
    auto["Automation"]
  end
  subgraph adapters["Adapters chosen by property"]
    jena["jena: Apache Jena and OWL reasoner"]
    shacl["shacl: SHACL shapes"]
    pg["postgres: persistence, query and outbox"]
    jexl["jexl: expressions"]
    permit["permit-all: every request allowed"]
    autoimpl["inprocess or temporal: optional"]
  end
  client -->|HTTP JSON| rest
  rest --> uc
  uc --> onto
  uc --> val
  uc --> store
  uc --> qry
  uc --> expr
  uc --> authz
  uc --> auto
  onto --> jena
  val --> shacl
  store --> pg
  qry --> pg
  expr --> jexl
  authz --> permit
  auto --> autoimpl
```

| Port | Property value | Adapter |
|---|---|---|
| Authorization | `permit-all` | Allows every request. |
| Ontology | `jena` | Apache Jena with the OWL reasoner. |
| Validation | `shacl` | SHACL shapes. |
| Persistence | `postgres` | PostgreSQL. |
| Query | `postgres` (default) | PostgreSQL query store. |
| Outbox | `postgres` (default) | PostgreSQL outbox. |
| Expression | `jexl` | Commons JEXL. |
| Automation | `inprocess` or `temporal` | Optional. If the property is unset, no automation adapter runs. |

## 4. Endpoints

| Method | Path | Purpose | Success |
|---|---|---|---|
| GET | `/api/whoami` | Show the caller and the authorization decision. | 200 `WhoAmIResponse` |
| GET | `/api/types` | List all object types. | 200 list of `TypeSummaryResponse` |
| GET | `/api/types/{nameOrIri}` | Describe one type. | 200 `TypeDetailResponse` |
| POST | `/api/types/reload` | Reload the ontology and report the result. | 200 `OntologyReportResponse` |
| GET | `/api/ontology` | Export the current ontology. | 200 Turtle |
| POST | `/api/ontology` | Replace the ontology with a Turtle document. | 200 `OntologyImportResponse` |
| GET | `/api/objects/{type}` | Browse objects of a type. | 200 `QueryResultResponse` |
| POST | `/api/objects/{type}` | Create an object. | 201 `BusinessObjectResponse` |
| GET | `/api/objects/{type}/{id}` | Read one object. | 200 `BusinessObjectResponse` |
| PUT | `/api/objects/{type}/{id}` | Replace all properties of an object. | 200 `BusinessObjectResponse` |
| DELETE | `/api/objects/{type}/{id}` | Soft-delete an object. | 204 |
| GET | `/api/objects/{type}/{id}/transitions` | List the transitions that a user can fire now. | 200 list of `TransitionResponse` |
| POST | `/api/objects/{type}/{id}/transitions/{name}` | Fire a named transition. | 200 `BusinessObjectResponse` |
| POST | `/api/objects/{type}/{id}/signals/{name}` | Fire the transition that declares the signal name. | 202 no body |

The `{type}` value is a short name, for example `Task`, or a full IRI.
The OpenAPI document is served at `/v3/api-docs`. Actuator exposes only `/actuator/health`.

```mermaid
flowchart LR
  root["/api"]
  root --> who["GET /whoami"]
  root --> types["Types"]
  root --> onto["Ontology"]
  root --> objs["Objects"]
  types --> t1["GET /types"]
  types --> t2["GET /types/{nameOrIri}"]
  types --> t3["POST /types/reload"]
  onto --> o1["GET /ontology: Turtle out"]
  onto --> o2["POST /ontology: Turtle in"]
  objs --> ob1["GET /objects/{type}: Browse"]
  objs --> ob2["POST /objects/{type}: Add"]
  objs --> ob3["GET /objects/{type}/{id}: Read"]
  objs --> ob4["PUT /objects/{type}/{id}: Edit"]
  objs --> ob5["DELETE /objects/{type}/{id}: Delete"]
  objs --> ob6["GET .../transitions: list"]
  objs --> ob7["POST .../transitions/{name}: fire"]
  objs --> ob8["POST .../signals/{name}: signal"]
```

## 5. Browse parameters

Browse returns one page of objects.

| Parameter | Meaning | Default |
|---|---|---|
| `page` | The page number. It starts at 0. | 0 |
| `size` | The page size. A value above 200 becomes 200. The API does not reject it. | 20 |
| `q` | Free-text search on the searchable properties. | none |
| `sort` | Comma-separated keys. A leading `-` means descending, for example `sort=-priority,dueDate`. | none |
| `facets` | Comma-separated property names. The API returns counts for each one. | none |
| `filter[property][op]=value` | One filter clause. Repeat it for more clauses. All clauses combine with AND. | none |

The operators are `eq`, `ne`, `in`, `lt`, `lte`, `gt`, `gte`, `contains`, `startswith`, `isnull` and `notnull`.
The operator names do not depend on case.
Use commas to separate the values of `in`.
The operators `isnull` and `notnull` ignore the value.

## 6. Versions and concurrency

```mermaid
sequenceDiagram
  actor C as Client
  participant O as ObjectsController
  participant B as BusinessObjectService
  C->>O: PUT /api/objects/{type}/{id} with body version or If-Match
  alt no version sent
    O-->>C: 428 precondition-required
  else body version and If-Match differ
    O-->>C: 400 bad-request
  else one version, or two equal versions
    O->>B: edit with expected version
    alt stored version is not the expected version
      B-->>O: stale object
      O-->>C: 409 stale-object
    else stored version matches
      B-->>O: updated object
      O-->>C: 200 body and ETag with the new version
    end
  end
```

- Each object has a version. A create gives the object version 1.
- A read returns the version in the `ETag` header. The value is quoted, for example `"3"`.
- An edit needs an expected version. The client sends it in the body field `version`, in the `If-Match` header, or in both.
- If the client sends both, the two values must be equal.
- The API returns 428 if the client sends no version.
- The API returns 400 if the two values differ.
- The API returns 409 if the stored version is not the expected version.
- A transition follows the same rules. Its body field is `expectedVersion`.
- `DELETE` does not need a version. If the client sends `If-Match`, the API checks it. Without it, the API deletes the current version.

## 7. Transitions and signals

```mermaid
sequenceDiagram
  actor C as Client
  participant O as ObjectsController
  participant T as TransitionService
  C->>O: POST /api/objects/{type}/{id}/transitions/{name}
  O->>T: fire with expected version
  alt transition is not available
    T-->>C: 409 transition-not-available
  else transition is applied
    T-->>O: updated object
    O-->>C: 200 body and ETag with the new version
  end
  C->>O: POST /api/objects/{type}/{id}/signals/{name}
  O->>T: signal with request body
  alt no transition declares the signal name
    T-->>C: 400 unknown-signal
  else no transition from the current state, or guard fails
    T-->>C: 409 with the reason in the body
  else transition is applied
    O-->>C: 202 no body
    Note over T: Actions run after the reply
  end
```

- `GET .../transitions` returns only the transitions with the trigger `UserAction`.
- Each entry has `available`. If `available` is false, `reason` says why.
- `POST .../transitions/{name}` fires the named transition.
- The signal body is any JSON object. The API accepts it. It does not store it or use it.
- The API returns 202 when the transition is applied. The actions of the transition run afterwards.

## 8. Errors

Most errors use the RFC 9457 Problem Details format. Each error type has a URI under `https://sequeless.dev/problems/`.

| Status | Type | When | Extra fields |
|---|---|---|---|
| 400 | `validation` | A structural or SHACL check fails. | `source` (`structural` or `shacl`), `violations` |
| 400 | `invalid-query` | A filter, sort or facet is not valid. | `violations` |
| 400 | `bad-request` | The body version and the `If-Match` version differ. | none |
| 400 | `unknown-signal` | No transition declares the signal name. | `typeIri`, `signalName` |
| 404 | `object-not-found` | The object does not exist. | none |
| 409 | `stale-object` | The stored version is not the expected version. | `expectedVersion` |
| 409 | `transition-not-available` | The transition cannot fire. | `transitionName` |
| 428 | `precondition-required` | The client sent no version. | none |

Three errors use other formats:

- 404 with `ErrorResponse` if the type does not exist.
- 403 with `ErrorResponse` if authorization denies the request. The permit-all adapter never denies.
- 422 with `OntologyReportResponse` if the ontology is not consistent.

## 9. Wire models

### 9.1 Objects and queries

```mermaid
classDiagram
  class BusinessObjectResponse {
    +UUID id
    +String type
    +String typeIri
    +long version
    +String state
    +Map properties
    +AuditResponse audit
  }
  class AuditResponse {
    +Instant createdAt
    +String createdBy
    +Instant updatedAt
    +String updatedBy
  }
  class CreateObjectRequest {
    +Map properties
  }
  class UpdateObjectRequest {
    +Long version
    +Map properties
  }
  class TransitionRequest {
    +Long expectedVersion
  }
  class QueryResultResponse {
    +List~BusinessObjectResponse~ items
    +int page
    +int size
    +long totalItems
    +int totalPages
    +Map facets
  }
  class FacetBucketResponse {
    +String value
    +long count
  }
  BusinessObjectResponse *-- AuditResponse
  QueryResultResponse *-- BusinessObjectResponse
  QueryResultResponse --> FacetBucketResponse : facets
```

- Responses use short property names as keys. Requests accept a short name or a full IRI.
- `version` in `UpdateObjectRequest` is optional. `expectedVersion` in `TransitionRequest` is optional.
- The body of a transition request can be absent.

### 9.2 Types, state machines and identity

```mermaid
classDiagram
  class TypeSummaryResponse {
    +String iri
    +String name
    +String label
    +boolean isAbstract
    +List~String~ superTypes
  }
  class TypeDetailResponse {
    +String group
    +boolean hidden
    +List~PropertyResponse~ properties
    +StateMachineResponse stateMachine
  }
  class PropertyResponse {
    <<interface>>
    +String kind
    +String iri
    +String name
    +String label
    +int order
    +boolean searchable
    +boolean facet
    +DerivationResponse derivation
  }
  class AttributePropertyResponse {
    +String datatype
    +int cardinalityMin
    +Integer cardinalityMax
  }
  class RelationshipPropertyResponse {
    +String targetTypeIri
    +String inverseIri
    +boolean transitive
  }
  class DerivationResponse {
    +String kind
    +String summary
    +boolean materialised
  }
  class StateMachineResponse {
    +String iri
    +String initialState
    +List~StateResponse~ states
    +List~TransitionSummaryResponse~ transitions
  }
  class StateResponse {
    +String iri
    +String name
    +String label
    +int displayOrder
  }
  class TransitionSummaryResponse {
    +String name
    +String from
    +String to
    +boolean hasGuard
    +String trigger
    +String after
    +String signalName
    +List~String~ watch
  }
  class TransitionResponse {
    +String name
    +boolean available
    +String reason
  }
  class WhoAmIResponse {
    +String tenant
    +String principal
    +String displayName
    +Set~String~ roles
    +Decision decision
  }
  class Decision {
    +boolean allowed
    +String reason
  }
  TypeDetailResponse --> PropertyResponse
  TypeDetailResponse --> StateMachineResponse
  PropertyResponse <|.. AttributePropertyResponse
  PropertyResponse <|.. RelationshipPropertyResponse
  PropertyResponse --> DerivationResponse
  StateMachineResponse --> StateResponse
  StateMachineResponse --> TransitionSummaryResponse
  WhoAmIResponse --> Decision
```

- `isAbstract` is named `abstract` in the JSON.
- `reason` in `TransitionResponse` is empty when the transition is available.
- A property has one of two shapes. An attribute has a `datatype`. A relationship has a target type.

### 9.3 Ontology and errors

- `OntologyImportResponse` has `accepted`, `typeCount`, `consistent` and `issues`.
- `OntologyReportResponse` has `consistent` and a list of issues. Each issue has `severity`, `subjectIri` and `message`.
- `ErrorResponse` has `message`.
- `ViolationResponse` has `property`, `propertyIri` and `message`. The API puts it in the `violations` field of a Problem Details body.

## 10. Domain model

The domain model is an ontology. It is written in OWL and SHACL, in Turtle. These terms have one meaning each in this text:

- **Ontology**: the source for types, rules and automation.
- **Schema**: the object types that the system compiles from the active Ontology.
- **Behaviour**: the state machines and derivations that the system compiles from the active Ontology.

The reference ontology is `sequeless-app/src/main/resources/ontology/reference.ttl`.

```mermaid
classDiagram
  class Deliverable {
    <<abstract>>
  }
  class WorkItem {
    <<abstract>>
  }
  class Task
  class Project
  class Person
  Deliverable <|-- WorkItem
  WorkItem <|-- Task
  WorkItem <|-- Project
```

The `Project` lifecycle is a state machine. Its initial state is `Draft`.

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Active: activate, user action, guard owner is set
  Active --> OnHold: hold, user action
  OnHold --> Active: resume, user action
  Active --> Closed: close, user action
  Active --> Closed: autoClose, on change, guard no open tasks
  OnHold --> Closed: expireHold, timer after PT72H
  Closed --> Active: reopen, external signal
```

Each trigger that is not a user action has one transition in this lifecycle:

- `autoClose` runs when a related object changes.
- `expireHold` runs 72 hours after the object enters `OnHold`.
- `reopen` runs when the signal `reopen` arrives.

## 11. Limits

- The API has no authentication. Every request uses one fixed tenant and one fixed principal.
- Browse reduces a page size above 200 to 200. The response field `size` shows the value used.
- The signal body is accepted and not used.
- The Java port types in `org.sequeless.spi` are internal. The API does not expose them.

## 12. Sources

Paths are in the sequeless-prototype repository.

- `sequeless-app/src/main/java/org/sequeless/app/rest/`: controllers, request and response models, and the error advice.
- `sequeless-app/src/main/java/org/sequeless/app/config/ApiPathPrefixConfiguration.java`: the `/api` prefix.
- `sequeless-app/src/main/resources/application.yaml`: default adapters.
- `sequeless-app/src/main/resources/ontology/reference.ttl`: the reference ontology.
- `README.md`: the adapter table.
