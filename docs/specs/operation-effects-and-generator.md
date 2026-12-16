# Specification: operation effects and the ontology generator

- Status: proposed.
- Repositories: sequeless-home. The owning repository is an open item.
- Language: this specification uses ASD-STE100 Simplified Technical English. Technical names stay as they are.
- Source: this design came from a design discussion. It is not based on code. Nobody ran a build, a test or a server for this specification. The base commit is `1d31c78` on `main`.

## Goal

Make a generator that writes the repeated code for a module. The developer describes the domain in an ontology. The developer then writes only the operation logic and the adapters. The layout follows `docs/agents/design-preferences.md`.

When the work is complete, these conditions are true:

- The generator reads an ontology and writes port interfaces, wiring, outbox code and test fakes.
- Each operation states its effects from a fixed vocabulary.
- The generator rejects an operation that states fewer effects than its callees need.
- The build fails when an operation imports a database or network client.

## Reasons

- The ontology cannot express every rule. Developers need an escape hatch.
- An unchecked function can reach a database or an external service. Nobody sees the call.
- A crash between an external call and its record can repeat or lose work.

## Decisions

1. An operation is a stateless function. It gets its inputs as arguments. It returns its outputs.
2. An operation states each effect that it can cause. An operation with no effects is pure.
3. The generator gives an operation only the ports that it states.
4. The generator computes the effects of each operation through its callees. It rejects a stated set that is smaller than the computed set.
5. EXTERNAL_CALL and MESSAGE_SEND need an idempotency key.
6. A DB_WRITE or EXTERNAL_CALL that changes money or stock needs a compensation.
7. A message leaves the system only after the transaction commits. The message goes through the outbox.
8. A database write and its outbox row use one transaction.

## Effect vocabulary

The first version has six terms. Add a term only when a real case needs it.

| Term | Meaning | Extra fields |
|---|---|---|
| DB_READ | Reads from a store | Entity |
| DB_WRITE | Writes to a store | Entity, compensation or none |
| EXTERNAL_CALL | Calls a service outside the system | Port, idempotency key, compensation or none |
| MESSAGE_SEND | Sends an email, text or push message | Port, idempotency key |
| EVENT_EMIT | Publishes a domain event | Event |
| NONDETERMINISM | Reads the clock or random values | None |

Each extra field names a declared entity, port or event. The generator rejects any other name.

This example uses a YAML sketch. The authoring format is an open item.

```yaml
operation: place_order
effects:
  - DB_READ: Customer
  - DB_WRITE: Order
    compensation: cancel_order
  - EXTERNAL_CALL: payment_gateway
    idempotency_key: order_id
    compensation: refund_payment
  - EVENT_EMIT: order_placed
```

## Generated output

The first version generates these items:

- One port interface for each port.
- Wiring that gives each operation only its stated ports.
- An outbox table and a worker that sends the outbox rows.
- A test fake for each stated port.

Controllers, DTOs and validation are out of scope for the first version.

## Enforcement

The design uses three checks:

1. **Capability passing.** The generator gives each operation only its stated ports. An undeclared port is not available.
2. **Lint rule.** The build fails when an operation module imports a database or network client.
3. **Call-chain check.** The generator computes effects through callees. It rejects a stated set that is smaller than the computed set.

A runtime sandbox is out of scope for the first version.

## Steps

1. Accept or reject this specification.
2. Record each accepted decision as an ADR in `docs/adr/` of the owning repository.
3. Write the effect checks as a separate module, with tests.
4. Build the outbox generator.
5. Add the generator for ports, wiring and fakes.

## Checks

- The effect check rejects an operation that calls a port it does not state.
- The effect check rejects a stated set that is smaller than the computed set.
- The effect check rejects an EXTERNAL_CALL that has no idempotency key.
- A test that forces a failure shows that a database write and its outbox row either both commit or neither does.

## Out of scope

- A workflow engine, such as Temporal.
- Sagas for effects other than money and stock.
- A runtime sandbox.
- Controllers, DTOs and validation.

## Open items for the owner

1. `GLOSSARY.md` defines Side effect as an automation action. This specification uses effect for a declared property of an operation. Decide whether these are one concept or two terms.
2. `GLOSSARY.md` defines Ontology as authored OWL and SHACL. The YAML example does not match that definition. Decide the authoring format.
3. Confirm that Command in this specification matches the Command term in `GLOSSARY.md`.
4. Choose the target language and database. The lint rule and the outbox depend on them.
5. Choose the owning repository: sequeless-ontology, sequeless-store, or a new repository.
6. Decide who writes a compensation: the developer, or the generator from a declared pair.
