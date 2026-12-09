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
