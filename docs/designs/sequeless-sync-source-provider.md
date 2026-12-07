# Sequeless sync starter: source provider and DSL

Status: exploration. Nothing is built. This document extends `docs/designs/sequeless-sync.md` (branch `docs/sequeless-sync-design`). It proposes a provider contract so that the starter can take sources other than JPA, and it chooses a DSL shape. It lists the changes the baseline needs and the points where the baseline is wrong.

Repo facts were checked against `origin/main` of the sibling repos on 2026-12-07. Claims marked "external, not verified in repo" come from recalled public documentation. No web access was used.

## Verified facts from this exploration

| Claim | Result | Evidence |
|---|---|---|
| The starter's JPA capture exists in code | No. No JPA, entity listener or `markChanged` code exists in any sibling repo. | `git grep` for `jakarta.persistence`, `@Entity`, `EntityListener`, `markChanged` on `origin/main` of prototype, store, automation, template, kernel: no hits |
| Store version is a per-object counter | Yes. `sq_object.version` starts at 1 on create and becomes expected+1 on update and delete. | `store-postgres-jsonb-adapter/.../PostgresObjectStore.java:218,244,273`; `V1__objects_ontology_outbox.sql:10` |
| Store concurrency lock | A row lock on the object itself, `SELECT ... FOR UPDATE` on `sq_object`. There is no aggregate root. | `PostgresObjectStore.java:192-195` |
| Outbox IDs are orderable | No. Outbox IDs are random UUIDs and the primary key is `uuid`. | `V1__objects_ontology_outbox.sql:44`; `DefaultBusinessObjectService.java:166,216,255` (`UUID.randomUUID()`) |
| The store's outbox is written with the change | Yes. Mutations and outbox rows commit in one `transactionTemplate.execute`. | `PostgresObjectStore.java:118-138` |
| Outbox claims are unordered | Yes. Claims use `ORDER BY occurred_at ... FOR UPDATE SKIP LOCKED`, so concurrent relays take any unlocked row. | `PostgresOutboxPort.java:84-85` (reported by subagent, not re-read) |
| Soft delete and a repeat delete | Soft delete. A repeat delete returns 404. Reads exclude deleted rows. | `V1...sql:17`; `PostgresObjectStore.java:274-284`; `DefaultBusinessObjectService.java:242` |

Corrections to the baseline that these facts force:

- **D9 is wrong.** "The version is the highest committed outbox ID for the aggregate root" cannot work. Outbox IDs are random UUIDs with no order. The store's version is a per-object counter, and the starter's version must come from the source (see the contract below).
- **D7 may not work as written.** JPA lifecycle callbacks (`@PostPersist` and similar) are specified not to call `EntityManager` operations. The outbox row cannot simply be written from a listener through the EntityManager. External, not verified in repo: the spec's callback rules. A spike must test a Hibernate event listener (post-insert, post-update, post-delete), or a flush-time collector that writes through the session before commit. This is a blocker for D7 until proven.
- **D9's lock design is moot.** With a per-object version and one workflow per object (D6), the database lock is not needed for ordering. The open item 2 has a simpler answer: the workflow serialises, and the version check in D10 handles late arrivals.

## Provider contract

### What a source supplies

A source is a named provider for one or more types. It supplies four things.

1. **Snapshot.** `snapshot(pageToken) -> (records, nextPageToken)`. Each record has a stable `key`, a `type`, the full `state`, and a `version`. The provider also returns a `snapshotMark`, a position taken before the first page is read.
2. **Changes.** `changes(fromPosition) -> stream of Change`. A `Change` is either `Upsert(key, type, state, version)` or `Delete(key, type, version)`. The stream is resumable from any position the provider issued.
3. **Position.** An opaque value issued by the provider, comparable only by the provider. The starter stores it. The starter never interprets it.
4. **Capabilities.** A declared set of guarantees (below).

`ack` is not a provider operation. The starter commits the position only after the Sequeless write succeeds, in its own database. The provider sees the commit as a `ack(position)` call only where the broker needs one (for example a queue).

### Rules every source must meet

These are the minimum. A provider that cannot meet them is rejected at registration, not run in a degraded mode.

- **Stable key.** Each record has a key that the application keeps across updates. The starter derives the object ID from type and key (D5).
- **Per-object monotonic version.** Each change carries a version that increases for each object. The starter uses it to skip stale and duplicate events (D10). Broker offsets, message IDs and outbox UUIDs are not versions.
- **Full state, not deltas.** Each `Upsert` carries the whole object state. The starter sends whole state to Sequeless. This makes out-of-order and gapped versions safe: a lower version is skipped, a higher version replaces the state, and a gap needs no resolution.
- **At-least-once delivery.** Duplicates are normal. The version check makes them harmless.
- **Explicit deletes, or declared delete-diff.** A delete is a `Delete` change with the key and version. A provider with no delete signal must declare it, and the starter then runs a key diff against a fresh snapshot.

### Guarantees a provider declares

| Capability | Values | Meaning |
|---|---|---|
| Ordering scope | per object, per key group, global, none | Order of changes the provider delivers. Per object is the most useful. |
| Position durability | replayable, consumed | Replayable: the provider can resume from any issued position (outbox sequence, log position, Kafka offset within retention). Consumed: a message is gone once acknowledged (classic RabbitMQ queue, SQS). |
| Snapshot consistency | consistent, approximate | Consistent: the snapshot and `snapshotMark` describe one point in time (a single repeatable-read transaction, or a watermark). Approximate: pages may mix times. |
| Delete signal | explicit, none | Whether deletes arrive as changes. |
| Snapshot available | yes, no | Whether the provider can produce a snapshot at all. |

### Capabilities a provider may lack, and what the starter does

| Missing | Effect | Starter behaviour |
|---|---|---|
| Snapshot | No initial load and no recovery from a lost stream. | Initial sync is refused for this source. The registration reports "live only", and the operator must provide a snapshot path. |
| Replayable position | A crash between a broker delivery and the Sequeless write can lose changes. | The starter acks only after its write. On any detected gap, or after a restart with unknown position, it runs a full snapshot resync for that source. |
| Consistent snapshot | Changes during the snapshot can be missed. | The starter records `snapshotMark`, replays changes from it after the snapshot, and runs a key diff for deletes. |
| Explicit deletes | Deletes do not arrive. | The starter runs a periodic key diff against a snapshot, and the type is flagged "deletes approximate" in the registration. |
| Per-object ordering | Versions arrive out of order. | No effect on correctness, because of full state and the version check. Lower versions are dropped and not held. |
| Monotonic version | Cannot dedupe safely. | Rejected. Starter does not invent a version. |

## DSL

The DSL declares which models sync, their source, relations and side effects. Three shapes were proposed. Each compiles to one api value, `SyncDeclaration`, which core consumes and which runs the D12 ordering. The source is open in all three: a `kind` string resolved by an adapter SPI.

### Candidate 1: annotations on classes (the baseline)

```java
@Entity
@SyncModel("order")
@SyncSideEffect(name = "notify", on = CREATED, webhook = "https://wh.example.com/orders", retry = 3)
class Order {
    @Id Long id;
    String status;
    @SyncChildren @OneToMany(mappedBy = "order", cascade = ALL)
    List<OrderLine> lines;
}

@SyncModel("shipment")
@SyncFrom(kind = "rabbit", address = "shipments")
record Shipment(
        @SyncField("$.tracking.number") String trackingNumber,
        @SyncRef(to = Order.class, optional = true) @SyncField("$.order_id") String orderId) {}
```

- Domain classes import `sync-api`. One source per class. The queue model must be a record with annotations, which is awkward but workable.
- Compile-time checked, least code for JPA, and the mapping sits next to the field.

### Candidate 2: fluent builder

```java
SyncDeclaration sync = Sync.declare()
    .model("order", JpaSource.of(Order.class))
        .children("order-line", OrderLine.class, Order::getLines)
        .sideEffect("notify", Event.CREATED, SideEffect.webhook("https://wh.example.com/orders").retry(3))
    .model("shipment", RabbitSource.queue("shipments", Shipment.class)
            .map(Shipment::trackingNumber, "$.tracking.number")
            .map(Shipment::orderId, "$.order_id"))
        .reference(Shipment::orderId, Order.class).optional()
    .build();
```

- Models stay plain. Method references are type-checked. A new source is a new factory in a new adapter, with no change to api.
- Most code. Sync rules sit away from the model.

### Candidate 3: declarative YAML source binding over plain POJOs

```yaml
sequeless:
  sync:
    models:
      order:
        source: { kind: jpa, type: com.example.Order }
        children:
          order-line: { type: com.example.OrderLine, accessor: lines }
        side-effects:
          notify: { on: created, webhook: "https://wh.example.com/orders", retry: 3 }
      shipment:
        source:
          kind: rabbit
          queue: shipments
          type: com.example.Shipment
          map: { trackingNumber: "$.tracking.number", orderId: "$.order_id" }
        references:
          orderId: { to: order, optional: true }
```

- Models have no sync imports. Spring is only in the binder, in autoconfig. A new source kind is an adapter that validates the keys it owns.
- No compile-time check. A typo in an accessor or a JSON path fails at startup.

### Choice: Candidate 3

Reasons, against the criteria:

- **Same model for JPA and queue.** Both sources are one `source` block on one `model`. Candidate 1 forces a different shape for queue records.
- **Temporal hidden.** The YAML has no Temporal terms. `retry` is an int that core maps to a Sequeless value.
- **Core free of Spring.** The YAML is read only in `sync-spring-boot-autoconfig`. Core sees `SyncDeclaration`.
- **Room for unknown sources.** A new kind is a new adapter owning its keys. The api does not change. Candidate 1 would need a new annotation for each kind.
- **User writes least, in total.** The domain model needs nothing. The YAML is about the same size as the annotations, and for queues it needs no Java.
- **Weakness accepted.** No compile-time check. Mitigation: the autoconfig validates every path, accessor and type at startup, and the startup check (D3) already fails fast. A user who wants compile-time checks can call `SyncDeclaration` directly, which is Candidate 2 in code, so the choice does not lock the design.

### Rejected

- **Candidate 1 as the only DSL.** It makes domain classes depend on `sync-api`, allows one source per class, and makes the queue path an annotated record. It is reasonable sugar for owned JPA entities later, if the team wants it, and it compiles to the same `SyncDeclaration`.
- **Candidate 2 as the only DSL.** Correct and typed, but the most code, and it needs a factory per adapter in Java. It stays as the programmatic form under Candidate 3, not as the primary surface.

Glossary flags: `sequeless-prototype/GLOSSARY.md` names the action "Side effect" and avoids "action". This document uses "side effect". The name "sync" for the starter may need review against the glossary.

## Changes to `docs/designs/sequeless-sync.md`

The baseline document needs these changes. Nothing else needs changing for this exploration.

1. **D7.** Replace "entity listeners write the outbox row" with "a JPA capture mechanism writes the outbox row in the same transaction; the mechanism is chosen by spike, since lifecycle callbacks may not use the EntityManager". Keep the rest of D7.
2. **D9.** Replace the version rule with "the version is a per-object counter that the source supplies, for JPA the `@Version` column incremented in the same transaction". Delete the root-lock text. Close open item 2 with the workflow serialisation answer.
3. **Outbox.** The starter's own outbox needs a `bigserial` position column, because the baseline relies on an ordered ID that does not exist in the store.
4. **D10.** State that payloads are full state. Otherwise the stale-replay rule is correct.
5. **Open item 3.** Stored version belongs in the workflow state or the mapping row. The provider contract needs the version in both, and the workflow state is the place for it.
6. **Open item 1.** The initial load is a provider snapshot with a `snapshotMark`. It does not need the old high-water design, which is not in git.
7. **Verified facts table.** Remove the row "Object version: highest committed outbox ID" if it is added there. Add the store version facts above.
8. **New decision D18 (DSL).** Declarations are YAML source bindings in `sequeless.sync.models`, bound to `SyncDeclaration` in autoconfig. Domain classes carry no sync imports. Annotations (Candidate 1) and the builder (Candidate 2) stay optional later forms.
9. **D16 module list.** `sync-api` holds `SyncDeclaration` and the `SourceSpec` SPI. Each source kind is an adapter module or a class in autoconfig, owning its YAML keys.

## Open questions only a person can settle

1. Which sources must be in v1? If only JPA, the provider contract can stay internal and the DSL can be simpler.
2. Is a JPA capture spike allowed to change D7 from entity listeners to Hibernate event listeners?
3. Is "live only" (no snapshot) acceptable for queue sources in v1, or must every source provide a snapshot?
4. Who owns property types? The ontology owns types and properties (`sequeless-prototype/GLOSSARY.md`), and the mappings in this document map source fields to properties without declaring their types.
5. Is the name "sync starter" acceptable against the glossary's vocabulary?
6. Subagent claims not re-verified in this exploration: the RabbitMQ, Kafka, SQS, JDBC, REST, file and S3 facts, the Debezium, Kafka Connect, Spring Cloud Stream and Modulith descriptions, and the DSL prior art. All of these are external, not verified in repo.
