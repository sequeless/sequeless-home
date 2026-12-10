# Hydra in Sequeless

**Status of this document.** Draft. This spec describes the Sequeless prototype at the time of writing. It is not a standard. It follows the [Hydra Core Vocabulary](https://www.hydra-cg.com/spec/latest/core/), a W3C Community Group draft, and [JSON-LD 1.1](https://www.w3.org/TR/json-ld11/), a W3C Recommendation. Parts marked *not built* are planned but missing from the prototype.

**Publication.** Once implemented, this spec is published as a page on the website at [sequeless.org/hydra/](https://sequeless.org/hydra/). The page's source is `hydra.md` in the [sequeless.github.io](https://github.com/sequeless/sequeless.github.io) repo, with `permalink: /hydra/`.

## 1. Introduction

The Sequeless API describes itself. A client starts from one URL, follows links, and learns from the responses which types exist and what their properties are. It does not need a copy of the API's routes before it starts.

Sequeless uses only part of Hydra. Every term it uses has the status "testing" in the Hydra vocabulary, so the terms could still change. The prototype keeps Hydra **additive**: adding it changed no existing key, body or status code. A client that ignores Hydra keeps working.

## 2. Hydra and OpenAPI

The prototype publishes both. springdoc generates an OpenAPI document from the controllers, at `/v3/api-docs` with a Swagger UI at `/swagger-ui.html`. The Hydra documents sit beside it. They answer different questions.

| | OpenAPI | Hydra |
|---|---|---|
| **When the client learns the API** | Before it runs, from a contract | While it runs, from the responses |
| **What the client knows in advance** | Every route, parameter and schema | One URL, and the meaning of the vocabulary terms |
| **What it describes** | The shape of the JSON | What each field means, as a shared IRI |
| **When the server changes** | The client is usually regenerated | The client follows the new links and classes |
| **Typical use** | Generated client code, reference docs, testing | Generic clients, linked data, AI agents |
| **Where it comes from in Sequeless** | The Java controllers | The ontology |
| **Tooling** | Large and mature | Small |

The last but one row matters most for Sequeless. The OpenAPI document describes the generic routes, such as `/api/objects/{type}`, with the same schema for every type. The Hydra documentation lists the actual types, such as `Project` and `Person`, with their real properties, and it changes when the ontology changes.

Use OpenAPI to build a client for Sequeless itself. Use Hydra to build a client for whatever a given deployment's ontology describes.

## 3. Conventions

- **Base path.** The paths below assume the default base path `/api`, set by `sequeless.api.base-path`.
- **IRIs.** An `@id` is relative, such as `/api/objects/Project/3f6b…`, unless `sequeless.api.base-iri` is set. Then it is absolute. IRIs never come from the request's `Host` header.
- **Prefixes.** `hydra:` is `http://www.w3.org/ns/hydra/core#`, `rdf:` and `rdfs:` are the usual RDF namespaces, `xsd:` is XML Schema, and `api:` is `https://sequeless.dev/ns/api#`.

## 4. Discovery

### 4.1 The Link header

Every response from the REST API carries this header, error responses included:

```
Link: </api/doc>; rel="http://www.w3.org/ns/hydra/core#apiDocumentation"
```

A client can send any request and then read the documentation's address from the header. Static files, the UI and the health endpoints do not carry the header.

### 4.2 The entry point

`GET /api/entrypoint` returns the entry point. It names the API and links back to the documentation.

```json
{
  "@context": { "hydra": "http://www.w3.org/ns/hydra/core#", "rdf": "…", "rdfs": "…", "xsd": "…" },
  "@id": "/api/entrypoint",
  "@type": "hydra:Resource",
  "hydra:title": "Sequeless API",
  "hydra:apiDocumentation": { "@id": "/api/doc" }
}
```

*Not built:* links from the entry point to the collections of each type. Until then, a client builds a collection's path from the type, as `/api/objects/{type}`.

## 5. API documentation

`GET /api/doc` returns one `hydra:ApiDocumentation`. Sequeless generates it from the current ontology. Change the ontology and the documentation changes with it, with no code change.

### 5.1 Classes

Each type in the ontology becomes one `hydra:supportedClass`:

| Key | Value |
|---|---|
| `@id` | The type's IRI |
| `@type` | `hydra:Class` |
| `hydra:title` | The type's label |
| `rdfs:subClassOf` | The super types, only when the type has any |
| `hydra:supportedProperty` | One entry per property, described next |

### 5.2 Properties

Each property becomes a `hydra:SupportedProperty`. Its `hydra:property` object says what kind of property it is:

| Property kind | `@type` | `rdfs:range` |
|---|---|---|
| Attribute | `rdf:Property` | The XML Schema datatype, such as `xsd:decimal` |
| Relationship | `hydra:Link` | The IRI of the target type |

`hydra:writable` is `false` for a read-only property, such as a derived one. `hydra:required` appears, set to `true`, only when the ontology requires at least one value.

A `hydra:Link` tells a generic client that the value is a resource it can follow, not a plain value.

### 5.3 Example

For a `Project` type with a required `title` and an `owner` relationship:

```json
{
  "@id": "/api/doc",
  "@type": "hydra:ApiDocumentation",
  "hydra:title": "Sequeless API",
  "hydra:entrypoint": { "@id": "/api/entrypoint" },
  "hydra:supportedClass": [{
    "@id": "https://sequeless.dev/ns/ref#Project",
    "@type": "hydra:Class",
    "hydra:title": "Project",
    "hydra:supportedProperty": [
      { "@type": "hydra:SupportedProperty", "hydra:title": "Title",
        "hydra:property": { "@id": "https://sequeless.dev/ns/ref#title", "@type": "rdf:Property",
                            "rdfs:range": { "@id": "http://www.w3.org/2001/XMLSchema#string" } },
        "hydra:required": true, "hydra:writable": true },
      { "@type": "hydra:SupportedProperty", "hydra:title": "Owner",
        "hydra:property": { "@id": "https://sequeless.dev/ns/ref#owner", "@type": "hydra:Link",
                            "rdfs:range": { "@id": "https://sequeless.dev/ns/ref#Person" } },
        "hydra:writable": true }
    ]
  }]
}
```

## 6. Resources

### 6.1 One body for JSON and JSON-LD

An object is served as one body that is both plain JSON and JSON-LD. The body keeps its usual keys and gains three more: `@context`, `@id` and `@type`. The UI reads it as JSON. A linked-data client reads it as a graph. The API has no separate RDF endpoints.

```json
{
  "@context": "/api/types/Project/context",
  "@id": "/api/objects/Project/3f6b2c1e-5a47-4e0b-9c52-8d1f0e7a6b11",
  "@type": "https://sequeless.dev/ns/ref#Project",
  "id": "3f6b2c1e-5a47-4e0b-9c52-8d1f0e7a6b11",
  "version": 3,
  "state": "Active",
  "properties": { "title": "Alpha", "status": "open" },
  "references": {
    "owner": { "@id": "/api/objects/Person/9a0d7c34-1b2e-4f6a-8c55-02e4b7d1a933",
               "id": "9a0d7c34-1b2e-4f6a-8c55-02e4b7d1a933", "type": "Person", "label": "Ann" }
  }
}
```

Each reference has an `@id`, so a client can follow it to the related object.

### 6.2 Context documents

`GET /api/types/{type}/context` returns the JSON-LD context for a type. It maps each property's short name to its IRI in the ontology. The context nests `properties` and `references` with `@nest`, so they add no extra nodes to the graph. The response carries an `ETag` holding the ontology version.

## 7. Collections

`GET /api/objects/{type}` returns one page of objects as a `hydra:Collection`. The context is inline:

| JSON key | Maps to |
|---|---|
| `items` | `hydra:member` |
| `totalItems` | `hydra:totalItems` |
| `page`, `size`, `totalPages` | `api:page`, `api:size`, `api:totalPages` |
| `facets` | `api:facets`, kept as a JSON literal |

The collection's `@id` is the type's path without the query string. Each item is an object as in section 6.1.

*Not built:* `hydra:view` with first, next and last links, and `hydra:search` with an IRI template. For now, a client pages with the `page` and `size` query parameters, and filters with `filter`, `q`, `sort`, `facets` and `expand`.

## 8. Content negotiation

| `Accept` | Objects, collections and type details | Other bodies |
|---|---|---|
| Absent, `*/*` or `application/json` | JSON with the `@` keys | Unchanged |
| `application/ld+json` | The same body, sent as `application/ld+json` | Unchanged |
| `text/turtle` | The same graph as Turtle | 406, except `GET /api/ontology` |
| Anything else | 406, problem type `not-acceptable` | 406 |

The discovery documents in sections 4 and 5 are sent as `application/ld+json` first, then `application/json`.

## 9. Configuration

| Property | Default | Effect |
|---|---|---|
| `sequeless.api.base-path` | `/api` | The prefix of every API path, discovery paths included |
| `sequeless.api.base-iri` | Unset | Makes `@id` and `@context` values absolute, and sets the Turtle base |
| `sequeless.api.json-ld.enabled` | `true` | With `false`, the `@` keys, context documents and Turtle responses are removed. Discovery stays. |

A deployment that shares its data as RDF with other systems should set `sequeless.api.base-iri`. Without it, a Turtle response takes its base from the request's `Host` header.

## 10. Writing a generic client

1. Send any request and read the `apiDocumentation` link from the `Link` header.
2. Fetch `/api/doc`. Index the supported classes by `@id`.
3. Fetch a collection, and look up each item's `@type` among the classes.
4. Show each supported property. Make a `hydra:Link` a link to follow, and give a field marked `hydra:writable: false` no input.
5. Mark a property required when `hydra:required` is `true`.

A client that needs operations has to read them from the type descriptor at `GET /api/types/{type}` for now: transitions, guards and actions. Hydra operations are *not built* yet.

## 11. Not built yet

These parts of the planned Hydra subset are missing from the prototype:

- `hydra:operation` and `hydra:supportedOperation` for create, edit, delete and state transitions
- `hydra:search` with an `IriTemplate` for filters
- `hydra:view` paging links on collections
- Links from the entry point to each type's collection

## 12. References

- [Hydra Core Vocabulary](https://www.hydra-cg.com/spec/latest/core/), W3C Hydra Community Group draft
- [JSON-LD 1.1](https://www.w3.org/TR/json-ld11/), W3C Recommendation
- [sequeless-prototype](https://github.com/sequeless/sequeless-prototype), the application this spec describes, in particular `docs/overview/contracts/rest-api.md` and `docs/adr/0001-one-body-for-json-and-json-ld.md`
