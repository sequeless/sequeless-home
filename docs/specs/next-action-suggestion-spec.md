# Next-action suggestion spec

- Status: proposed
- Date: 2026-12-09

This spec adds goal-directed suggestions to Sequeless. Given a goal and a set of policies, the system suggests the next transitions to fire on stored objects, and explains each suggestion. A deterministic planner does the search on the CPU. The LLM only turns a goal stated in plain words into a formal goal.

It builds on the MCP tool spec (`mcp-tool-spec.md`). It adds two tools to that spec, `suggest` and `accept_suggestion`, and reuses the rest.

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

When the goal cannot be reached, the planner says why. It names the blocking guard or policy, or the missing facts that `check_entailment` returns.

## MCP tools

The planner adds two tools to the eleven in the MCP tool spec. Everything else an agent needs already exists there.

| Need | Tool |
| --- | --- |
| See which transitions are available on an object | `get_object` returns them with reasons |
| Get a suggestion toward a goal | `suggest` |
| Turn a suggestion into tasks | `accept_suggestion` |
| Fire a transition | `apply_change` with a `fire` operation |
| Claim, hand off or update a task | `apply_change`, firing the task's own transitions |
| List the caller's tasks | `find_objects` on `sq:Task` with `assignee = $me` |

### `suggest` (read-only)

- **Inputs:** an object id or a filter expression for the objects in scope, a goal as a filter expression or a task definition, optional policy overrides, `depth` (default 5) and `limit` (default 3).
- **Returns:** a suggestion id and up to `limit` ranked plans. Each plan has:
    - its steps, each a transition on an object, with the waits for automatic transitions;
    - the method used, when a task definition applied, and the proposed task with its subtasks;
    - the total cost;
    - the explanation of each step: the precondition it meets, the effect that moves toward the goal, and the policies it respects.
- **When the goal cannot be reached:** the blocking guard or policy, or the missing facts.

Nothing is stored. The suggestion is logged for the self-improvement loop.

### `accept_suggestion` (write)

- **Inputs:** a suggestion id, the chosen plan, and an optional assignee (default: the caller).
- **Behaviour:** creates the task and its subtasks as one change set, so the change checks of the MCP tool spec apply. The task starts in the accepted state.
- **Returns:** the created task ids, or the violations. A suggestion older than the objects it planned over is refused with `version_conflict`, so the agent asks for a new one.

## Making the model AI-ready

The state machines stay. They are explicit, deterministic and checkable, which keeps an agent from guessing. Three additions expose them better.

### Actions as ontology entities

Today a transition exists only inside its state machine. Each transition becomes an `sq:Action` individual in the ontology. It links to its state machine and holds its preconditions, declared effects, cost and required `Operation` as data.

- Agents discover actions with the same schema tools they use for classes. `search_schema` finds them, and `describe_class` lists the actions a type supports.
- The planner, the reasoner and the MCP tools read one definition. No tool keeps its own copy.
- `BehaviourSource` keeps returning `StateMachineDefinition`. The action view is an additional read model, so current users of the state machines do not change.

### Tasks as first-class objects

A task is a piece of work the system tracks, not only a recipe the planner uses. The design splits it in two.

| Part | Lives in | Example |
| --- | --- | --- |
| Task definition (`sq:TaskDefinition`) with its methods (`sq:Method`) | The ontology | "Onboard a customer", with one method for self-serve and one for enterprise |
| Task (`sq:Task`) | The store, as an ordinary object | "Onboard Acme", assigned to the billing agent, in progress |

Because a task is an ordinary Sequeless object, it gets querying, validation, history, the outbox and automation from the existing repos. No new storage is needed.

The task type ships as a built-in ontology module, beside the `sq:` vocabulary. Each tenant's ontology imports it and may extend it, for example with a subclass that adds properties.

#### Hierarchy

- A task has an optional `parentTask` relationship. Subtasks are child objects.
- A method is an ordered list of steps. Each step is a subtask definition or an action. It carries an applicability condition written as a filter expression.
- When the planner expands a task with a method, it proposes the subtasks as part of the suggestion. They become stored tasks only when the suggestion is accepted. The planner falls back to flat search over actions when no method applies.
- Rollup rules compute a parent's progress and status from its children. The existing `RollupRule` covers this.

#### Objectives

- A task holds its objective as a filter expression over the objects it is about, plus optional success criteria.
- Completion is detected, not claimed. An `ON_CHANGE` transition moves the task to done when the objective holds. Nobody marks a task done while its objective is false.

#### Lifecycle

The task type has its own state machine. Each move is a normal transition, with guards and policies.

| State | Meaning |
| --- | --- |
| Accepted | A person, an agent or a policy accepted a suggestion. The task is created in this state, with the plan and the explanation |
| In progress | The assignee is working on it |
| Blocked | It cannot continue. It carries the reason: a failing guard, a policy or a missing fact |
| Done | The objective holds |
| Abandoned | It was stopped. It carries the reason |

#### Assignment

- The assignee is a `Principal` from kernel-identity: a person, an agent or the automation engine.
- Claiming, handing off and blocking are transitions of the task type, fired with `apply_change`. Policies apply to them like any transition. Examples: an agent cannot take a task that needs approval; a task escalates to a person after two failed attempts.
- An agent works under its own principal. Its permissions come from that principal, not from the creator of the task.
- When every remaining step can fire without a person, the task can be assigned to the automation engine, which fires the steps in order.

#### Suggestions

Decision: suggestions are not stored. This is a two-way door. Storing them later only adds a write path, while removing stored suggestions would mean migrating data that other parts of the system rely on.

- The planner returns a suggestion: the proposed task, its subtasks, the plan and the explanation. Nothing is written, so sequeless-knowledge stays read-only under its ADR 0001.
- Accepting a suggestion creates the task, and its subtasks, through the store. That is the first write.
- A suggestion log records each suggestion's id, goal, method, plan and whether it was accepted. It is operational telemetry, not domain data, so it goes to the logging and metrics path, not the store. It gives the self-improvement loop the acceptance rate of each method.

#### Outcome history

A task and its transition history are the plan record. No separate plan store is needed.

- Each transition fired for a task carries the task id in its `RunRecord`.
- A finished task records the method used, the assignee, the time taken and whether the objective held.
- These records feed the self-improvement loop: history-based costs, methods ranked by success rate, and new methods proposed from tasks that worked. A person approves every new method before the planner uses it.

## Implementation tracks

The tracks follow the contracts-first pattern of the MCP tool spec. They reuse its Track 0 error format and change set, and their tools register in its Track A server. Track P0 lands first. The others run in parallel against fakes.

| Track | Repo | Delivers | Real dependency later |
| --- | --- | --- | --- |
| P0. Contracts | sequeless-ontology, sequeless-store | `Goal`, `Policy`, `Suggestion`, `Plan` and `PlanStep` types; the `TransitionAvailabilityPort` and `TransitionSimulationPort` interfaces; fakes and contract tests | None |
| P1. Availability port | sequeless-store | A public port over `availableTransitions`, with trigger kind, fireability and hard policies | P3 for hard policies |
| P2. Simulation port | sequeless-store, moved from sequeless-prototype | `TransitionDryRun` as a library port. It applies literal and expression effects to a copy of the object and recomputes derivations | None |
| P3. Goal and policy model | sequeless-ontology | `sq:cost`, hard policy and `sq:effect` annotations, read through `BehaviourSource` | None |
| P4. Planner | sequeless-knowledge or a new sequeless-planning repo | Flat search, plan ranking, explanations, blocking reasons and the suggestion log | P1, P2, P3; MCP Track E for missing facts |
| P5. Planning tools | sequeless-mcp | `suggest` and `accept_suggestion` | P4, P8 |
| P6. Evaluation | sequeless-mcp | Planning scenarios with known best plans, from the existing state machines | Runs against P4 |
| P7. Action entities | sequeless-ontology | `sq:Action` individuals generated from the state machines, found by `search_schema` and `describe_class` | P3 for costs and effects |
| P8. Task model | sequeless-ontology | The built-in task module: `sq:TaskDefinition`, `sq:Method`, `sq:Task`, its state machine with claim, hand-off and block transitions, the rollup rules and the assignment policies | P3 for policies |
| P9. Task expansion | The planner repo | Method expansion into proposed subtasks, and the fallback to flat search | P4, P8 |
| P10. Task history | sequeless-store | The task id on `RunRecord` for transitions fired for a task | P8 |

Tracks P1, P2, P3, P7, P8 and P10 start right after P0. Track P4 starts with fakes. Track P9 starts once P4 has a working flat search.

## Open questions

- Should the planner live in sequeless-knowledge, which its read-only ADR allows, or in a new repo of its own?
- Should hard policies be filter expressions, as proposed, or SHACL shapes?
- How should webhook effects be declared when the receiving system is not modelled?
- Should an accepted task ever start on its own, or always wait for its assignee?
