# sequeless-prototype: automation sequences and contracts

Status date: 2026-12-12.
This document describes the prototype's automation flows as sequence diagrams and its port contracts. It is written in Simplified Technical English (ASD-STE100) style. Each sentence has one idea.
The source is the sequeless-prototype repository at commit 9b583ed. The text is written from code reading and from the prototype's design document docs/architecture/automation.md.
The released libraries are not in that repository. Their behaviour comes from the design document and from the method signatures of automation-api 0.1.1 and store-core 0.1.1.
No test was run. No application was started.

## 1. Terms

Use the terms of the system glossary, GLOSSARY.md in this repository.

- **Transition**: a move from one state to another state of an object.
- **Trigger**: the event that starts a transition. There are four kinds: user action, change, timer and external signal.
- **Outbox row**: one row that the Store writes in the same transaction as a change. The relay reads it later.
- **Relay**: the class `OutboxRelay`. It reads the outbox rows and sends them to the engine.
- **Engine**: the released automation library. It evaluates the triggers and runs the actions.
- **Action**: one step that a transition runs. The kinds are SetProperty, CreateObject, Webhook and Log.
- **Port**: a Java interface that one side owns and the other side implements or calls.
- **Adapter**: the class that implements a port with one technology.

## 2. Summary

- A transition starts in one of four ways. Each way has its own sequence.
- The Store writes the state move and one outbox row in one transaction.
- The relay reads the outbox row. It then sends the row to the engine.
- With no automation adapter, the relay does nothing. The rows stay in the outbox.
- The host implements two ports for the engine. The engine uses them to write and to read objects.

## 3. Sequences

Each case has its own diagram. Each diagram shows only the participants of that case.

### Case 1: A person starts a transition

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant API as ObjectsController
    participant TS as TransitionService
    participant DB as Store and outbox

    User->>API: POST .../transitions/activate
    API->>TS: fire the transition
    TS->>DB: commit the state move and one TransitionFired row
    TS-->>API: result
    API-->>User: response
```

The state move and the outbox row go into one transaction. No action runs in this request.

### Case 2: The relay runs with no adapter (the default)

```mermaid
sequenceDiagram
    autonumber
    participant Timer as Spring scheduler
    participant Relay as OutboxRelay
    participant DB as Store and outbox

    loop Each 1000 ms
        Timer->>Relay: pollOnce()
        Relay->>Relay: no AutomationPort exists
        Relay-->>Timer: return
    end
    Note over Relay,DB: The relay does not read the outbox. The rows stay there.
```

`application.yaml` does not set `sequeless.automation.adapter`. Thus the default run has no adapter.

### Case 3: The relay dispatches the actions of a transition

This case needs `sequeless.automation.adapter` set to `inprocess` or `temporal`.

```mermaid
sequenceDiagram
    autonumber
    participant Relay as OutboxRelay
    participant DB as Store and outbox
    participant Engine as AutomationPort
    participant Port as StoreCommandPort
    participant Hook as External webhook

    Relay->>DB: claimNext
    DB-->>Relay: TransitionFired row
    Relay->>Engine: ingest(scope, StoreEvent)
    Engine->>Port: action 1, createObject (kickoff Task)
    Port->>DB: commit the Task and one ObjectCreated row
    Engine->>Hook: action 2, Webhook POST
    Hook-->>Engine: 200
    Engine-->>Relay: done
    Relay->>DB: mark the row as done
```

The engine runs the actions in index order. The new `ObjectCreated` row starts Case 4 on a later tick.

### Case 4: A change trigger

```mermaid
sequenceDiagram
    autonumber
    participant Relay as OutboxRelay
    participant DB as Store and outbox
    participant Rec as DerivationRecomputer
    participant Engine as AutomationPort
    participant Read as ObjectReadPort
    participant Port as StoreCommandPort
    participant TS as TransitionService

    Relay->>DB: claimNext
    DB-->>Relay: ObjectUpdated row (a Task is closed)
    Relay->>Rec: recompute(scope, row)
    Rec->>DB: update openTaskCount on the Project
    Relay->>Engine: ingest(scope, StoreEvent)
    Engine->>Read: find(scope, projectId)
    Read-->>Engine: snapshot
    Engine->>Engine: evaluate the guard, openTaskCount == 0
    opt The guard is true
        Engine->>Port: fireTransition (autoClose)
        Port->>TS: fireAutomated
        TS->>DB: commit the state move and one TransitionFired row
    end
    Engine-->>Relay: done
    Relay->>DB: mark the row as done
```

The relay calculates the derived values before it calls the engine. Thus the guard reads the new value. `fireAutomated` does nothing if the state is out of date.

### Case 5: A timer trigger

```mermaid
sequenceDiagram
    autonumber
    participant Relay as OutboxRelay
    participant DB as Store and outbox
    participant Engine as AutomationPort
    participant Port as StoreCommandPort
    participant TS as TransitionService

    Relay->>DB: claimNext
    DB-->>Relay: TransitionFired row (the Project goes on hold)
    Relay->>Engine: ingest(scope, StoreEvent)
    Engine->>Engine: timersStartedBy, start a timer of 72 hours
    Engine-->>Relay: done
    Relay->>DB: mark the row as done

    Note over Engine: 72 hours go by

    Engine->>Engine: onTimerElapsed
    alt The Project is on hold
        Engine->>Port: fireTransition (expireHold)
        Port->>TS: fireAutomated
        TS->>DB: commit the state move and one TransitionFired row
    else The state changed
        Engine->>Engine: do nothing
    end
```

A move out of the state does not cancel the timer. The timer ends at its time and then finds that the state changed.

### Case 6: An external signal

```mermaid
sequenceDiagram
    autonumber
    participant Sys as External system
    participant API as ObjectsController
    participant TS as TransitionService
    participant DB as Store and outbox

    Sys->>API: POST .../signals/reopen
    API->>TS: signal(reopen)
    TS->>DB: commit the state move and one TransitionFired row
    API-->>Sys: 202 Accepted
```

The request applies the transition directly. The request ignores the body. The actions of the transition then run as in Case 3.

### Case 7: An action fails

```mermaid
sequenceDiagram
    autonumber
    participant Engine as AutomationPort
    participant Hook as External webhook
    participant Rec as AutomationFailureRecorder
    participant DB as Store and outbox

    Engine->>Hook: Webhook POST
    Hook-->>Engine: 500
    loop Until the retries are used
        Engine->>Hook: Webhook POST again
        Hook-->>Engine: 500
    end
    Engine->>Rec: record(failure)
    Rec->>DB: write one row to sq_automation_failure
```

The design document gives these retry counts. The in-process adapter tries 3 times. The Temporal adapter tries 5 times. The host adds the failure wrappers only with the Temporal adapter.

### Case 8: The dispatch fails

```mermaid
sequenceDiagram
    autonumber
    participant Relay as OutboxRelay
    participant DB as Store and outbox
    participant Engine as AutomationPort

    Relay->>DB: claimNext
    DB-->>Relay: row
    Relay->>Engine: ingest(scope, StoreEvent)
    Engine--xRelay: RuntimeException
    Relay->>Relay: write a log entry and stop this tick
    Note over Relay,DB: The subsequent tick claims the row again
    Note over DB: After three failed dispatches, the row becomes a dead letter
```

The dead letter rule comes from the design document and a code comment. The released Store library applies it. Recovery of a dead letter is manual.

## 4. Contracts

### 4.1 Dependencies

```mermaid
flowchart LR
    subgraph Host["sequeless-app (this repository)"]
        REST[REST controllers]
        Relay[OutboxRelay]
        Glue[Host adapters for automation]
    end

    subgraph Released["Released org.sequeless libraries"]
        Onto[ontology-core, ontology-jena-adapter]
        Contracts[schema-contract, behaviour-contract, automation-contract]
        Store[store-core, store-postgres-jsonb-adapter]
        Query[query-*]
        Expr[expression-api]
        AutoApi[automation-api]
        AutoCore[automation-core]
        AutoAd[automation-inprocess-adapter, automation-temporal-adapter]
    end

    subgraph Infra["Infrastructure"]
        PG[(Postgres)]
        Temporal[Temporal server]
    end

    REST -->|BusinessObjectService, TransitionService| Store
    REST -->|ObjectQueryService| Query
    Relay -->|OutboxPort, DerivationRecomputer| Store
    Relay -->|AutomationPort| AutoApi
    Glue -.->|implements StoreCommandPort, ObjectReadPort| AutoApi
    AutoCore -.->|implements TriggerEvaluator, ActionExecutor| AutoApi
    AutoAd -.->|implements AutomationPort| AutoApi
    AutoCore -->|AutomationSource| Contracts
    AutoCore -->|guards| Expr
    Onto -.->|implements the three sources| Contracts
    Store --> PG
    AutoAd -->|temporal adapter only| Temporal
    Store --> Kernel[kernel-identity, kernel-values]
    AutoApi --> Kernel
```

A solid arrow means "calls". A dotted arrow means "implements". The arrows inside the released libraries come from the design document, because their source is not in this repository.

### 4.2 Port signatures

```mermaid
classDiagram
    direction LR

    class AutomationPort {
        <<interface, automation-api>>
        +ingest(Scope, StoreEvent) void
    }
    class StoreCommandPort {
        <<interface, automation-api>>
        +setProperty(Scope, SetPropertyCommand) void
        +createObject(Scope, CreateObjectCommand) void
        +fireTransition(Scope, FireTransitionCommand) boolean
    }
    class ObjectReadPort {
        <<interface, automation-api>>
        +find(Scope, ObjectId) Optional~ObjectSnapshot~
    }
    class TriggerEvaluator {
        <<interface, automation-api>>
        +onChange(Scope, ObjectChangedEvent) void
        +onTimerElapsed(Scope, StoreEventRow) void
        +timersStartedBy(Scope, TransitionFiredEvent) List~ResolvedTimer~
    }
    class ActionExecutor {
        <<interface, automation-api>>
        +applyAction(Scope, StoreEventRow, Action, int) void
        +resolveWebhookAction(Scope, StoreEventRow, WebhookAction, int) ResolvedWebhookRequest
    }
    class OutboxPort {
        <<interface, store-core>>
        +claimNext(Set~String~, BiFunction) Optional~T~
    }
    class DerivationRecomputer {
        <<interface, store-core>>
        +recompute(Scope, OutboxEntry) void
    }
    class StoreFailureRecorder {
        <<label for store-core AutomationFailureRecorder>>
        +record(AutomationFailure) void
    }
    class AutomationFailureRecorder {
        <<interface, automation-api>>
    }

    class OutboxRelay {
        <<host>>
        +pollOnce() void
    }
    class BusinessObjectStoreCommandPort {
        <<host>>
    }
    class BusinessObjectReadPort {
        <<host>>
    }
    class FailureRecordingTriggerEvaluator {
        <<host, temporal only>>
    }
    class FailureRecordingActionExecutor {
        <<host, temporal only>>
    }
    class ReleasedAutomationFailureRecorderAdapter {
        <<host, temporal only>>
    }
    class Engine {
        <<released adapter>>
        inprocess or temporal
    }
    class StoreUseCases {
        <<released, store-core>>
        BusinessObjectService
        TransitionService
    }
    class ObjectQueryService {
        <<host use case>>
    }

    OutboxRelay ..> OutboxPort : claims rows
    OutboxRelay ..> DerivationRecomputer : recalculates
    OutboxRelay ..> AutomationPort : sends events
    OutboxRelay ..> StoreFailureRecorder : records bad rows

    Engine ..|> AutomationPort
    Engine ..> TriggerEvaluator : calls
    Engine ..> ActionExecutor : calls
    Engine ..> StoreCommandPort : writes
    Engine ..> ObjectReadPort : reads

    BusinessObjectStoreCommandPort ..|> StoreCommandPort
    BusinessObjectReadPort ..|> ObjectReadPort
    BusinessObjectStoreCommandPort ..> StoreUseCases : add, edit, fireAutomated
    BusinessObjectReadPort ..> ObjectQueryService : read

    FailureRecordingTriggerEvaluator ..|> TriggerEvaluator
    FailureRecordingActionExecutor ..|> ActionExecutor
    ReleasedAutomationFailureRecorderAdapter ..|> AutomationFailureRecorder
    ReleasedAutomationFailureRecorderAdapter ..> StoreFailureRecorder : delegates
```

The two failure recorder interfaces have the same simple name. One is in `org.sequeless.store.spi`. The other is in `org.sequeless.automation.api`. The diagram uses the label `StoreFailureRecorder` for the store interface.

### 4.3 What each contract promises

| Contract | Owner | Implemented by | Called by | Promise |
|---|---|---|---|---|
| `OutboxPort` | Store | `PostgresOutboxPort` (released) | `OutboxRelay` | Gives one unclaimed row of the requested types, or nothing. |
| `DerivationRecomputer` | Store | `DefaultDerivationRecomputer` (released) | `OutboxRelay` | Calculates the materialised values again for one outbox row. |
| `AutomationPort` | Automation | In-process or Temporal adapter (released) | `OutboxRelay` only | Accepts one Store event. An ArchUnit test enforces the single caller. |
| `TriggerEvaluator` | Automation | Default class in `automation-core` | The engine | Evaluates change triggers and timers. |
| `ActionExecutor` | Automation | Default class in `automation-core` | The engine | Does one action of a transition, by its index. |
| `StoreCommandPort` | Automation | `BusinessObjectStoreCommandPort` (host) | The engine | Writes through the Command use cases. `fireTransition` returns `false` when the move does not apply. |
| `ObjectReadPort` | Automation | `BusinessObjectReadPort` (host) | The engine | Returns a snapshot of one object, or nothing. |
| `AutomationFailureRecorder` (store) | Store | `PostgresAutomationFailureRecorder` (released) | `OutboxRelay`, host adapter | Writes one row to `sq_automation_failure`. |
| `AutomationSource`, `BehaviourSource`, `SchemaSource` | Ontology contracts | `JenaOntologyPort` (released; the documents do not confirm which interfaces it implements) | The engine and the host | Give the automation, behaviour and schema definitions from the ontology. |

### 4.4 Rules

- The side that needs a port owns it. The automation library owns `StoreCommandPort` and `ObjectReadPort`. The host implements them. Thus the automation library does not depend on the Store.
- The host calls the engine through `AutomationPort`. The engine calls the host through the two host ports.
- The property `sequeless.automation.adapter` selects the engine adapter. Without a value, no `AutomationPort` exists.
- The two host ports load in each run. They have no condition.
- The failure wrappers load only with `sequeless.automation.adapter=temporal`.
- The testkit in `store-testkit` covers two ports only: `AuthorizationPort` and `ValidationPort`. No testkit covers the automation ports.

## 5. Limits

- The released sources are not in this repository. The engine behaviour comes from the design document.
- The diagrams show the expected behaviour. No test in this session ran them.
- The dead letter rule and the retry counts come from the design document and code comments. They are not checked against the released source.
