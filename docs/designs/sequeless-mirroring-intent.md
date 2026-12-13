# Intent: mirroring application data into Sequeless

Status: not started. This document gives the intent only. It is not a design. Nobody builds mirroring before a person approves a design.

Language: this document uses the rules of ASD-STE100 Simplified Technical English. The text was not checked against the STE dictionary with a tool. Code names, file names and decision numbers are technical names.

Related documents:

- `sequeless-sync.md`: the design for version 1. Decision D1 of that document stops the mirroring work for now.
- The first sync design, in git history at commit `cedf373`. It is the first design for mirroring.
- The source provider contract, in git history at commit `f6cefef`. It adds sources other than JPA to the first design.

## 1. Purpose

In version 1, an application keeps its data. Sequeless reads the data from the application when a user does a query. This is federation.

Mirroring is different. Sequeless keeps a copy of the objects of an application type. The application sends each change to Sequeless.

Federation cannot do these tasks. Mirroring can do them:

1. Run Sequeless behaviour on the type: states, transitions, triggers, timers, rollups and knowledge deduction.
2. Let objects in Sequeless refer to objects of the type, with a reference check on each write.
3. Show the data when the application stops.
4. Sort a list by a property of a type that a different source holds.
5. Join a small type often, without a call to the application for each query.

## 2. Forms of mirroring

There are two forms. Each form applies to one type at a time. The application declares the form for each type in its ontology. The tenant administrator approves the form during the registration.

### 2.1 Full mirror

Sequeless reads the copy for all queries. Sequeless does not read the application.

Sequeless behaviour can run on the type. This is the main reason for a full mirror.

### 2.2 Mirrored fallback

Sequeless reads the application when the application is available. Sequeless reads the copy only when the application is not available. In `sequeless-sync.md`, this is the availability mode `mirrored-fallback` (decision D11).

Sequeless behaviour does not run on the type. The rule of decision D2 does not change.

## 3. Intended behaviour

### 3.1 Initial load

When the registration starts, the starter sends all objects of the type to Sequeless. Then the starter sends each change.

### 3.2 Changes

The application writes a change record in the same transaction as the change. The starter reads the change records and sends them to Sequeless in order for each object.

### 3.3 Mirrored fallback, when the application stops

Sequeless reads the copy. Sequeless shows the age of the copy to the user. The user must know that the data can be old.

Sequeless does not send actions to the application. Sequeless refuses each action with the error "source unavailable". Sequeless does not keep the action for a later time.

### 3.4 Mirrored fallback, when the application starts again

Sequeless reads the application again. The starter sends the change records that the application kept. Then the copy is correct again.

## 4. Rules

1. The copy and the application use the same object IDs. Use the ID standard of decision D5: a name-based UUID from the type and the key.
2. A deleted object keeps its ID in Sequeless. If the application makes an object again with the same key, the ID calculation must have a counter. The application keeps the counter with the row.
3. Do not write to the copy from Sequeless, with one exception: Sequeless behaviour on a full mirror. Section 7 gives the open item for this exception.
4. Do not show a fallback copy as live data. Always show its age.
5. Use the global join limit of Sequeless (decision D10) for the copy and for live data.
6. The version of each object comes from the source. Do not use an outbox ID as a version. Section 5.2 gives the reason.

## 5. Input from the earlier work

### 5.1 Earlier decisions to use

These decisions come from the first sync design (commit `cedf373`). They are input for a new design. They are not approved for mirroring now.

| Earlier decision | Summary |
|---|---|
| D6 Architecture | One Temporal workflow for each object. Temporal stays behind an orchestration port. An outbox row is written in the same transaction as each change. |
| D7 Change capture | Capture at JPA level. Bulk JPQL and native SQL are not captured, unless the application calls `markChanged`. |
| D8 Deletes | Send a DELETE without `If-Match`. Delete children before parents. A 404 on a second DELETE is a success. |
| D9 Object version | Replaced. See section 5.2. |
| D10 Stale replay | Keep the last version sent. Do not send an event at or below that version. |
| D11 Echo | No echo suppression. Do not connect `ON_CHANGE` webhooks to handlers that change state on mirrored types. |
| D12 Ordering | Make parents before children. Break a cycle at a reference that can be empty. |
| D13 Refused actions | A refusal by the application does not undo the transition in Sequeless. Record the refusal and return 2xx. |
| D14 Outbound errors | Retry 5xx and transport errors with backoff. A 4xx stops the events of that object until an operator acts. |

### 5.2 Corrections found later

The source provider work (commit `f6cefef`) found these problems:

1. **D9 is wrong.** D9 uses the highest outbox ID as the version. The outbox IDs are random UUIDs. They have no order. Use a version for each object from the source. For JPA, use the `@Version` column.
2. **D7 can fail.** The JPA rules do not let lifecycle callbacks use the `EntityManager`. Thus an entity listener cannot write the outbox row easily. Do a test of a Hibernate event listener before the design uses it. This statement about the JPA rules is external. It was not checked in a Sequeless repository.
3. **The database lock of D9 is not necessary.** One workflow for each object puts the changes in order.

### 5.3 The source provider contract

The source provider work gives a contract for sources other than JPA, for example queues and files. In summary:

- A source gives a snapshot, a stream of changes, a position, and a list of capabilities.
- Each record has a stable key, a version that increases for each object, and the full state.
- A source that has no version that increases is refused.
- The declaration is YAML. Decision D18 of `sequeless-sync.md` keeps the YAML for version 1, with JPA only.

Use this contract as input when the mirroring design starts. The full text is at commit `f6cefef`.

## 6. Facts for the design

These facts were checked on 2026-12-07 against `origin/main` of the sibling repositories. Check them again before the design starts.

| Area | Fact | Source |
|---|---|---|
| Object create | REST create takes only `properties`. The server makes the object ID. | prototype `ObjectsController.java:298-302` |
| Caller ID | The store Java API accepts an ID from the caller. REST does not show it. | store-core `BusinessObjectService.java:93` |
| Duplicate create | No upsert. The INSERT has no `ON CONFLICT` clause. A soft-deleted row keeps its ID. | store `PostgresObjectStore.java:215-222`; `V1__objects_ontology_outbox.sql:7` |
| Store version | `sq_object.version` starts at 1. Each update and delete adds 1. | store `PostgresObjectStore.java:218,244,273` |
| Store lock | A row lock on the object, with `SELECT ... FOR UPDATE`. | store `PostgresObjectStore.java:192-195` |
| Outbox IDs | Random UUIDs. No order. | store `V1__objects_ontology_outbox.sql:44`; `DefaultBusinessObjectService.java:166,216,255` |
| Outbox and change | The change and the outbox row are in one transaction. | store `PostgresObjectStore.java:118-138` |
| Outbox claims | Claims use `ORDER BY occurred_at ... FOR UPDATE SKIP LOCKED`. This fact came from a subagent. Nobody read the file again. | store `PostgresOutboxPort.java:84-85` |
| Object version on REST | Responses have an ETag with the version. A PUT with an old version gives 409. | prototype `ObjectsController.java:278,310,354,491` |
| Deleted objects | DELETE is a soft delete. A read gives 404. There is no restore. | prototype `ObjectsController.java`; query `PostgresReadPort.java:32` |

## 7. Open items

1. **Initial load.** Does the initial load run as a workflow? How does it go to live capture?
2. **Version storage.** Keep the last version sent in the workflow state or in a mapping row?
3. **Retry mapping.** Write the 4xx rule of D14 in the Temporal retry policy.
4. **Change capture.** Which JPA mechanism writes the outbox row? Do a test first (section 5.2).
5. **Queue sources.** Is "live only", with no snapshot, acceptable for a queue source?
6. **Value objects.** Sequeless has no structured value. Put each part of a value object in its own property ("flattening"), or add a structured value to the kernel? A list of value objects needs a structured value.
7. **Writes from behaviour.** On a full mirror, Sequeless behaviour can change the copy. How does the application get that change? How does the application refuse it?
8. **Age of the fallback copy.** How old can the copy be before Sequeless stops using it?
9. **Slow application.** Does Sequeless use the fallback copy when the application is slow, or only when it stops?
10. **Facets.** Do facet counts come from the copy when the application is not available?

## 8. Cost

Mirroring needs all of the sync path for each mirrored type: the outbox, the workflows, the change capture and the version model. Version 1 does not have this cost. Each mirrored type puts the cost back.

## 9. Conditions to start the design

Start the design only when all these conditions are true:

1. Version 1, with federation, is in operation.
2. A user has a type that needs one of the tasks of section 1.
3. For mirrored fallback: the mode `live-or-cached` is not sufficient for that user.
4. A person approves the start of the design.
