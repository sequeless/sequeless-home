# Sequeless sync starter

Status: proposed. Nothing is built. The repository `sequeless-sync` does not exist yet.

This document records the design of a Spring Boot starter that replicates an application's annotated JPA models into a Sequeless instance. It holds the decisions, the facts they rest on, and the open items. It is the design source for that repository.

Facts were checked against `origin/main` on 2026-12-07 at these commits: sequeless-prototype `c17ee2a`, sequeless-store `4920241`, sequeless-automation `5deaa45`, sequeless-expression `189d813`, sequeless-ontology `3e78383`.

## Goal

An application that uses the starter keeps working on its own. Sequeless holds a read replica of the application's models. Sequeless sends actions back to the application as webhooks. The application must keep running when Sequeless is unavailable.

## Verified facts

| Area | Fact | Source (origin/main) |
|---|---|---|
| Object create | REST create takes only `properties`. The server mints the object ID. | prototype `sequeless-app/.../rest/ObjectsController.java:298-302` |
| Caller ID | The store Java API accepts a caller ID. REST does not expose it. | store-core `BusinessObjectService.java:93` |
| Duplicate create | No upsert. The INSERT has no `ON CONFLICT` clause. The object ID is the primary key. Soft-deleted rows keep their ID. | store `PostgresObjectStore.java:215-222`; `V1__objects_ontology_outbox.sql:7` |
| Ontology | `POST /api/ontology` replaces the whole tenant ontology. | prototype `OntologyController.java:64-66`; `DefaultOntologyAdministration.java:57` (`ImportMode.REPLACE`) |
| Ontology checks | No precondition, no breaking-change check. A dry-run validation exists in the ontology library, and no app code calls it. | ontology `OntologyAdministration.java:128` |
| Webhook context | The template exposes `selfProperties`, `selfState` and `principalId` only. No object ID, version, transition name or event ID. | expression `ExpressionContext.java:31` |
| Webhook request | Method, URL and optional body only. No headers, no signature, no idempotency key, no timeout. | automation `InProcessAutomationPort.java:227-229`; `ActionActivitiesImpl.java:164-167` |
| Webhook retries | In-process: 3 attempts, 200 ms fixed delay. Temporal adapter: up to 5 attempts with backoff. Both retry 4xx responses. | automation `InProcessAutomationProperties.java:25,31`; `TemporalAutomationProperties.java:69-75` |
| Failed webhooks | In-process: the outbox row is dead-lettered (`dead_lettered_at`, `error`). Temporal: a row is written to `sq_automation_failure`. The only readers are tests. | store `PostgresOutboxPort.java:133-143`; `PostgresAutomationFailureRecorder.java` |
| Object version | Responses carry an ETag with the version. A PUT with a stale version returns 409. DELETE returns no ETag. | prototype `ObjectsController.java:278,310,354,491`; `ApiExceptionAdvice.java:180-182` |
| Deleted objects | DELETE is a soft delete. Reads return 404. No restore route. | prototype `ObjectsController.java` route list; query `query-postgres-jsonb-adapter` `PostgresReadPort.java:32` (`deleted_at IS NULL`) |
| Authorization | Permit-all. Tenant and principal are hard-coded to the default tenant and an anonymous principal. | prototype `application.yaml:11`; `ObjectsController.java:560` |
| Ontology versioning | Prior ontology versions are deactivated. The next version is the tenant maximum plus one, under an advisory lock. | ontology `PostgresOntologyDocumentStore.java:75-90` |
| Ontology ETag design | `ETag`, `If-Match`, `mode=dryRun`, 409 and 428 are specified in the prototype docs. They are not built. | prototype `docs/specs/ux-implementation/A-IMPORT-ontology-import-errors-dry-run-etag.md:13,58-75` |

## Decisions

Each decision states what it replaces where it changes an earlier position.

### D1. Sequeless changes for v1

Re-approved with a wider scope. All changes go through ports and adapters.

- Client-supplied object IDs on create, through REST.
- Object ID and version in the webhook body.
- A registration can be marked stale. Actions of a stale registration are suppressed.
- Reserved fields in the webhook contract: token scope, event ID, timestamp, principal.
- Registration endpoints: a registration record, an outbound fetch of the ontology from the app, and the token and secret exchange.

Reason: the webhook cannot carry the identity or version the replica needs, and REST cannot take a client ID.

### D2. Registration is pull-based

The user gives Sequeless the application's address and a one-time registration code. Sequeless fetches the ontology from the application and merges the application's types into the tenant ontology. The application and Sequeless then exchange a token and a signing secret.

Replaces: an admin applies a generated ontology artifact.

The application stores its registration record through a state persister. The host application supplies that persister as an SPI.

### D3. Startup check and pause

At startup the starter compares its models with the types registered for it.

- On a match, the starter starts sync and the action endpoints normally.
- On a mismatch, the application still starts. Sync and the action endpoints stay paused. The starter tells Sequeless the registration is stale, with the registration ID and the new fingerprint. The outbox keeps recording changes during the pause.
- The user re-approves from Sequeless. Sequeless fetches the new ontology and applies it. The starter then confirms the new fingerprint and resumes.

If the notice does not arrive, the paused action endpoint returns a distinct "registration stale" response, so Sequeless still learns of the mismatch.

### D4. Trust

Version 1 has no enforcement. Sequeless has no authentication layer, so the token and secret are exchanged and stored but not checked.

Requirements for the future trust model:

- The token is scoped to the application's own types. Otherwise one application can overwrite another's objects.
- Webhook signatures cover the timestamp and the event ID, not only the body. Without them a captured webhook can be replayed.
- Re-registration rotates both secrets.
- Secrets are kept in the registration store, not in the ontology text, which can be exported.
- All traffic uses TLS.
- Registration codes are single-use and short-lived. The ontology endpoint requires the same token, so only the chosen Sequeless instance can pull the models.
- Sequeless restricts the addresses it may call during registration.

This model does not identify the person who starts an action. Sequeless has no user authentication. That is a separate gap.

### D5. Object IDs are computed by the starter

With client-supplied IDs, the starter computes each object ID as a deterministic UUID from the type and the application key. A second create for the same row cannot make a second object.

A deleted object keeps its ID. A row that is created again with the same key therefore needs a counter in the calculation. The counter is stored with the row.

Replaces: a pending-row claim in an app-side mapping table, with recovery through a property filter. That path relied on an unverified filter on the pinned version. The ID calculation removes that dependency.

### D6. Architecture

- Each object has one long-lived Temporal workflow, which uses Continue-As-New.
- Temporal is hidden behind an orchestration port. Application code does not call Temporal directly.
- The starter uses the plain Temporal SDK, not Temporal's Spring Boot starter. Its support for Spring Boot 4 is not confirmed.
- An outbox row is written in the same transaction as each captured change. Temporal does not close the gap between the database commit and a signal, so the outbox still does the capture.

Replaces: the outbox relay with no Temporal, decided earlier.

### D7. Change capture

Capture is JPA-level only: entity listeners write the outbox row in the same transaction. Bulk JPQL and native SQL are not captured unless the application calls `markChanged`.

Triggers and a reconciliation sweep are deferred.

### D8. Deletes

A delete is sent to Sequeless as a DELETE without `If-Match`. Children are deleted before parents, following the application's foreign-key order. The mapping row is kept as a tombstone. A 404 on a repeat DELETE counts as success. A delete is final: Sequeless has no restore.

### D9. Object version

The version is the highest committed outbox ID for the aggregate root. Each captured transaction takes a pessimistic write lock on the root row before it inserts its outbox row. Changes to one root therefore commit in ID order.

Open: with one workflow per object, the lock design needs revisiting. See the open items.

### D10. Stale replay

The last version sent to Sequeless is stored with the object. An event at or below that version is skipped. The stored version is updated after each successful write.

### D11. Echo

No echo suppression in v1. Every captured change is sent. Adopters must not connect ON_CHANGE webhooks to state-changing handlers on replicated types. The resulting loop is not traced end to end.

### D12. Ordering

Objects are created parent first, in topological order over the foreign-key associations. A cycle is broken at a nullable reference: the row is created with that reference empty, and the reference is set afterwards. A cycle with no nullable reference fails at startup.

### D13. Refused actions

A refusal by the application does not undo the transition in Sequeless. The starter records each refusal with the action, object ID, version and reason. It returns 2xx once the refusal is recorded, so Sequeless does not retry it.

Documentation states that a refusal is not a veto over Sequeless state. Stale-version refusals behave the same way.

### D14. Outbound errors

5xx responses and transport failures are retried with backoff. Any 4xx parks the event and holds that root's later events until an operator replays or discards it.

Open: with Temporal, retries come from the workflow's retry policy. The 4xx rule must be expressed in that policy.

### D15. Scale and adopters

- Target: about 1 million rows per application. The target is not measured.
- Adopters: internal only in v1.

### D16. Repository and modules

Repository: `sequeless-sync`. Modules:

- `sync-api`: annotations and public types. No Spring.
- `sync-core`: mapping, ordering and sync logic. No Spring.
- `sync-temporal-adapter`: the Temporal implementation of the orchestration port. New in this design.
- `sync-spring-boot-autoconfig`: auto-configuration, properties, the webhook endpoint, the state persister SPI.

Deferred: a starter aggregate module and a test kit.

### D17. Platform

- Spring Boot 4.x only.
- Release target Java 21. Build on JDK 25.
- Spring Boot 3.x is deferred. It can be added later without breaking anyone.

## Open items

1. **Initial load handover under Temporal.** The high-water mark design predates Temporal. Decide whether the initial load runs as a workflow, and how it hands over to live capture.
2. **Lock design with per-object workflows.** D9 locks the aggregate root. Decide whether the root's workflow serialises changes instead, which would remove the database lock.
3. **Where the stored version lives.** In workflow state or in a mapping row (D10).
4. **Fingerprint.** Define what the startup check compares, and how it is computed.
5. **Token exchange protocol.** Define the exchange, the secret format and the rotation flow.
6. **HTTP adapter location.** The HTTP client can sit in `sync-spring-boot-autoconfig` or in its own module.
7. **Stale-status surface.** Define how Sequeless shows a stale registration and suppresses its actions.
8. **Retry mapping.** Express the D14 4xx rule in the Temporal retry policy.

## Unverified

- **Duplicate create response.** The INSERT has no `ON CONFLICT` clause, and no exception handling for it was found in these repositories. The response is probably a 500. This is not tested.
- **ON_CHANGE loop.** Not traced end to end.
- **Temporal limits.** From the Temporal documentation: 51,200 events or 50 MB of history per workflow, 10,000 signals, 2,000 updates. The per-object workflow count at 1 million rows is a calculation.
- **Lock contention** on busy roots is not measured.
- **Relay concurrency** is not designed yet, since the relay is replaced by the workflows.

## Rejected alternatives

- **Pending-row claim for object IDs.** Superseded by D5.
- **An admin applies a generated ontology.** Superseded by D2.
- **No Temporal in v1.** Superseded by D6.
- **Trust without a token exchange.** Kept as the enforcement-free form in D4, with the exchange stored from the start.
