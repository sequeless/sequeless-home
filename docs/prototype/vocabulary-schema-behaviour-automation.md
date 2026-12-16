# The `sq:` vocabulary and the Schema, Behaviour and Automation halves

This document describes how the `sq:` vocabulary shapes three read-only views of the ontology. The views are Schema, Behaviour and Automation. The text follows Simplified Technical English (ASD-STE100) style. The source is the prototype's vocabulary document, the vocabulary files in `sequeless-ontology`, the record types of the three contracts, and the prototype's reference ontology. The application was not run for this document.

## 1. Summary

- OWL describes what a type is. The `sq:` vocabulary describes how the application shows, indexes, enforces and runs the type.
- The Jena adapter reads each `sq:` term. It maps the term to one field of a snapshot record.
- There are three records: Schema, Behaviour and Automation. The core reads each record through its own read port.
- The core never sees a Jena type. It sees only the three records.

## 2. Where the terms go

The vocabulary terms are declared in two Turtle files. The files are `sq-schema.ttl` and `sq-behaviour.ttl`. Both files are in `ontology-jena-adapter/src/main/resources/ontology/` in `sequeless-ontology`.

The file that declares a term does not always set the record that receives it. For example, `sq:derivedBy` is declared in `sq-schema.ttl`. Its value goes into the Behaviour record.

```mermaid
flowchart TD
  F1["sq-schema.ttl"] --> VOC["SqVocabulary<br/>checks each sq: term"]
  F2["sq-behaviour.ttl"] --> VOC
  VOC --> MAP["SnapshotMapper<br/>maps each term to one field"]
  MAP --> SCH["Schema record"]
  MAP --> BEH["Behaviour record"]
  MAP --> AUT["Automation record"]
  SCH --> SS["SchemaSource"]
  BEH --> BS["BehaviourSource"]
  AUT --> AS["AutomationSource"]
  SS --> CORE["Core"]
  BS --> CORE
  AS --> CORE
```

The vocabulary class rejects a reserved term. A reserved term is a term for a later phase. For example, `sq:permission` is reserved for the authorisation phase. An ontology that uses a reserved term fails to load.

The three records have different fields:

```mermaid
classDiagram
  class Schema {
    +ontologyIri
    +versionIri
    +prefixes
    +types
  }
  class Behaviour {
    +ontologyVersion
    +stateMachines by type IRI
    +derivations by property IRI
  }
  class Automation {
    +ontologyVersion
    +transitionActions by TransitionRef
  }
  class TransitionRef {
    +stateMachineIri
    +fromStateIri
    +transitionName
  }
  Automation --> TransitionRef : keyed by
  Behaviour ..> TransitionRef : names the same transition
```

## 3. Effect on the Schema

The Schema record describes the types and their properties. The `sq:` terms set the display, search and query behaviour of each type and property. The core and the user interface use these fields. They do not change what an instance may contain. The validation shapes do that.

| Terms | Field in the Schema | Effect |
|---|---|---|
| `sq:label` | `label()` | The name that the user interface shows. It overrides `rdfs:label`. |
| `sq:displayOrder`, `sq:displayGroup`, `sq:hidden` | `DisplayHints` | The order, the group and the visibility of a type or property. |
| `sq:facet` | `facet()` | The property returns bucket counts in browse results. |
| `sq:indexed` | `indexed()` | The storage adds an index for the property. |
| `sq:searchable` | `searchable()` | The property takes part in full-text search. |
| `sq:readOnly` | `readOnly()` | The generic write API does not accept the property. |
| `sq:displayLabel` | `displayLabel()` | The property renders a reference to an instance of the type as text. |
| `sq:filterable`, `sq:sortable` | `filterable()`, `sortable()` | Whether the query side accepts the property as a filter or a sort key. |
| `sq:abstract` | `isAbstract()` | The type cannot be created directly. Only its subtypes can. |

Two rules apply to the query hints:

- An asserted hint overrides its default in either direction.
- The default for `sq:sortable` is `true` only when the cardinality maximum is exactly one.

The reference ontology shows the effect. The `Status` property sets `sq:facet true` and `sq:indexed true`. So the browse result can return counts for each status. The `Abstract` types `WorkItem` and `Deliverable` set `sq:abstract true`. So the application does not offer them for creation.

## 4. Effect on the Behaviour

The Behaviour record holds two kinds of data:

1. The state machine of each type.
2. The derivation rule of each derived property.

### 4.1 State machines

A type takes a state machine with `sq:appliesTo`. The machine has one initial state, a set of states and a set of transitions. Each transition has these terms:

- `sq:from` and `sq:to`. The states that the transition connects.
- `sq:trigger`. The reason that the transition can fire. The four legal values are `sq:UserAction`, `sq:OnChange`, `sq:Timer` and `sq:ExternalSignal`.
- `sq:guard` and `sq:guardMessage`. A JEXL condition and the message that the user sees when the condition fails.

The reference ontology defines a state machine for `ex:Project`. Its transitions show the trigger kinds:

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Active: activate, UserAction, guard self.owner != null
  Active --> OnHold: hold, UserAction
  OnHold --> Active: resume, UserAction
  Active --> Closed: close, UserAction
  OnHold --> Closed: expireHold, Timer after PT72H
```

A `sq:OnChange` transition can set `sq:watch`. The `sq:watch` term names the relationship that the transition observes. Without `sq:watch`, the transition watches only the object it is declared on. The `sq:Timer` trigger needs `sq:after`. The value is an ISO-8601 duration. A zero or negative duration fails to map. The `sq:ExternalSignal` trigger needs `sq:signalName`.

The behaviour code runs the guard in the core. The core calls the expression port. The guard does not run in the Jena adapter.

### 4.2 Derivation rules

A property takes a derivation rule with `sq:derivedBy`. The rule is either a `sq:Rollup` or a `sq:Plugin`. A rollup computes a value from related objects. Its terms are:

- `sq:function`: `count`, `sum`, `min`, `max` or `avg`.
- `sq:over`: the type of the related objects.
- `sq:via`: the relationship that links them to the owner.
- `sq:of`: the property that the function reads. `count` does not use it.
- `sq:filter`: an optional list of criteria. Each criterion has `sq:property`, `sq:operator` and `sq:value`.
- `sq:materialised`: `true` stores the value in the object. `false` computes it on read.

The reference ontology defines `ex:openTaskCount` on `ex:Project`. It counts the related tasks whose status is not `done`. The value is stored, so the query side can filter and sort on it.

```mermaid
flowchart LR
  P["Project"] -- "belongsToProject<br/>(sq:via)" --> T["Task objects<br/>(sq:over)"]
  T -- "filter: status ne done<br/>(sq:filter)" --> C["count<br/>(sq:function)"]
  C --> V["openTaskCount<br/>stored value<br/>(sq:materialised true)"]
```

A property with `sq:derivedBy` becomes read-only. A client cannot write the value. The snapshot sets this flag. The flag applies even when the ontology does not assert `sq:readOnly`.

The core runs the rule. The core recomputes a materialised rule when a related object changes. A plug-in rule cannot be materialised. The mapper rejects that combination.

## 5. Effect on the Automation

The Automation record holds the actions. It has one list of actions for each transition. The key is a `TransitionRef`. The reference is the state machine IRI, the from-state IRI and the transition name. The transition in the Behaviour record has the same reference. So an action list always belongs to one transition.

The actions are declared on the transition with `sq:action`. This term takes an ordered list. The order matters. An adapter runs the actions in list order, by index. The action kinds are:

| Kind | Terms | Effect |
|---|---|---|
| `sq:SetProperty` | `sq:property`, `sq:value` or `sq:expression` | Sets one property of the transitioning object. |
| `sq:CreateObject` | `sq:type`, `sq:properties` | Creates an object of the named type. The properties are `sq:PropertyAssignment` nodes. |
| `sq:Webhook` | `sq:url`, `sq:method`, `sq:body` | Sends an HTTP request. The URL and body are JXLT templates. |
| `sq:Log` | `sq:message` | Writes a log line. |

A value can be a literal or an expression. A `sq:expression` holds bare JEXL source. It has no `${}` marker. A `sq:url` or `sq:body` holds a template. Its `${expr}` parts are replaced with the results of the expressions.

```mermaid
flowchart TD
  TR["Transition: activate<br/>Draft to Active"] --> A1["Action 0: CreateObject<br/>type Task"]
  A1 --> PA["PropertyAssignment<br/>title = 'Kickoff: ' + self.title"]
  TR --> A2["Action 1: Webhook<br/>POST to a fixed URL"]
```

The actions do not read the live object. The `TransitionFired` row holds a snapshot of the object properties, taken when the transition fires. The adapter runs each action on that snapshot. A retry therefore gives the same result as the first attempt [automation.md §2].

The Automation record does not hold trigger or guard data. Those terms belong to the Behaviour record. The core decides whether the transition may fire. The automation adapter then runs the actions.

## 6. How the three halves work together

The following sequence shows one transition. The vocabulary sets each step.

```mermaid
sequenceDiagram
  participant C as Client
  participant B as Behaviour
  participant E as ExpressionPort
  participant S as ObjectStorePort
  participant A as Automation
  participant X as AutomationPort
  C->>B: Fire user-action transition
  B->>E: Evaluate sq:guard
  E-->>B: Pass
  B->>S: Commit new state and TransitionFired row
  S-->>X: Relay row
  X->>A: Read actions for TransitionRef
  A-->>X: Action list in order
  X->>X: Run each action by index
```

A change to one half can change another. For example, adding `sq:sortable false` to a property changes the Schema. The query side then rejects the sort. The Behaviour and Automation records do not change.

## 7. Checks at activation

The ontology is checked when it is activated. The checks come from the Jena adapter and the reasoner:

- A reserved term fails. The message names the phase that supports the term.
- An `sq:Timer` with a zero or negative duration fails.
- `sq:materialised true` on a `sq:Plugin` fails.
- `sq:function` and `sq:operator` values must be members of their fixed sets. The check runs at activation. RDFS cannot check the sets.
- A comparison operator (`sq:lt`, `sq:lte`, `sq:gt`, `sq:gte`) is allowed only on a number property.
- An inconsistent ontology fails for all three records.

The reasoner works on the type level only. Business object instances are not reasoned over.

### 7.1 A modelling hazard

Some terms have a union domain. An example is `sq:derivedBy`. Its domain is `sq:Rollup` or `sq:Plugin`. The vocabulary does not assert an `rdfs:domain` for these terms. The reason is that RDFS combines domain assertions by intersection, not by union. A rule-based reasoner would then infer that every subject has both types. The vocabulary notes describe this hazard. The vocabulary files do not assert an `rdfs:domain` for these terms, and a change must keep it that way.

## 8. Namespace

The prototype's reference ontology and its vocabulary document use `https://sequeless.dev/ns/meta#`.

The `sequeless-ontology` repository changed its shipped namespace to `https://sequeless.org/ns/meta#` in commit `b72d63d`. That commit went into `ontology-jena-adapter` 0.7.1 and `schema-contract` 0.3.1.

The prototype works today with the old namespace. The BOM `sequeless-bom` 0.10.0 pins `ontology-jena-adapter` 0.7.0 and `schema-contract` 0.3.0. These versions predate the change.

Upgrading to the newer releases without changing the prototype's ontology would break the `sq:` terms. The new vocabulary would not match the `.dev` IRIs. I did not run this case, so the exact failure is not known.

## 9. Limits

- The application was not run. The checks in section 7 come from the vocabulary document. They were not tested in this session.
- The vocabulary document describes the phases up to phase 6. Later changes may not appear in it.
- The local `sequeless-ontology` checkout is on another branch. The namespace facts in section 8 come from `origin/main`.

## Sources

- `sequeless-prototype`: `docs/architecture/sq-vocabulary.md`, `docs/architecture/automation.md`, `sequeless-app/src/main/resources/ontology/reference.ttl`, `pom.xml`
- `sequeless-ontology` (`origin/main`): `ontology-jena-adapter/src/main/resources/ontology/sq-schema.ttl`, `sq-behaviour.ttl`, `ontology-jena-adapter/src/main/java/org/sequeless/ontology/jena/internal/SqVocabulary.java`
- `sequeless-ontology` (local checkout, branch `docs/overview-cleanup-style`): `schema-contract/.../Schema.java`, `behaviour-contract/.../Behaviour.java`, `automation-contract/.../Automation.java`
- `sequeless-ontology` (`origin/main`): `automation-contract/.../TransitionRef.java`
- `sequeless-build` (tag `sequeless-bom-v0.10.0`): `sequeless-bom/pom.xml`, the pinned `ontology-jena-adapter` and `schema-contract` versions
