# Hydra Operations in sequeless-prototype

- Status: implemented in sequeless-prototype [pull request 368](https://github.com/sequeless/sequeless-prototype/pull/368), merged to `main` on 2026-12-29 (UTC). ADR 0002 there records this design, and ADR 0004 revises it. Where this page and those records differ, the records win.
- Repository: `sequeless-prototype`, module `sequeless-app`, package `org.sequeless.app.rest.hydra`.
- Read at: `4ac9c2e`.
- Builds: the Operations part of DR-37 decision (c).
- Needed by: `sequeless-mcp.md`. The MCP client finds every operation through this change.

## What changed since this page

ADR 0004 (`docs/adr/0004-hydra-operations-production-decisions.md` in `sequeless-prototype`) revises the design below in these places:

- Discovery IRIs, templates and the `Link` target follow `sequeless.api.base-iri`, like object `@id`.
- Every property of a request class is `hydra:writable: true` and `hydra:readable: false`.
- The Browse template also has `facets`.
- Each object collection carries `hydra:search`, with the same template as `T.browse`. This settles open question 2.
- Each property of `api:T.Properties` carries `api:multiple`: `true` means send a list, `false` means send a bare scalar. The server refuses the other form.
- The link property IRIs stay in `api:`. This settles open question 1.
- Only the types the caller may BROWSE appear. A read fault gives 200 with the static document, which has no operations, and `Cache-Control: no-store`.

The merged code also groups fire links, which ADR 0004 does not record: transitions of a type that share a name share one link.

One change is decided and not built yet: a delete must carry a version. The template of `T.delete` becomes `/objects/T/{id}{?version}`, with `version` required. See [sequeless-prototype issue 375](https://github.com/sequeless/sequeless-prototype/issues/375).

## Goal

The discovery surface lists every operation a client can call on an object type. For each operation it gives the address, the method, the body class and the returned class. A generic Hydra client can then call the API with no Sequeless knowledge in its code.

The change uses plain Hydra Core terms, plus one Sequeless term, `api:name`. It adds keys and classes, and it changes no route, status or existing key.

## What the prototype served before this change

- `GET /api/entrypoint` returned a document with `@type` `hydra:Resource` and a `hydra:apiDocumentation` link. It held no links to resources (`ApiDocumentationMapper.entryPoint`).
- `GET /api/doc` returned one `hydra:Class` per Schema type with `hydra:supportedProperty` entries. It held no `hydra:supportedOperation` (`ApiDocumentationMapper.apiDocumentation`).
- `docs/overview/contracts/rest-api.md` listed Hydra Operations and links from the entry point as not built. ADR 0001 said the same.

## Design

Hydra attaches operations to the target of a link. The entry point therefore gains one templated link per operation. The ApiDocumentation describes those links, and each link description carries its operation.

### One link per operation

Each operation gets its own link property on the entry point. A link property is a `hydra:TemplatedLink`. Its value on the entry point is a `hydra:IriTemplate`.

One link per operation keeps the rule simple. The variables of a template are exactly the variables of its operation. Browse has query variables, Read has `expand`, and Add has none, so a shared link would give an operation variables it does not take.

A template with no variables is a valid RFC 6570 template. Every link is a `hydra:TemplatedLink`, so a client handles one kind of link.

### The operations per type

`T` is the type short name. Paths are relative to the base path, which defaults to `/api`. The verbs follow the Glossary: Browse, Read, and the Store Commands add, edit, delete and fire a transition.

| `api:name` | Method | Template | Expects | Returns |
|---|---|---|---|---|
| `T.browse` | GET | `/objects/T{?q,filter,sort,page,size,expand}` | none | `hydra:Collection` |
| `T.read` | GET | `/objects/T/{id}{?expand}` | none | `T` |
| `T.add` | POST | `/objects/T` | `T` add request | `T` |
| `T.edit` | PUT | `/objects/T/{id}` | `T` edit request | `T` |
| `T.delete` | DELETE | `/objects/T/{id}` | none | none |
| `T.fire.<transition>` | POST | `/objects/T/{id}/transitions/<transition>` | fire request | `T` |

The table maps the routes that `ObjectsController` serves today. Two rules limit it. An abstract type has no `add` operation. A `fire` operation exists only for a transition whose trigger kind is `USER_ACTION`, because `ObjectsController.transitions` offers only those to a client. `filter` is the filter language string. The `filter[<property>][<op>]` parameters stay out, because RFC 6570 cannot express them well.

Signals, the ontology routes, automation runs, vocabulary and settings are out of this change. Each can join later as more links, with no change to any client.

### Entry point document

The entry point gains a second type and one key per link. A single `@type` and an array that holds it give the same graph plus one triple, so the change is additive in JSON-LD terms.

```json
{
  "@context": { "hydra": "http://www.w3.org/ns/hydra/core#", "api": "https://sequeless.org/ns/api#", "...": "..." },
  "@id": "/api/entrypoint",
  "@type": ["hydra:Resource", "api:EntryPoint"],
  "hydra:title": "Sequeless API",
  "hydra:apiDocumentation": { "@id": "/api/doc" },
  "api:Project.edit": {
    "@type": "hydra:IriTemplate",
    "hydra:template": "/api/objects/Project/{id}",
    "hydra:variableRepresentation": "hydra:BasicRepresentation",
    "hydra:mapping": [
      {
        "@type": "hydra:IriTemplateMapping",
        "hydra:variable": "id",
        "hydra:required": true,
        "rdfs:comment": "The id of the Project."
      }
    ]
  }
}
```

The `@context` gains the `api` prefix. Templates carry the context path and the base path, like every other `@id`. They are relative unless `sequeless.api.base-iri` is set.

A mapping for a query variable has `hydra:required: false`. Each mapping has an `rdfs:comment` that a language model can act on.

### ApiDocumentation document

`hydra:supportedClass` gains three kinds of entry.

**The entry point class.** `@id` `api:EntryPoint`. Its `hydra:supportedProperty` list has one entry per link. Each entry has this shape:

```json
{
  "@type": "hydra:SupportedProperty",
  "hydra:title": "Edit a Project",
  "hydra:readable": true,
  "hydra:writable": false,
  "hydra:property": {
    "@id": "api:Project.edit",
    "@type": "hydra:TemplatedLink",
    "hydra:supportedOperation": [
      {
        "@type": "hydra:Operation",
        "api:name": "Project.edit",
        "hydra:title": "Edit a Project",
        "hydra:description": "Replaces the properties of a Project. Send the version you read.",
        "hydra:method": "PUT",
        "hydra:expects": { "@id": "api:Project.EditRequest" },
        "hydra:returns": { "@id": "https://sequeless.org/ns/ref#Project" },
        "hydra:possibleStatus": [
          { "@type": "hydra:Status", "hydra:statusCode": 409, "hydra:title": "The version is stale." }
        ]
      }
    ]
  }
}
```

- `api:name` is unique in the document. It is the operation's name for a client.
- `hydra:description` is one or two sentences a language model can act on. For a transition it includes the transition label and the guard message when there is one.
- `hydra:expects` and `hydra:returns` are absent when there is no body.
- `hydra:possibleStatus` lists the codes in the `@ApiResponse` annotations of the controller method.

**Request classes.** The wire bodies wrap the properties in an envelope (`CreateObjectRequest`, `UpdateObjectRequest`, `TransitionRequest`). The expected class describes the envelope, so a client needs no envelope rule.

| Class `@id` | Supported properties |
|---|---|
| `api:T.AddRequest` | `properties` (required), whose range is `api:T.Properties` |
| `api:T.EditRequest` | `version` (`xsd:long`, required) and `properties` (required), as for add |
| `api:T.Properties` | the writable properties of `T`, with the flags of `T` |
| `api:FireRequest` | `expectedVersion` (`xsd:long`, required). One class serves every type. |

A request property has `@type` `rdf:Property` and its range is a class in the same document, so it reads as a nested object. A relationship stays a `hydra:Link`, and its value on the wire is the target object id. Both rules are plain Hydra and RDF.

**`api:name` on supported properties.** Each `hydra:SupportedProperty` of a type class and of a request class gains `api:name`, the key the wire body uses. Today a client sees only a title and an IRI, and neither is the wire key. The server also accepts a full IRI as a key, but a short name costs fewer tokens and reads better.

### Name rules

- Within one operation, the template variables and the top-level keys of the expected class have different names. The MCP client merges them into one input object. A test pins the rule.
- `api:name` values match `^[A-Za-z][A-Za-z0-9_.-]*$`, so a client can show them as they are.

## Owned files

`APP` is `sequeless-app/src/main/java/org/sequeless/app`. `APPT` is the same path under `src/test`.

| Path | Action |
|---|---|
| `APP/rest/hydra/ApiDocumentationMapper.java` | edit: the entry point class, the request classes, the operations and `api:name` |
| `APP/rest/hydra/EntryPointLinks.java` | new: one pure function that builds the link list and the templates for a Schema and its Behaviour |
| `APP/rest/hydra/DiscoveryController.java` | edit: pass the Schema and each type's state machine, from `MetaModelService`, to both documents |
| `APPT/rest/hydra/ApiDocumentationMapperTest.java` | edit |
| `APPT/rest/hydra/EntryPointLinksTest.java` | new |
| `APPT/HydraOperationsEndToEndTest.java` | new |
| `docs/overview/contracts/rest-api.md` | edit: the Discovery documents section |
| `docs/adr/0002-hydra-operations-through-entry-point-links.md` | new |
| `GLOSSARY.md` in `sequeless-home` | edit: add Operation |

The mapper stays pure: no Spring, Jackson or Jena types. `HydraArchitectureTest` keeps passing unchanged.

## Tests

- `EntryPointLinksTest`: each verb; an abstract type; a type with no state machine; a transition that is not `USER_ACTION`; a type with two transitions; a blank base path; a context path; an absolute base IRI.
- `ApiDocumentationMapperTest`: the entry point class, each request class, `api:name` on every supported property, a nested range, a relationship as `hydra:Link`, and the name rules above.
- `HydraOperationsEndToEndTest`: fetch `/api/entrypoint` and `/api/doc`. For one operation per verb, expand the template, send the request with the documented method and body class, and check a 2xx status.
- `WireCompatibilityTest`, `DiscoveryEndToEndTest` and `LinkHeaderEndToEndTest` pass. Only the entry point `@type` changes form, from a string to an array. Update any assertion that reads it as a string.

## Decision record

ADR 0002 records three choices:

1. Operations hang off templated links on the entry point, one link per operation, in plain Hydra.
2. Request classes describe the wire envelope.
3. `api:name` gives clients the operation name and the wire key of each property.

Reversal: remove the links and the extra classes. No data changes.

## Open questions

Both are settled. See "What changed since this page".

1. Should the link property IRIs live in `api:` or in the ontology namespace of each type?
2. Should Browse also be announced as `hydra:search` on the collection, to match DR-37 more closely? It would duplicate `T.browse`.
