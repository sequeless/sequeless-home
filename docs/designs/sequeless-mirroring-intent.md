# Intent: the mirrored-fallback mode

Status: deferred. This document gives the intent only. It is not a design. Nobody builds this mode before a person approves a design.

Language: this document uses the rules of ASD-STE100 Simplified Technical English. The text was not checked against the STE dictionary with a tool.

Related documents:

- `sequeless-federated-query.md`: the federated query design. Section 6 names this mode.
- `sequeless-sync.md`: the sync design. This mode uses its sync path.

## 1. Purpose

A federated type keeps its data in the application. Sequeless reads the data from the application when a user does a query.

When the application stops, the user cannot read the data. The `mirrored-fallback` mode gives a solution to this problem.

In this mode, Sequeless keeps a copy of the data of one type. Sequeless reads the copy only when the application is not available.

## 2. Scope

The mode applies to one type at a time.

The application declares the mode for each type in its ontology. The tenant administrator approves the mode during the registration.

The default mode is `live`. The mode `mirrored-fallback` is optional.

## 3. Intended behaviour

### 3.1 When the application is available

Sequeless reads the data from the application. Sequeless does not read the copy.

The sync path updates the copy at the same time. The sync path is the outbox and the workflow of the sync design (D6, D7).

### 3.2 When the application is not available

Sequeless reads the data from the copy.

Sequeless shows the age of the copy to the user. The user must know that the data can be old.

Sequeless does not send actions to the application. Sequeless refuses each action with the error "source unavailable". Sequeless does not keep the action for a later time.

### 3.3 When the application starts again

Sequeless reads the data from the application again.

The sync path sends the changes that the application kept in its outbox. Then the copy is correct again.

## 4. Rules

1. The copy and the application use the same object IDs. Use the name-based UUID from the type and the key. Then a reference is the same in the copy and in the application.
2. Do not run Sequeless behaviour on the type. This rule is the same for all federated types. The copy does not change this rule.
3. Do not write to the copy from Sequeless. Only the sync path writes to the copy.
4. Do not show the copy as live data. Always show the age of the copy.
5. Use the global join limit of Sequeless for queries on the copy. This limit is the same for live data and for the copy.

## 5. Cost

This mode needs all the sync path for the type. This includes the outbox, the workflow, the change capture and the version model.

The federated design removes this cost. This mode puts the cost back for each type that uses the mode.

## 6. Conditions to start the design

Start the design only when all these conditions are true:

1. A person approves the sync design (`sequeless-sync.md`) for mirrored types.
2. The federated design has the modes `live` and `live-or-cached` in operation.
3. A user has a type that must be available when its application stops, and `live-or-cached` is not sufficient for that user.

## 7. Open items

1. How old can the copy be before Sequeless stops using it?
2. Does Sequeless use the copy for a query when the application is slow, or only when the application is stopped?
3. Which state does Sequeless use for the stale status of the registration (D3) when the copy and the application have different ontologies?
4. Does the facet count come from the copy when the application is not available?
