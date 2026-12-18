# Sequeless

Sequeless keeps the state of ontology-typed objects and answers queries over that state. And Sequeless reacts to data and events through automation that turns them into commands and side effects.

## Language

### Ontology and what is compiled from it

**Ontology**:
The authored OWL and SHACL source that defines a tenant's types, their rules and their automation.
_Avoid_: schema, model (when meaning the authored source)

**Ontology version**:
One numbered activation of a tenant's Ontology. The Schema and Behaviour compiled from it carry its number.
_Avoid_: revision, snapshot version

**Schema**:
The object types compiled from the active Ontology, with their properties, relationships and their query and display hints.
_Avoid_: meta-model, snapshot, compiled ontology

**Behaviour**:
The state machines, derivations and automation definitions compiled from the active Ontology.
_Avoid_: rules, workflow, meta-model

### Reading and changing state

**Browse**:
Asking for the set of objects of a type that match a filter, along with their facets, sort order and page.
_Avoid_: list, search (when meaning the whole operation)

**Read**:
Asking for one object by its identity.
_Avoid_: get, fetch

**Field**:
A property reached from an object type by a path. A Field also covers what the Query side lets you do with it: filter on it, facet it, search it or sort by it.
_Avoid_: facet (when meaning something you can query), queryable property

**Facet**:
The breakdown of one Field's values, with a count for each, across the objects that match a Browse.
_Avoid_: aggregation, bucket list

**Facet bucket**:
One value of a Facet and the number of matching objects that have it.
_Avoid_: facet value, count

**Object view**:
What a Browse or a Read returns for one object: its identity, type, tenant, property values, version, state, audit, and whether it is deleted. The Query side presents them that way.
_Avoid_: business object (when meaning what a Read returns), record, row

**Store**:
A place where Sequeless keeps the state of objects. Only Store Commands change it. The Query side reads it but never changes it.
_Avoid_: database, persistence

**Query side**:
Everything that answers a Browse or a Read over a Store. It never changes a Store.
_Avoid_: read model (unless meaning a stored projection), BR

**Command**:
A request sent to one target, asking it to do something; the target can accept or reject it. Each kind of Command is named after its target. Examples are a Store Command or a Command to a tasking service to mark a task done.
_Avoid_: message, request (when meaning a Command)

**Store Command**:
A Command to a Store: add, edit or delete an object, or fire a transition. It is the only way a caller changes an object. The Store also recomputes derived values itself, after a commit, without a Store Command.
_Avoid_: mutation, write, update request

**Command side**:
Everything that accepts Store Commands and changes a Store. A Store has a Command side and a Query side.
_Avoid_: Store Command side, write model, EAD

### API

**Discovery surface**:
The entry point, the ApiDocumentation and the Discovery link together.
_Avoid_: discovery endpoint, API root

**Operation**:
One hydra:Operation that an ApiDocumentation lists, named by its api:name, with the method and the expected and returned classes.
_Avoid_: endpoint, resource

**Type descriptor**:
The description of one object type the API serves: its properties and flags, and its state machine with guards, guard messages and Side effects. It is the Schema and the Behaviour of one type in one response.
_Avoid_: type metadata, meta-model

**Reference**:
A relationship value shown with the id, the type and the display label of the object it points to. A reader needs no second Read.
_Avoid_: link, foreign key

**Context document**:
The JSON-LD context of one object type. It maps each property short name to its property IRI, so a response body reads as RDF.
_Avoid_: schema (when meaning the context), mapping file

**Vocabulary catalogue**:
The terms an Ontology author may use, with a label for each. These cover datatypes, property flags, trigger kinds, Side effect kinds, derivations and criterion operators.
_Avoid_: reference data, enum list

### Automation

**Observable**:
An Observable is a named stream of Domain events that all share one Event type. An Integration flow, a Store (its Store events), or combining other Observables produces it.
_Avoid_: stream, feed, topic

**Domain event**:
A record of something that happened, shaped by an Event type. Every item in an Observable is a Domain event.
_Avoid_: message

**Store event**:
The kind of Domain event a Store produces when it accepts a Store Command: an object created, edited or deleted, or a transition fired. It carries the Ontology version it was committed under.
_Avoid_: fact, change event

**Event type**:
The ontology-defined shape that every event in an Observable conforms to.
_Avoid_: event schema, message type

**Source**:
Something outside Sequeless that an Integration flow connects to, such as a webhook sender, a polled API or another database.
_Avoid_: event source, data source

**Integration flow**:
A definition that connects to something outside Sequeless and turns what it receives into an Observable.
_Avoid_: connector, pipeline, sync

**Side effect**:
An action automation does in reaction to an event: sending a Command to a Store or to something outside Sequeless. Examples of something outside Sequeless are a webhook or a remote service. Store events are not Side effects; they feed Observables.
_Avoid_: action, external call

**Run**:
One recorded outcome of a fired transition: FIRED, or FAILED when an automated action fails after its retries. A transition fired by a user action also has a Run. A Run comes from what the Store already records, so a guard refusal and a stale timer leave no Run.
_Avoid_: execution, job, history entry

**Dry run**:
A check that reports what would happen and changes nothing. A transition dry run evaluates the guard and reports the Side effects, without running them. An Ontology dry run builds and checks a document without making it the active Ontology version.
_Avoid_: preview, simulation, test run

### Expressions

**Expression**:
A small formula authored in the Ontology that produces one value. Examples are a transition guard or the value a Side effect assigns to a property.
_Avoid_: script, rule (when meaning an Expression)

**Template**:
Authored text with Expressions embedded in it, rendered into one output of a declared format (plain text, a URL or JSON). Examples are a webhook body or a log message.
_Avoid_: expression (when meaning text with embedded Expressions), format string

**Signature**:
The names an Expression or Template can refer to at the place it is authored. Examples are the object that is changed and the acting principal for a guard.
_Avoid_: context, scope, bindings (when meaning what may be referred to)

**Dialect**:
The versioned definition of what Expressions and Templates can say and what they mean. Each Ontology version declares exactly one.
_Avoid_: language version, JEXL version
