# MCP tool spec for the ontology-backed object store

- Status: proposed
- Date: 2026-12-09

This spec defines the tools that a Sequeless MCP server exposes to an agent. The tools make the agent ask the ontology instead of guessing. Each tool tells the agent what the world looks like, what follows from it, or what a change would break.

The MCP server is its own adapter module. It calls the existing ports of the Sequeless repos and holds no domain logic. See `docs/agents/design-preferences.md`.

## Design principles

- **Eleven tools.** Agents choose better from a short list. A new need extends an existing tool with a parameter or an operation before it adds a tool.
- **One write path.** Every change, including firing a transition, goes through one change set. Every change set runs the same checks as the dry run. There is no unchecked path.
- **Readable output.** Return compact text or JSON summaries. Offer Turtle only behind an explicit `format` option.
- **Errors teach.** A refusal names the axiom, shape, guard or policy that failed and suggests a fix.
- **The open world is visible.** Answers separate true, false and unknown. Missing data never reads as "no".
- **Read tools are safe.** Mark them read-only so a client can approve them automatically. Writes need approval.

## The tools

| Group | Tool | Kind | Purpose |
| --- | --- | --- | --- |
| Schema | `search_schema` | Read | Find classes, properties and actions by keyword |
| Schema | `describe_class` | Read | One class: properties, constraints, actions, and how it relates to another class |
| Data | `find_objects` | Read | Filter and page through objects |
| Data | `get_object` | Read | One object, its values, and the transitions available from its state |
| Reasoning | `check_entailment` | Read | Entailed, contradicted or unknown, with the justification or the missing facts |
| Reasoning | `test_hypotheses` | Read | Which guesses are consistent and explain an observation |
| Change | `validate_change` | Read | Dry run of a change set |
| Change | `apply_change` | Write | Validate and commit a change set |
| Change | `revert_change` | Write | Undo a committed change set |
| Planning | `suggest` | Read | Plan toward a goal and return a suggestion, unsaved |
| Planning | `accept_suggestion` | Write | Turn a suggestion into stored tasks |

The planning tools are specified in `next-action-suggestion-spec.md`. This spec covers the rest.

## Resources

Resources give the agent the big picture once, at the start of a session.

| Resource URI | Contents | Size target |
| --- | --- | --- |
| `ontology://schema/summary` | Top-level classes, key properties, disjointness, and a one-line definition of each | Under 2,000 tokens |
| `ontology://schema/conventions` | Naming rules, ID format and reused vocabularies | Under 500 tokens |
| `ontology://shapes/summary` | The SHACL rules in plain words, such as "every Order has exactly one Customer" | Under 1,500 tokens |

Regenerate the summaries when the ontology version changes. Stamp each summary with that version.

## Schema tools

### `search_schema`

- **Inputs:** `query`, `kind` (`class`, `property`, `action` or `any`), `limit` (default 10).
- **Returns:** matches with IRI, label, kind, a one-line definition and a score. The search also covers `rdfs:label` and `skos:altLabel`.

### `describe_class`

- **Inputs:** `class`, `include_inherited` (default true), and an optional `related_to` class.
- **Returns:** the definition, parent and child classes, disjoint classes, and each property with its range, cardinality and SHACL requirement. It lists the actions the class supports and its instance count. Inherited items name the class they come from.
- **With `related_to`:** it also returns the shortest property paths to that class, such as `Order -> placedBy -> Customer`, and whether the classes are disjoint or one subsumes the other.

## Data tools

### `find_objects`

- **Inputs:** `class`, `where` (a filter expression, including paths such as `placedBy.name`), `include_inferred` (default true), `limit`, `cursor`.
- **Returns:** matching objects with their key properties. Each value is flagged `asserted` or `inferred`.
- **Example:** the tasks assigned to the caller are `find_objects(class: sq:Task, where: "assignee = $me")`.

### `get_object`

- **Inputs:** `id`, `depth` (default 1).
- **Returns:** the asserted and inferred types and values of one object, and its version. For an object with a state machine, it also returns each transition from the current state: whether its guard and hard policies pass, the reason when they do not, the trigger kind, and whether the caller may fire it.

## Reasoning tools

These tools write nothing. They answer over the ontology with the open world assumption.

### `check_entailment`

- **Inputs:** one statement, as a triple or a class membership, and `explain` (default false).
- **Returns:** `entailed`, `contradicted` or `unknown`.
    - With `explain: true`, an entailed or contradicted answer comes with its justification: the minimal set of axioms and facts behind it, in plain words with IRIs.
    - An `unknown` answer always lists the facts that are missing for a definite answer, such as "`Order-42` has no asserted `placedBy`, and SHACL requires one".

### `test_hypotheses`

- **Inputs:** an `observation` and up to 10 `hypotheses`. Each hypothesis is a small set of facts.
- **Returns, for each hypothesis:**
    - `consistent`: whether it adds no contradiction, with the justification when it does.
    - `explains`: whether the ontology and the hypothesis entail the observation.
    - `size`: the number of new facts, so the agent can prefer minimal explanations.
    - `distinguishing_checks`: facts true under this hypothesis but not the others. These tell the agent what to look up next.

## Change tools

### The change set

A change set is an ordered list of operations, applied atomically.

| Operation | Meaning |
| --- | --- |
| `create` | Create an object of a type, with values |
| `set` | Set or clear property values on an object |
| `fire` | Fire a named transition on an object, with optional signal data |
| `delete` | Delete an object |

Each operation that targets an existing object carries its `expected_version`. An object with a state machine changes state only through `fire`. A `set` on its state property is refused with `use_transition`.

### Checks

Every change set, in `validate_change` and in `apply_change`, runs the same checks:

- SHACL shapes: required properties, cardinality and value types.
- OWL consistency: disjointness, domains, ranges and functional properties.
- For `fire`: the transition's from state, its guard, the hard policies on it, and whether the caller may fire it.

### `validate_change` (read-only)

- **Inputs:** a change set.
- **Returns:** `valid` or a list of violations. It also returns the new inferences the change would cause, and for each `fire`, the effects the transition would have. An unexpected inference often reveals a modelling mistake.

### `apply_change` (write)

- **Inputs:** a change set.
- **Behaviour:** runs the checks and commits only when they pass. A `fire` goes through the store's `TransitionService`, so its actions run through the outbox as usual.
- **Returns:** the new versions, the created IDs and a change ID.

### `revert_change` (write)

- **Inputs:** a change ID.
- **Returns:** the inverse change set, or a conflict when later changes depend on it. A fired transition is reverted only where the state machine has a transition back, and actions that already ran outside Sequeless, such as webhooks, are not undone. The reply says so.

Schema changes stay out of these tools at first. The agent proposes them as text for a person to review.

## Error format

Every violation uses one shape:

```json
{
  "code": "disjoint_violation",
  "message": "Shopify cannot be both a Person and a Company. These classes are disjoint.",
  "subject": "ex:Shopify",
  "source": "ex:Person owl:disjointWith ex:Company",
  "caused_by": ["ex:Ben ex:worksFor ex:Shopify", "ex:worksFor rdfs:range ex:Person"],
  "suggestion": "Check the range of worksFor. It may be meant as Company."
}
```

The first codes are `disjoint_violation`, `domain_range_violation`, `cardinality_violation`, `missing_required`, `datatype_mismatch`, `unknown_term`, `unsatisfiable_class`, `guard_failed`, `policy_denied`, `not_permitted`, `use_transition` and `version_conflict`.

## Two languages, on purpose

- **Statements**, as triples, are for the reasoning tools. They ask what follows from the ontology, with the open world assumption.
- **Filter expressions**, in the sequeless-filter DSL, are for data, goals and policies. They test stored objects as they are, so a missing value is simply absent.

`find_objects`, goals, hard policies and task objectives use filter expressions. `check_entailment` and `test_hypotheses` use statements.

## The agent loop

1. The LLM proposes a few explanations.
2. `test_hypotheses` drops the ones the ontology rules out.
3. `find_objects` or `get_object` looks up the fact that separates the survivors.
4. `apply_change` records the result, with `set` for plain values or `fire` for a state change.
5. The loop repeats until one explanation is left.

## Mapping to the Sequeless repos

| Tool | Backing repo and port | Status |
| --- | --- | --- |
| `search_schema`, `describe_class` | sequeless-ontology: `SchemaSource`, `BehaviourSource` | Mostly present. Search, paths and actions are new. |
| `find_objects` | sequeless-query: `QueryService` browse, sequeless-filter | Present. Inferred values are not flagged. |
| `get_object` | sequeless-query: read; sequeless-store: `StateMachineInterpreter.availableTransitions` | Reading is present. Availability is not a public API yet. |
| `check_entailment`, `test_hypotheses` | sequeless-knowledge: a new reasoning port | Missing. |
| `validate_change`, `apply_change` | sequeless-store: validation, `BusinessObjectService`, `TransitionService`; sequeless-ontology: `ShapeValidationPort` | SHACL per object and firing are present. Multi-operation change sets, OWL checks and inference reports are missing. |
| `revert_change` | sequeless-store | Missing. |
| `suggest`, `accept_suggestion` | See the next-action suggestion spec | Missing. |

### Gaps

- **No reasoning over stored objects.** The Jena reasoner (OWL, RDFS or none) runs over type definitions only.
- **No justifications.** `ShapeViolation` carries a property IRI and a message, with no axioms behind it. Jena derivation logging could supply them.
- **No multi-operation change set.** The store writes one object or fires one transition per call.
- **Schema changes are not checked against data.** `OntologyAdministration.validate` checks the new document alone, not its effect on stored objects.
- **Knowledge is retrieval plus an LLM.** `AnswerQuestion` browses one page of up to 500 objects and asks the model. `InferencePort` returns a plain `String`.

### Proposed direction

Add a read-only reasoning port to sequeless-knowledge, with a Jena adapter. Entailment checks and hypothesis tests write nothing, so they fit its ADR 0001. The LLM proposes hypotheses through `InferencePort`, and the reasoning port decides which survive.

## Implementation notes

- **Reasoner:** use OWL RL with materialization for fast reads. Use a full DL reasoner only for justifications and `validate_change`, on the neighbourhood of the change.
- **SHACL:** validate the neighbourhood of the change, not the whole graph.
- **Time limits:** cap reasoning time per call. Return `unknown` with a note when the cap is hit.
- **Annotations:** mark read tools `readOnlyHint: true`.
- **Testing:** turn the competency questions into evaluation tasks for the agent.

## Deferred

- **`query_sparql`.** Objects live in PostgreSQL, so the tool needs an RDF view or query rewriting. That is its own decision.
- **Schema change tools.** The impact check of a new ontology against stored objects comes after tracks D and E.

## Parallel implementation tracks

One short contracts track lands first. After it, the tracks run in parallel, each in its own repo. Each track builds against fakes of the others. Integration swaps a fake for the real port.

| Track | Repo | Delivers | Real dependency later |
| --- | --- | --- | --- |
| 0. Contracts | sequeless-home, then sequeless-mcp | Tool input and output schemas, the error format, the change set and statement types, the `ReasoningPort` interface, and a fake for each port | None |
| A. MCP server | A new `sequeless-mcp` adapter repo | Transport, tool registry, resources, annotations, and wiring to ports by configuration. It hosts every tool in both specs | Swaps fakes for the real ports as they land |
| B. Schema | sequeless-ontology | `search_schema`, `describe_class`, and disjointness, definitions and paths in `SchemaSource` | Track P7 of the next-action spec for actions |
| C. Data | sequeless-query | `find_objects`, `get_object`, with values flagged as asserted only | Track E for inferred values; track P1 of the next-action spec for available transitions |
| D. Change | sequeless-store, sequeless-ontology | Change sets with `create`, `set`, `fire` and `delete`, SHACL checks, `validate_change`, `apply_change`, `revert_change` | Track E for OWL checks and the new-inference report; P3 for hard policies |
| E. Reasoning | sequeless-knowledge | A new ADR, the `ReasoningPort` with a Jena adapter, and `check_entailment` with justifications and missing facts | None |
| F. Hypotheses | sequeless-knowledge | `test_hypotheses` | Track E |
| G. Evaluation | sequeless-mcp | Competency questions as agent evaluation tasks, and contract tests for every port | Runs against each track as it lands |

The planning tracks, P0 to P10, are in the next-action suggestion spec. They share Track 0's error format and change set, and their tools register in Track A.

### Rules that keep the tracks independent

- **Contracts freeze after Track 0.** A change to a tool schema or a port needs an ADR in that repo, and every track is told.
- **Every port ships a fake and a contract test** in its testkit module, as the Sequeless repos already do. Tracks build and test against the fake.
- **Real dependencies are additive.** Tracks C, D and F start with what they can do alone. They gain features when Track E lands. No track waits on Track E to ship a first version.

### Order of merging

1. Track 0 merges.
2. Tracks A, B, C, D, E and G start together. Track F starts with the fake reasoning port.
3. The first working agent uses Track A with B, C and D. It can learn the schema, read objects, and make validated writes and transitions.
4. Track E lands. Track F and the inference parts of C and D then switch to the real reasoning port.
