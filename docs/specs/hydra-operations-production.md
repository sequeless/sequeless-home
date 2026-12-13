# Hydra Operations in Production

- Status: draft, for review.
- Repository: the production REST API module that serves the discovery documents. The prototype home is `sequeless-prototype`, module `sequeless-app`, package `org.sequeless.app.rest.hydra`.
- Builds on: `prototype-hydra-operations.md` (the prototype spec) and the prototype implementation, draft PR #349 in `sequeless-prototype`, branch `prototype/mcp-hydra-operations`.
- Needed by: the MCP client in `sequeless-mcp.md`. It finds every operation through this change.
- Source: the prototype spec and ten findings from the prototype implementation. Nobody ran a build, a test or a server for this draft. Where this draft names a class or an annotation of the prototype, a reviewer must check it against the code.

## Goal

Ship the Operations part of DR-37 decision (c) in production. The discovery surface lists every operation a client can call on an object type: the address, the method, the body class, the returned class and the possible statuses. A generic Hydra client calls the API with no Sequeless knowledge in its code.

The prototype spec fixes the shape: one `hydra:TemplatedLink` per operation on the entry point, request classes that describe the wire envelope, and `api:name`. This spec does not repeat it. It carries that shape into production and settles the ten findings of the prototype. Each finding has a decision with its reason, or an open question.

The change adds keys and classes. It changes no route, no status and no existing key.

## Design

### The production shape

Production keeps the prototype shape without change:

- The entry point has `@type` `["hydra:Resource", "api:EntryPoint"]` and one templated link per operation.
- `api:EntryPoint` and the request classes `api:T.AddRequest`, `api:T.EditRequest`, `api:T.Properties` and `api:FireRequest` sit in the ApiDocumentation.
- The operations per type are `T.browse`, `T.read`, `T.add`, `T.edit`, `T.delete` and `T.fire.<transition>`. An abstract type has no `add`. A `fire` exists only for a `USER_ACTION` transition.
- The builder stays pure: no Spring, Jackson or Jena types.

The sections below settle what the prototype left open.

### 1. Discovery and `sequeless.api.base-iri`

The prototype builds discovery IRIs from the path only. Object `@id` values use `sequeless.api.base-iri` when it is set. The two disagree when the property is set.

**Decision.** Discovery follows the same rule as object `@id`. With `sequeless.api.base-iri` unset, every IRI in the entry point and the ApiDocumentation is relative, as today. With it set, these values are absolute: the `@id` of both documents, `hydra:entrypoint`, `hydra:apiDocumentation`, every template, and the `Link` header target.

**Reason.** A client that follows `@id` values from an object, and then reads a template, must meet one rule. A deployment behind a proxy sets the base IRI to say what its public address is. The same setting must then apply to the templates, because a relative template resolves against the address that the client used, and that address can differ from the public one. The base IRI never comes from the `Host` header, as in the Hydra spec.

**Rule for the code.** One function builds an IRI from a path. The object mapper and the discovery builder both call it. A test sets the base IRI and checks that no relative IRI remains in either document.

### 2. Request-class properties are writable

The MCP client rejects a key that is not `hydra:writable`. The prototype set `hydra:writable: true` on `properties`, `version` and `expectedVersion`. The prerequisite did not say so.

**Decision.** Every supported property of a request class has `hydra:writable: true`. This includes `properties`, `version`, `expectedVersion` and each property of `api:T.Properties` that is not read-only. A read-only or derived property of the type stays out of `api:T.Properties`, so it never appears with `writable: false` in a request class. `hydra:readable` is `false` on request classes.

**Reason.** A request class describes what a client can send. Every key in it is writable by definition. `writable: false` there would say the client must not send the key, and no client could use the class.

### 3. If-Match and the fire body

The server accepts `If-Match` in place of `version` on edit and delete, and in place of `expectedVersion` on fire. The fire body is optional on the wire when `If-Match` is present.

**Decision.** Production does not model `If-Match`. The expected class describes the body form only. `version` stays required in `api:T.EditRequest` and `expectedVersion` stays required in `api:FireRequest`. The `hydra:description` of each operation says: "Send the version you read."

**Reason.** Hydra Core has no term for a request header, so a model would need a Sequeless term for each one, and each client would have to read it. Two ways to say the same thing double the surface and the tests. The body form works for every client, including a client that cannot set headers. The server keeps accepting `If-Match`, so no existing caller breaks.

**Consequence.** A client that follows the document always sends a version, so it never meets the 428 status except through a bug. The 428 stays in `hydra:possibleStatus` because the server can still return it.

### 4. `facets` and `hydra:search`

**Browse template.** The server accepts a `facets` query parameter. The prototype template omits it.

**Decision.** The Browse template gains `facets`: `/objects/T{?q,filter,sort,page,size,expand,facets}`. It is optional, with an `rdfs:comment` that tells a client what it asks for.

**Reason.** A template that omits a parameter the server accepts hides a feature from every client that works only from the document. The MCP client can only use what the document shows.

**hydra:search.** DR-37 decision (c) lists `hydra:search` in its minimum subset. The prototype defers it.

**Decision.** Production ships it. Every collection response, and the type collection, carries `hydra:search` with the same `hydra:IriTemplate` as the `T.browse` link. One builder creates both from the same template object, so they cannot differ. The MCP client keeps using the entry point link, because it needs the operation before it has fetched any collection.

**Reason.** A generic Hydra client expects `hydra:search` on a collection. DR-37 names it. The cost is one key on a response that already holds `items`. The duplication is one function call, not two sources of truth.

**Not in this change.** `hydra:view` paging links. They stay in the "not built" list of the Hydra spec.

### 5. Status codes per verb

`hydra:possibleStatus` lists the codes of the `@ApiResponse` annotations of the object controller:

| Operation | Statuses |
|---|---|
| read | 200, 400, 404 |
| add | 201, 400, 404 |
| edit | 200, 400, 404, 409, 428 |
| delete | 204, 404, 409 |
| fire | 200, 404, 409, 428 |
| browse | 200, 400, 404 |

The browse row is a proposal. The finding did not list browse. A reviewer must check it against the controller.

**Decision.** The pure builder holds the table as constants, one per verb, with a `hydra:title` for each code. A test in the application module reads the `@ApiResponse` annotations of the controller by reflection and compares them to the table. The test fails when they differ.

**Reason.** The builder cannot read annotations, because it has no Spring types. A constant table can drift from the controller. The reflection test is the check that stops the drift, in the same build.

### 6. Failure and authorisation in discovery

`GET /api/entrypoint` and `GET /api/doc` must return 200 when the metamodel throws. The prototype falls back to the static document with no operations. Both documents depend on a BROWSE check to decide which types a caller sees.

**Decision: fallback.** When reading the metamodel, the Behaviour or the permissions fails, each endpoint returns 200 with the static document: the entry point with `hydra:apiDocumentation`, and the ApiDocumentation with no type classes and no operations. The server logs the cause at WARN level, once per request. The degraded response carries `Cache-Control: no-store` and no `ETag`, so no cache keeps it.

**Reason.** The `Link` header and the entry point are how a client finds the API. If they fail, the client cannot even report the fault. A 200 with an empty list is a lie that a client can detect: no operations. A 5xx would stop every client at the first step.

**Decision: authorisation.** Both endpoints need no BROWSE permission on any type. A caller sees the classes and operations of a type only when the caller has BROWSE on that type. A caller with no BROWSE on any type gets 200 and the static document. If the BROWSE check itself throws, the fallback above applies.

**Reason.** Discovery must not reveal a type that the caller cannot browse. The prototype depends on BROWSE to hide types, so production keeps one rule: no BROWSE, no type in the document. A static 200 for a caller with no rights is correct and safe.

**Decision: caching.** A document that depends on the caller carries `Cache-Control: private` and `Vary` on the header that carries the credential. The ETag, when present, covers the ontology version and the caller's visible type set.

**Open (question 2).** Whether a type's write operations (add, edit, delete, fire) appear only for a caller who may run them.

### 7. Scalar and list values

The server accepts a single-element list for a multi-valued property. It is not settled whether it accepts a bare scalar for a single-valued property.

**Decision: marker.** Each supported property of `api:T.Properties` gains `api:multiple`, a boolean. It is `true` when the property allows more than one value, and `false` otherwise. The ApiDocumentation then tells a client which form to send.

**Reason.** Hydra Core has no cardinality term. Today a client must guess. A marker removes the guess for every client and costs one boolean per property.

**Rule for clients.** For `api:multiple: true`, send a list. For `api:multiple: false`, send a bare scalar. This rule needs the server to accept a bare scalar. **Open (question 1)** asks to settle that. Until it is settled, a client may send a single-element list for any property, because the server accepts it for a multi-valued property, and the test for the single-valued case decides.

### 8. Transitions with outbound actions

The prototype end-to-end test fires the `hold` transition on an activated project. It does not fire a transition that calls out to a webhook.

**Decision.** Two rules:

1. The `HydraOperationsEndToEndTest` fires only transitions with no outbound action. It never reaches a network address outside the test process.
2. A transition with an outbound action has a separate test. The test registers an in-process stub as the target, fires the transition through the expanded template, and checks that the call reached the stub.

The `hydra:description` of a `fire` operation says that the transition has an outbound action, and names its kind. It gives the transition label and the guard message too, as in the prototype.

**Reason.** An end-to-end test that leaves the process is slow, flaky and unsafe. A fired transition with an outbound action is a side effect for a caller, and the caller should read that in the description before it fires.

### 9. Name collisions between template variables and body keys

The MCP client merges the template variables and the body keys of one operation into one input object. A variable and a key with the same name would collide.

**Decision.** Production checks it with a test, not with code at run time. The variables come from a fixed set (`id`, `q`, `filter`, `sort`, `page`, `size`, `expand`, `facets`). The top-level body keys come from a fixed set (`properties`, `version`, `expectedVersion`). The properties of a type sit under `properties`, so they never meet a variable. A unit test asserts that the two sets are disjoint for every operation. A change that adds a variable or a key then fails the build when it collides.

**Reason.** The collision is impossible by construction while the properties stay nested. A run-time check would only guard a case that cannot happen. The test guards the one way it could happen: a later change to the fixed sets.

### 10. The Link header relation

The `Link` header relation is the full IRI `http://www.w3.org/ns/hydra/core#apiDocumentation`. Production keeps it, unchanged. With `sequeless.api.base-iri` set, the target becomes absolute (decision 1), and the relation stays the same.

## Owned files

`APP` is the application source root of the module that serves discovery. `APPT` is the same path under `src/test`. Paths follow the prototype and a reviewer must adjust them to the production layout.

| Path | Action |
|---|---|
| `APP/rest/hydra/ApiDocumentationMapper.java` | edit: request classes writable, `api:multiple`, status constants, search |
| `APP/rest/hydra/EntryPointLinks.java` | edit: `facets`, the template builder shared with `hydra:search` |
| `APP/rest/hydra/DiscoveryController.java` | edit: BROWSE filter, fallback, cache headers, base IRI |
| `APP/rest/hydra/IriBuilder.java` | new, or reuse the existing function: one path-to-IRI rule for objects and discovery |
| `APP/rest/objects/ObjectsController.java` | edit only if the browse `@ApiResponse` set is wrong |
| `APPT/rest/hydra/ApiDocumentationMapperTest.java` | edit |
| `APPT/rest/hydra/EntryPointLinksTest.java` | edit |
| `APPT/rest/hydra/StatusTableMatchesControllerTest.java` | new: the reflection check |
| `APPT/rest/hydra/DiscoveryFallbackTest.java` | new |
| `APPT/HydraOperationsEndToEndTest.java` | edit |
| `docs/overview/contracts/rest-api.md` | edit: the Discovery documents section |
| `docs/adr/` | new ADR for the decisions below |
| `GLOSSARY.md` | edit: add Operation |

## Tests

- `EntryPointLinksTest`: each verb; an abstract type; a type with no state machine; a transition that is not `USER_ACTION`; a transition with an outbound action; `facets` in the Browse template; a blank base path; a context path; an absolute base IRI.
- `ApiDocumentationMapperTest`: `writable: true` on every request-class property; `api:multiple` on single-valued and multi-valued properties; `hydra:search` equal to the `T.browse` template; the variable and key sets are disjoint; no relative IRI when the base IRI is set.
- `StatusTableMatchesControllerTest`: the constant table equals the `@ApiResponse` codes of each controller method.
- `DiscoveryFallbackTest`: the metamodel throws, the Behaviour throws and the BROWSE check throws. Each case returns 200, the static document, no operations and `Cache-Control: no-store`. A caller with no BROWSE gets the same document without the fallback header. A caller with BROWSE on one type sees only that type.
- `HydraOperationsEndToEndTest`: for one operation per verb, expand the template and send the documented method and body class, then check the status. Fire only a transition with no outbound action. A second test fires a transition with an outbound action against an in-process stub.
- A test for the single-valued scalar form, to settle question 1.
- `WireCompatibilityTest`, `DiscoveryEndToEndTest` and `LinkHeaderEndToEndTest` pass. Only the entry point `@type` changes form, and the `Link` target changes only when the base IRI is set.

## Decision record

One ADR records these choices:

1. Discovery IRIs follow `sequeless.api.base-iri`, like object `@id`.
2. Request-class properties are `hydra:writable: true`.
3. `If-Match` is not modelled. The body form is the contract.
4. The Browse template has `facets`. `hydra:search` is shipped on collections from one shared builder.
5. Status codes are constants, pinned to the controller by a reflection test.
6. Discovery never fails: 200 with a static document on any error. A type shows only to a caller with BROWSE on it. A degraded response is not cached.
7. `api:multiple` tells a client the form of a value.
8. A transition with an outbound action is never fired against an outside address in a test, and its description says it has one.
9. A test, not run-time code, keeps the variable and key sets disjoint.
10. The `Link` relation stays the full Hydra IRI.

Reversal: remove the added keys, classes and links. No data changes.

## Open questions

1. Does the server accept a bare scalar for a single-valued property? The proposal is to settle it with a test and, if it does not, to accept both forms on the server. Both forms for a single-valued property is a change of behaviour, so the owner must approve it.
2. Should a type's write operations appear only for a caller who has the matching permission (add, edit, delete, fire)? Listing all of them is simpler. Filtering stops a client from planning a call that returns 403.
3. Should the Browse row of the status table hold 200, 400 and 404? The finding did not list it. The controller decides.
4. Should the degraded response add a marker, such as `api:degraded: true` on the entry point, so a client can tell "no operations" from "failed"?
5. Does an in-process stub for outbound actions already exist in the production test setup, or does the project need to build one?
6. Should the link property IRIs live in `api:` or in the ontology namespace of each type? The prototype spec left this open and this spec keeps `api:`.
