# MCP tool spec for the ontology-backed object store

- Status: proposed
- Date: 2026-12-09

This spec defines the tools that a Sequeless MCP server exposes to an agent. The tools make the agent ask the ontology instead of guessing. Each tool tells the agent what the world looks like, what follows from it, or what a change would break.

The MCP server is its own adapter module. It calls the existing ports of the Sequeless repos and holds no domain logic. See `docs/agents/design-preferences.md`.

## Design principles

- **Small menu, clear names.** Expose 10 to 12 tools. Agents choose better from a short list.
- **Readable output.** Return compact text or JSON summaries. Offer Turtle only behind an explicit `format` option.
- **Every write is validated.** Writes run the same checks as the dry run. There is no unchecked path.
- **Errors teach.** A refusal names the axiom or shape that failed and suggests a fix.
- **The open world is visible.** Answers separate true, false and unknown. Missing data never reads as "no".
- **Read tools are safe.** Mark them read-only so a client can approve them automatically. Writes need approval.

## Resources

Resources give the agent the big picture once, at the start of a session.

| Resource URI | Contents | Size target |
| --- | --- | --- |
| `ontology://schema/summary` | Top-level classes, key properties, disjointness, and a one-line definition of each | Under 2,000 tokens |
| `ontology://schema/conventions` | Naming rules, ID format and reused vocabularies | Under 500 tokens |
| `ontology://shapes/summary` | The SHACL rules in plain words, such as "every Order has exactly one Customer" | Under 1,500 tokens |
| `ontology://class/{name}` | The same content as `describe_class` | One class |

Regenerate the summaries when the ontology version changes. Stamp each summary with that version.

## Schema discovery tools

These tools are read-only.

### `search_schema`

Finds classes and properties by keyword.

- **Inputs:** `query`, `kind` (`class`, `property` or `any`), `limit` (default 10).
- **Returns:** matches with IRI, label, kind, a one-line definition and a score. The search also covers `rdfs:label` and `skos:altLabel`.

### `describe_class`

- **Inputs:** `class`, `include_inherited` (default true).
- **Returns:** the definition, parent and child classes, disjoint classes, and each property with its range, cardinality and SHACL requirement. It also returns the instance count. Inherited properties name the class they come from.

### `relate_classes`

- **Inputs:** `from`, `to`, `max_hops` (default 3).
- **Returns:** the shortest property paths between the classes, such as `Order -> placedBy -> Customer`. It also says whether they are disjoint or one subsumes the other.

## Query and inference tools

These tools are read-only.

### `find_objects`

- **Inputs:** `class`, `where` (property filters, including paths such as `placedBy.name`), `include_inferred` (default true), `limit`, `cursor`.
- **Returns:** matching objects with their key properties. Each value is flagged `asserted` or `inferred`.

### `get_object`

- **Inputs:** `id`, `depth` (default 1).
- **Returns:** the asserted and inferred types and properties of one object.

### `query_sparql`

- **Inputs:** `query`, `reasoning` (on or off), `timeout_ms`.
- **Guardrails:** SELECT, ASK and CONSTRUCT only, a row limit, and parse errors with the line and a hint.

### `check_entailment`

- **Inputs:** one statement, as a triple or a class membership.
- **Returns:** `entailed`, `contradicted` or `unknown`.

### `explain`

- **Inputs:** an entailed statement or a contradiction.
- **Returns:** the justification, which is the minimal set of axioms and facts behind it, in plain words with IRIs.

## Validation and write tools

### `validate_change` (read-only)

- **Inputs:** a change set of `add` and `remove` operations on objects, types and property values.
- **Checks:** OWL consistency (disjointness, domains, ranges, functional properties) and SHACL shapes (required properties, cardinality, value types).
- **Returns:** `valid` or a list of violations. It also returns the new inferences the change would cause. An unexpected inference often reveals a modelling mistake.

### `apply_change` (write)

- **Inputs:** the same change set, and an optional `expected_version` for optimistic locking.
- **Behaviour:** runs the full validation first and commits only when it passes. The change set is atomic.
- **Returns:** the new version, the created IDs and a change ID.

### `revert_change` (write)

- **Inputs:** a change ID.
- **Returns:** the inverse change set, or a conflict when later changes depend on it.

### `list_available_actions` and `fire_transition`

Objects with a state machine change state through transitions, not plain writes. `list_available_actions` (read-only) returns each transition from the current state, whether its guard passes, and why not. `fire_transition` (write) calls the store's `TransitionService.fire` with the expected version. The next-action suggestion spec (`next-action-suggestion-spec.md`) covers both.

Schema changes stay out of these tools at first. The agent proposes them as text for a person to review.

## Hypothesis tools

These tools let the agent test what might be true without saving anything. The LLM proposes, and the ontology decides. Both tools are read-only.

### `test_hypotheses`

- **Inputs:** an `observation` and up to 10 `hypotheses`. Each hypothesis is a small set of facts.
- **Returns, for each hypothesis:**
    - `consistent`: whether it adds no contradiction, with the justification when it does.
    - `explains`: whether the ontology and the hypothesis entail the observation.
    - `size`: the number of new facts, so the agent can prefer minimal explanations.
    - `distinguishing_checks`: facts true under this hypothesis but not the others. These tell the agent what to look up next.

### `list_unknowns`

- **Inputs:** a question, as a `find_objects` call or an entailment check.
- **Returns:** the facts that are missing for a definite answer, such as "`Order-42` has no asserted `placedBy`, and SHACL requires one".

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

The first codes are `disjoint_violation`, `domain_range_violation`, `cardinality_violation`, `missing_required`, `datatype_mismatch`, `unknown_term` and `unsatisfiable_class`.

## The agent loop

1. The LLM proposes a few explanations.
2. `test_hypotheses` drops the ones the ontology rules out.
3. `find_objects` looks up the fact that separates the survivors.
4. `apply_change` records the result.
5. The loop repeats until one explanation is left.

## Mapping to the Sequeless repos

| Tool | Backing repo and port | Status |
| --- | --- | --- |
| `search_schema`, `describe_class`, `relate_classes` | sequeless-ontology: `SchemaSource` | Mostly present. Search and path finding are new. |
| `find_objects`, `get_object` | sequeless-query: `QueryService` browse and read | Present. Inferred values are not flagged. |
| `query_sparql` | None | Missing. Objects live in PostgreSQL, not an RDF store. |
| `validate_change` | sequeless-ontology: `ShapeValidationPort`; sequeless-store: validation | SHACL per object is present. OWL checks and inference reports are missing. |
| `list_available_actions`, `fire_transition` | sequeless-store: `StateMachineInterpreter.availableTransitions`, `TransitionService` | Firing is present. Availability is not a public API yet. |
| `apply_change`, `revert_change` | sequeless-store: command side and outbox | Writes are present. Revert is new. |
| `check_entailment`, `explain` | sequeless-knowledge: a new reasoning port | Missing. |
| `test_hypotheses`, `list_unknowns` | sequeless-knowledge: a new reasoning port | Missing. |

### Gaps

- **No reasoning over stored objects.** The Jena reasoner (OWL, RDFS or none) runs over type definitions only.
- **No justifications.** `ShapeViolation` carries a property IRI and a message, with no axioms behind it. Jena derivation logging could supply them.
- **Schema changes are not checked against data.** `OntologyAdministration.validate` checks the new document alone, not its effect on stored objects.
- **Knowledge is retrieval plus an LLM.** `AnswerQuestion` browses one page of up to 500 objects and asks the model. `InferencePort` returns a plain `String`.

### Proposed direction

Add a read-only reasoning port to sequeless-knowledge, with a Jena adapter. Entailment checks and hypothesis tests write nothing, so they fit its ADR 0001. The LLM proposes hypotheses through `InferencePort`, and the reasoning port decides which survive.

## Implementation notes

- **Reasoner:** use OWL RL with materialization for fast reads. Use a full DL reasoner only for `explain` and `validate_change`, on the neighbourhood of the change.
- **SHACL:** validate the neighbourhood of the change, not the whole graph.
- **Time limits:** cap reasoning time per call. Return `unknown` with a note when the cap is hit.
- **Annotations:** mark read tools `readOnlyHint: true`.
- **Testing:** turn the competency questions into evaluation tasks for the agent.

## Parallel implementation tracks

One short contracts track lands first. After it, six tracks run in parallel, each in its own repo. Each track builds against fakes of the others. Integration swaps a fake for the real port.

| Track | Repo | Delivers | Needs to start | Real dependency later |
| --- | --- | --- | --- | --- |
| 0. Contracts | sequeless-home, then a new MCP repo | Tool input and output schemas, the error format, the `ChangeSet` and `Statement` types, the `ReasoningPort` interface, and a fake for each port | Nothing | None |
| A. MCP server | A new `sequeless-mcp` adapter repo | Transport, tool registry, resources, annotations, and wiring to ports by configuration | Track 0 | Swaps fakes for B to F as they land |
| B. Schema discovery | sequeless-ontology | `search_schema`, `describe_class`, `relate_classes`, and disjointness and definitions in `SchemaSource` | Track 0 | None |
| C. Object reads | sequeless-query | `find_objects` and `get_object`, with values flagged as asserted only | Track 0 | Track E for inferred values |
| D. Validated writes | sequeless-store, sequeless-ontology | `validate_change` with SHACL, `apply_change` and `revert_change` | Track 0 | Track E for OWL checks and the new-inference report |
| E. Reasoning | sequeless-knowledge | A new ADR, the `ReasoningPort` with a Jena adapter, `check_entailment`, and `explain` from derivation logging | Track 0 | None |
| F. Hypotheses | sequeless-knowledge | `test_hypotheses` and `list_unknowns` | Track 0, with the fake `ReasoningPort` | Track E |
| G. Evaluation | sequeless-home or the MCP repo | Competency questions as agent evaluation tasks, and contract tests for every port | Track 0 | Runs against each track as it lands |

### Rules that keep the tracks independent

- **Contracts freeze after Track 0.** A change to a tool schema or a port needs an ADR in that repo, and every track is told.
- **Every port ships a fake and a contract test** in its testkit module, as the Sequeless repos already do. Tracks build and test against the fake.
- **Real dependencies are additive.** Tracks C, D and F start with what they can do alone. They gain features when Track E lands. No track waits on Track E to ship a first version.
- **Schema changes stay out of scope.** The impact check of a new ontology against stored objects is a later track, after D and E.
- **`query_sparql` is deferred.** Objects live in PostgreSQL, so the tool needs an RDF view or query rewriting. That is its own decision.

### Order of merging

1. Track 0 merges.
2. Tracks A, B, C, D, E and G start together. Track F starts with the fake reasoning port.
3. The first working agent uses Track A with B, C and D. It can learn the schema, read objects and make validated writes.
4. Track E lands. Track F and the inference parts of C and D then switch to the real reasoning port.
