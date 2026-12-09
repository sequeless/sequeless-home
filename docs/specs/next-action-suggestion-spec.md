# Next-action suggestion spec

- Status: proposed
- Date: 2026-12-09

This spec adds goal-directed suggestions to Sequeless. Given a goal and a set of policies, the system suggests the next transitions to fire on stored objects, and explains each suggestion. A deterministic planner does the search on the CPU. The LLM only turns a goal stated in plain words into a formal goal.

It builds on the MCP tool spec (`mcp-tool-spec.md`). The suggestion tools are MCP tools too.

## What exists today

The state machines and automations already hold most of a planning model.

| Need | What exists | Where |
| --- | --- | --- |
| Actions | State machine transitions: name, from state, to state, trigger, guard, guard message | `Transition`, `StateMachineDefinition` in sequeless-ontology `behaviour-contract` |
| Preconditions | The from state, plus the guard as JEXL source | `Transition.guard`, evaluated by sequeless-expression |
| Effects | The to state, plus transition actions: `SetPropertyAction`, `CreateObjectAction`, `WebhookAction`, `LogAction` | `Automation` in `automation-contract` |
| Available actions now | `StateMachineInterpreter.availableTransitions` returns each transition with `available` and a reason | sequeless-store `store-core`, package `statemachine` |
| Firing an action | `TransitionService.fire` with an expected version, and `signal` for external signals | sequeless-store `store-core` |
| Simulation | `TransitionDryRun` says what a transition would do for a made-up object | sequeless-prototype `sequeless-app`, `POST /types/{type}/transitions/{name}/dry-run` |
| Derived values | `DerivationRecomputer` and rollup rules | sequeless-store, `behaviour-contract` |
| History | `RunRecord` and `RunCounts`: fired and failed runs per transition | sequeless-store `store/spi` |
| A condition language | The filter DSL | sequeless-filter |

## Gaps

1. **Available transitions are not a library API.** `availableTransitions` sits in a store-core implementation package. Only the prototype's REST endpoint `GET /objects/{type}/{id}/transitions` exposes it.
2. **Guards are opaque.** A guard is JEXL text. The system can evaluate it on a real or made-up object, but it cannot reason about it symbolically. A planner can only test guards by simulation.
3. **Simulation lives in the host app.** `TransitionDryRun` is in sequeless-prototype, not in a library, and it does not apply the transition's actions.
4. **Effects are partly unknown.** The to state and literal `SetPropertyAction` values are declarative. Values from expressions need simulation. `WebhookAction` effects are not described at all.
5. **Effects arrive later.** The store commits the state change at once. The automation adapters apply the actions afterwards from the outbox. A plan must allow for that delay.
6. **Not every transition is the agent's to fire.** `USER_ACTION` and `EXTERNAL_SIGNAL` transitions can be fired on request. `ON_CHANGE` and `TIMER` transitions fire on their own, so the planner must treat them as consequences or waits.
7. **No goal concept.** The ontology has no way to state a target condition.
8. **No policy concept beyond guards and authorization.** There are no costs, preferences or rules that hold across transitions.
9. **No planner.** Nothing searches for a sequence of transitions.
10. **Knowledge is read-only by ADR.** Suggestions are read-only, so they fit. Executing a plan goes through the store's `TransitionService`, as any write does.

## Model

### Actions

An action is one transition on one object. Its preconditions are the from state and the guard. Its effects are the to state and the declared effects of its actions.

- `SetPropertyAction` with a literal value: the effect is that value.
- `SetPropertyAction` with an expression: the effect comes from simulation.
- `CreateObjectAction`: the effect is a new object of the named type.
- `WebhookAction`: no effect is known. A new optional annotation, `sq:effect`, can declare one as a filter expression.
- `LogAction`: no effect.

### Goals

A goal is a filter DSL expression that should become true for one object or a set of objects. For example: `state = ex:Fulfilled and customerNotified = true`.

The LLM may translate a goal in plain words into this form. The planner never accepts a goal it cannot parse.

### Policies

Policies live in the ontology, beside the state machines.

- **Hard policies** remove options. For example, "never fire `refund` unless `approvedBy` is set". They are written as filter expressions on a transition and checked like extra guards.
- **Soft policies** rank options. They are costs on transitions, such as `sq:cost 5`, or penalties on states. The planner prefers the cheapest plan.
- **History-based costs** are optional. A transition that often fails, from `RunCounts`, can cost more.

## Planner

The planner is a deterministic search that runs on the CPU.

1. Start from the current object state, read through the query side.
2. List the available transitions with the new availability port.
3. For each transition, simulate the effects with the new simulation port. Evaluate hard policies.
4. Search with A* or breadth-first search, ranked by cost, until the goal holds or the limit is reached.
5. Return the first steps of the best plans, with reasons.

The first version plans over one object's state machine. A later version plans across related objects, using derivation rules and `CreateObjectAction` effects.

When the goal cannot be reached, the planner says why. It names the blocking guard or policy, or the missing fact, using `list_unknowns` from the MCP spec.

## MCP tools

All four tools are read-only. Firing a suggested transition uses the store, through `fire_transition` below.

| Tool | Inputs | Returns |
| --- | --- | --- |
| `list_available_actions` | Object id | Each transition with available or not, the reason, the trigger kind, and whether the agent may fire it |
| `suggest_next_actions` | Object id or a filter, the goal, optional policy overrides, a limit | Ranked next transitions. Each comes with its cost, the plan it starts, and the reason |
| `plan_to_goal` | Object id, the goal, a maximum depth | The full best plan, its steps, the waits for automatic transitions, and the total cost |
| `explain_plan` | A plan | For each step: which precondition it meets, which effect moves toward the goal, and which policies it respects |

The MCP spec also gains one write tool, `fire_transition`, which calls `TransitionService.fire` with the expected version.

## Implementation tracks

The tracks follow the contracts-first pattern of the MCP spec. Track P0 lands first. The others run in parallel against fakes.

| Track | Repo | Delivers | Real dependency later |
| --- | --- | --- | --- |
| P0. Contracts | sequeless-ontology, sequeless-store | `Goal`, `Policy`, `Plan` and `PlanStep` types; the `TransitionAvailabilityPort` and `TransitionSimulationPort` interfaces; fakes and contract tests | None |
| P1. Availability port | sequeless-store | A public port over `availableTransitions`, with trigger kind and fireability | None |
| P2. Simulation port | sequeless-store, moved from sequeless-prototype | `TransitionDryRun` as a library port. It applies literal and expression effects to a copy of the object and recomputes derivations | None |
| P3. Goal and policy model | sequeless-ontology | `sq:goal`, `sq:cost`, hard policy and `sq:effect` annotations, read through `BehaviourSource` | None |
| P4. Planner | sequeless-knowledge or a new sequeless-planning repo | The search, plan ranking and blocking reasons | P1, P2, P3, using fakes until they land |
| P5. MCP tools | sequeless-mcp | The four read tools and `fire_transition` | P4 |
| P6. Evaluation | sequeless-mcp or sequeless-home | Planning scenarios with known best plans, from the existing state machines | Runs against P4 |

## Making the model AI-ready

The state machines stay. They are explicit, deterministic and checkable, which keeps an agent from guessing. Three additions expose them better.

### Actions as ontology entities

Today a transition exists only inside its state machine. Each transition becomes an `sq:Action` individual in the ontology. It links to its state machine and holds its preconditions, declared effects, cost and required `Operation` as data.

- Agents discover actions with the same schema tools they use for classes. `search_schema` finds them, and `describe_class` lists the actions a type supports.
- The planner, the reasoner and the MCP tools read one definition. No tool keeps its own copy.
- `BehaviourSource` keeps returning `StateMachineDefinition`. The action view is an additional read model, so current users of the state machines do not change.

### Hierarchical tasks

Flat search struggles with large goals. A task layer sits above the actions, following hierarchical task networks (HTN).

- An `sq:Task` is a named goal, such as "onboard a customer".
- A task has one or more `sq:Method` entries. Each method is an ordered list of subtasks or actions, with an applicability condition written as a filter expression.
- The planner expands a task into a method, then into the method's steps, until only actions remain. It falls back to flat search when no method applies.
- The LLM may pick or propose a task for a goal in plain words. The planner checks every method against the ontology before it suggests anything.

### Goal and outcome log

`RunRecord` already records each fired or failed transition. It does not record why a transition was fired.

- Each fired transition that came from a suggestion carries a `planId`, the goal and the step number.
- When a plan ends, a plan record stores the goal, the steps taken, the result (reached, abandoned or blocked) and the time it took.
- These records feed the self-improvement loop: history-based costs, methods ranked by success rate, and new methods proposed from plans that worked. A person approves every new method before the planner uses it.

### Added tracks

| Track | Repo | Delivers | Real dependency later |
| --- | --- | --- | --- |
| P7. Action entities | sequeless-ontology | `sq:Action` individuals generated from the state machines, found by the schema tools | P3 for costs and effects |
| P8. Task layer | sequeless-ontology, the planner repo | `sq:Task` and `sq:Method`, method expansion in the planner, and the fallback to flat search | P4 |
| P9. Plan log | sequeless-store | `planId`, goal and step on `RunRecord`, a plan record store, and outcome reporting | P5 for the plan ids |

Tracks P7 and P9 can start right after P0, against fakes. Track P8 starts once P4 has a working flat search.

## Open questions

- Should the planner live in sequeless-knowledge, which its read-only ADR allows, or in a new repo of its own?
- Should hard policies be filter expressions, as proposed, or SHACL shapes?
- How should webhook effects be declared when the receiving system is not modelled?
- Should a suggestion ever fire on its own, or always wait for a person or an agent to confirm?
