# sequeless-mcp: a thin MCP client for the Hydra API

- Status: proposed
- New repository: `sequeless/sequeless-mcp` (name to confirm, see Open questions).
- Serves: language-model hosts that speak the Model Context Protocol (MCP).
- Talks to: the Hydra discovery surface of `sequeless-prototype`, read at `4ac9c2e`.
- Depends on: the server prerequisite in this spec. The prototype does not serve Hydra Operations yet.

## Goal

A language model can find, understand and call every operation of a Sequeless API through three MCP tools. The repository holds no Sequeless knowledge of its own. It reads Hydra, so a new type, property or transition in the Ontology shows up without a release of this repository.

The three tools are:

1. `discover_operations`: list the operations the API offers.
2. `describe_operation`: give the payload shape of one operation.
3. `call_operation`: call one operation and return the result.

## Terms

The terms follow `GLOSSARY.md` in `sequeless-prototype`. This spec adds three.

**MCP client**: in this spec, the program in the new repository. In MCP terms it is an MCP server, because a host calls its tools. In HTTP terms it is a client of the Sequeless API. The name follows the second view.

**Operation**: one `hydra:Operation` that the ApiDocumentation lists. It has a method, a target, an expected body and a returned class.

**Payload shape**: the JSON Schema of the arguments of one operation. The MCP client derives it from the ApiDocumentation.

## What "thin" means

- The MCP client knows HTTP, JSON-LD 1.1, Hydra Core, RFC 6570 URI templates and MCP. It knows nothing else.
- It holds no Sequeless path, type name, request record or status rule in code. All of these come from the ApiDocumentation at run time.
- It does no business validation. The server validates a body and answers with a problem document. The MCP client passes that answer on.
- It keeps no state between calls, except a cached copy of the ApiDocumentation.
- A change to the Sequeless API needs a change to the ApiDocumentation, not to this repository.

## What the prototype serves today

Checked in `sequeless-prototype` at `4ac9c2e`.

- `GET /api/entrypoint` and `GET /api/doc` serve the entry point and the ApiDocumentation (`DiscoveryController`).
- Every response from a controller in `org.sequeless.app.rest` carries a `Link` header with rel `http://www.w3.org/ns/hydra/core#apiDocumentation` (`ApiDocumentationLinkInterceptor`).
- The ApiDocumentation lists one `hydra:Class` per Schema type, with `hydra:supportedProperty` entries. A supported property carries `hydra:title`, `hydra:writable`, an optional `hydra:required`, and a `hydra:property` object. That object has `@type` `rdf:Property` with an `xsd` range for an attribute, or `hydra:Link` with a target class range for a relationship (`ApiDocumentationMapper`).
- `@id` values are relative paths unless `sequeless.api.base-iri` is set.
- `docs/overview/contracts/rest-api.md` says that `hydra:search` and Hydra Operations are not built. ADR 0001 says the same about DR-37 decision (c).

So the MCP client can discover classes today, but not operations. The server prerequisite closes that gap.

## Server prerequisite (work in sequeless-prototype)

This section describes a change to `sequeless-prototype`. It is tracked by its own issue and PR there. It builds the Operations part of DR-37 decision (c). It is additive: no existing key, status or route changes.

### Supported operations

Each `hydra:Class` in the ApiDocumentation gains `hydra:supportedOperation`, a list of operations. Each operation has these keys:

| Key | Value |
|---|---|
| `@id` | A stable id, unique in the document. Form: the ApiDocumentation `@id`, then `#`, then `<type short name>.<verb>`. Example: `/api/doc#Project.add`. |
| `@type` | `hydra:Operation` |
| `hydra:title` | A short label, such as `Add a Project`. |
| `hydra:description` | One or two sentences a language model can act on. For a transition, include the transition label and the guard message when there is one. |
| `hydra:method` | `GET`, `POST`, `PUT` or `DELETE`. |
| `api:target` | A `hydra:IriTemplate` with `hydra:template` (RFC 6570) and `hydra:mapping`. Each mapping has `hydra:variable`, `hydra:required`, and `hydra:property` or `rdfs:comment`. |
| `hydra:expects` | A reference to the class of the request body. Absent when the operation takes no body. |
| `hydra:returns` | A reference to the class of the response body. Absent when the response has no body. |
| `hydra:possibleStatus` | Optional. A list of `hydra:Status` entries with `hydra:statusCode` and `hydra:title`. |

`api:target` is a Sequeless extension in the `api:` namespace. Hydra attaches an operation to the instances of a class, and an MCP client has no instance in hand when it starts. The template gives it the address. See Open questions.

### The operations per type

`T` is the type short name. Paths are relative to the base path, which defaults to `/api`.

| Verb | Method | Template | Expects | Returns |
|---|---|---|---|---|
| `browse` | GET | `/objects/T{?q,filter,sort,page,size,expand}` | none | `hydra:Collection` |
| `read` | GET | `/objects/T/{id}{?expand}` | none | `T` |
| `add` | POST | `/objects/T` | `T` add request | `T` |
| `edit` | PUT | `/objects/T/{id}` | `T` edit request | `T` |
| `delete` | DELETE | `/objects/T/{id}` | none | none |
| `fire.<transition>` | POST | `/objects/T/{id}/transitions/<transition>` | fire request | `T` |

The table maps the routes that `ObjectsController` serves today. A type with no state machine has no `fire.*` operations. `filter` is the filter language string. The `filter[<property>][<op>]` parameters stay out, because RFC 6570 cannot express them well.

### Request classes

The wire bodies wrap properties in an envelope: `CreateObjectRequest` has `properties`, `UpdateObjectRequest` has `version` and `properties`, and `TransitionRequest` has `expectedVersion`. The `hydra:expects` class must describe the envelope, so the MCP client needs no envelope rule.

The ApiDocumentation therefore gains request classes in `hydra:supportedClass`:

- `T` add request: one supported property `properties`, whose range is a class with the writable properties of `T`.
- `T` edit request: `version` (`xsd:long`, required) and `properties`, as for add.
- Fire request: `expectedVersion` (`xsd:long`, required). One class serves every type.

Each supported property also gains `api:name`, the short name that the wire body uses as its key. Today the document gives only a title and an IRI, and neither is the wire key.

A supported property whose `hydra:property` has `@type` `rdf:Property` and whose range is a class in the same document is a nested object. A `hydra:Link` stays a reference, sent as the target object id. This rule is plain Hydra and RDF, so the MCP client does not special-case it.

### Tests in the prototype

- `ApiDocumentationMapperTest` covers every verb, a type with no state machine, the request classes and the `@id` form.
- An end-to-end test fetches `/api/doc`, expands each `api:target` template for one operation per verb, calls it and checks the status.
- `WireCompatibilityTest` and the existing discovery tests still pass. The change is additive.

## The MCP client

### Start-up and discovery

1. The host starts the MCP client over stdio with configuration in environment variables.
2. On the first tool call, the MCP client sends `GET` to the configured entry point URL.
3. It reads the `Link` header with rel `http://www.w3.org/ns/hydra/core#apiDocumentation`. If the header is absent, it reads `hydra:apiDocumentation` from the body.
4. It fetches the ApiDocumentation and expands it with a JSON-LD 1.1 processor. It reads only expanded IRIs, so a change of prefix in the server context does not break it.
5. It resolves every relative `@id` and template against the URL of the document that holds it (RFC 3986).
6. It builds an in-memory operation catalogue. Each entry holds the id, title, description, method, owning class, target template, expected class and returned class.

The catalogue is cached. It is fetched again when the time to live ends, or when a tool names an operation id the catalogue does not hold. A second miss is an error. The Ontology can change while the MCP client runs, so the cache must not live for the whole process.

### Tool 1: `discover_operations`

Description for the model: "List the operations the Sequeless API offers. Filter by type or by words in the title. Call describe_operation before you call an operation that has a body."

Input:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `type` | string | no | Keep operations whose owning class title or IRI matches, ignoring case. |
| `text` | string | no | Keep operations whose title or description contains the text, ignoring case. |
| `method` | string | no | Keep operations with this HTTP method. |
| `cursor` | string | no | The `nextCursor` of an earlier call. |

Output (`structuredContent`, and the same JSON as text content):

```json
{
  "operations": [
    {
      "operationId": "/api/doc#Project.add",
      "title": "Add a Project",
      "description": "Adds a Project. The server sets the id and the version.",
      "method": "POST",
      "type": "Project",
      "hasBody": true,
      "variables": []
    }
  ],
  "nextCursor": null
}
```

A page holds at most 50 operations. Order follows the ApiDocumentation: class order, then operation order. Tool annotations: `readOnlyHint: true`, `openWorldHint: true`.

### Tool 2: `describe_operation`

Description for the model: "Give the payload shape of one operation as JSON Schema: the URI variables and the body. Use it to build the arguments of call_operation."

Input: `operationId` (string, required).

Output:

```json
{
  "operationId": "/api/doc#Project.edit",
  "title": "Edit a Project",
  "description": "Replaces the properties of a Project.",
  "method": "PUT",
  "arguments": {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "required": ["variables", "body"],
    "properties": {
      "variables": {
        "type": "object",
        "required": ["id"],
        "properties": { "id": { "type": "string", "description": "The object id." } }
      },
      "body": {
        "type": "object",
        "required": ["version", "properties"],
        "properties": {
          "version": { "type": "integer", "description": "The version you read." },
          "properties": {
            "type": "object",
            "required": ["title"],
            "properties": {
              "title": { "type": "string" },
              "owner": { "type": "string", "description": "The id of a Person." }
            }
          }
        }
      }
    }
  },
  "returns": "Project",
  "possibleStatus": [{ "code": 409, "title": "The version is stale." }]
}
```

Rules for the schema:

- `variables` comes from the `hydra:mapping` of the target template. A mapping with `hydra:required: true` is required.
- `body` comes from the `hydra:expects` class. Only supported properties with `hydra:writable: true` appear. `hydra:required: true` makes a property required. The property name is the `api:name` of the supported property.
- A range in the `xsd` namespace maps as in the table below. Any other `rdf:Property` range that is a class in the document becomes a nested object, built by the same rules. Any other range gives `{}` with a description that names the range IRI.
- A `hydra:Link` becomes `{"type": "string"}` with the description "The id of a <target class title>."
- A class that is already on the path is not expanded again. It becomes `{}` with a description. This stops a cycle.
- When the operation has no body and no variables, `arguments` is an empty object schema.

| `xsd` range | JSON Schema |
|---|---|
| `string` | `{"type": "string"}` |
| `integer`, `long` | `{"type": "integer"}` |
| `decimal`, `double` | `{"type": "number"}` |
| `boolean` | `{"type": "boolean"}` |
| `date` | `{"type": "string", "format": "date"}` |
| `time` | `{"type": "string", "format": "time"}` |
| `dateTime` | `{"type": "string", "format": "date-time"}` |
| `duration` | `{"type": "string", "format": "duration"}` |
| `anyURI` | `{"type": "string", "format": "uri"}` |

The datatypes are the ones the context document maps today (A-JSONLD spec in `sequeless-prototype`). Tool annotations: `readOnlyHint: true`, `openWorldHint: false` when the catalogue is cached.

### Tool 3: `call_operation`

Description for the model: "Call one operation. Pass the variables and the body that describe_operation gives. Operations other than GET change data."

Input:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `operationId` | string | yes | An id from `discover_operations`. |
| `variables` | object | no | Values for the URI template. |
| `body` | object | no | The request body. Sent as JSON. |

Steps:

1. Look up the operation. On a miss, fetch the ApiDocumentation again once.
2. Check that every required variable is present. If one is missing, return a tool error that names it. Do no other validation.
3. Expand the template with the variables (RFC 6570 level 4).
4. Send the request with the operation method. Headers: `Accept: application/ld+json, application/json;q=0.9`. When there is a body: `Content-Type: application/json`. When configured: `Authorization`.
5. Return the result.

Output:

```json
{
  "status": 201,
  "location": "/api/objects/Project/3f6b2c1e-5a47-4e0b-9c52-8d1f0e7a6b11",
  "etag": "\"1\"",
  "body": { "@id": "/api/objects/Project/3f6b2c1e-5a47-4e0b-9c52-8d1f0e7a6b11", "title": "Alpha" }
}
```

`location` and `etag` appear only when the response carries those headers. A status of 400 or above sets `isError: true` and keeps the same output, so the model sees the problem document. A network error or a timeout sets `isError: true` with a one-line message.

Tool annotations: `readOnlyHint: false`, `destructiveHint: true`, `idempotentHint: false`, `openWorldHint: true`. The annotations cover the most dangerous case, because one tool serves every method. The host decides whether to ask the user before a call.

The `If-Match` header is not sent. The edit and fire request classes carry the version in the body, which the server accepts today.

### Configuration

| Variable | Required | Default | Meaning |
|---|---|---|---|
| `SEQUELESS_API_ENTRYPOINT` | yes | none | The entry point URL, for example `http://localhost:8080/api/entrypoint`. |
| `SEQUELESS_API_TOKEN` | no | none | Sent as `Authorization: Bearer <token>`. The prototype serves anonymous requests, so this is for later deployments. |
| `SEQUELESS_MCP_DOC_TTL` | no | `PT5M` | The time to live of the cached ApiDocumentation, as an ISO 8601 duration. |
| `SEQUELESS_MCP_TIMEOUT` | no | `PT30S` | The timeout of one HTTP request. |
| `SEQUELESS_MCP_MAX_BODY_BYTES` | no | `262144` | The largest response body passed to the model. A larger body is cut, and the output says so. |

The MCP client writes logs to standard error only. Standard output carries the MCP protocol.

## Repository layout

The repository starts from `sequeless-template` and uses the `sequeless-build` parent. It follows `docs/agents/design-preferences.md`.

| Module | Purpose | Depends on |
|---|---|---|
| `mcp-core` | The operation catalogue, the payload shape builder and template expansion. The ports `ApiDocumentationSource` and `HttpExchangePort`. No MCP SDK, no HTTP client, no Spring. | a JSON-LD 1.1 processor, an RFC 6570 library |
| `mcp-http-adapter` | Implements both ports with `java.net.http.HttpClient`. | `mcp-core` |
| `mcp-server` | The three MCP tools on the MCP Java SDK, the stdio transport, configuration and `main`. A runnable jar. | `mcp-core`, `mcp-http-adapter`, the MCP Java SDK |

`mcp-core` splits into `api`, `spi` and `internal`, and `BoundaryRulesTest` enforces the split. A second transport, such as streamable HTTP, is a new adapter module and changes no core code.

## Tests

- `mcp-core`: unit tests against fixture ApiDocumentation files. The fixtures are copies of real `/api/doc` output from the prototype, refreshed by a script. Cases: each `xsd` range, a nested class, a `hydra:Link`, a cycle, a missing required variable, an unknown operation id, a relative and an absolute base.
- `mcp-http-adapter`: tests against the JDK `HttpServer`. Cases: the `Link` header, the body fallback, a 4xx problem document, a timeout and a body over the size limit.
- `mcp-server`: an in-process MCP client lists the three tools and calls each one against a stub API.
- An end-to-end test against a running prototype is a later step. It needs the server prerequisite on `main`.

## Delivery order

1. `sequeless-prototype`: the server prerequisite, as its own issue and PR.
2. Create the repository from `sequeless-template`, with the three modules and an empty build.
3. `mcp-core`: the catalogue and the payload shape builder, with fixture tests.
4. `mcp-http-adapter`.
5. `mcp-server` with `discover_operations` and `describe_operation`. These are read-only, so they ship first.
6. `call_operation`.
7. Add the new repository to `AGENTS.md` in this repository.

## Out of scope

- MCP resources and prompts. Three tools only.
- Sign-in flows. The MCP client sends a configured token and nothing more.
- Turtle. The MCP client asks for JSON-LD and JSON.
- The ontology, automation, vocabulary and settings routes. They join when the server lists them as operations, with no change here.
- Local validation of a body against its schema.
- A confirmation step inside the MCP client. The host owns confirmation.

## Open questions

1. Repository name: `sequeless-mcp`, or a name that says Hydra, such as `sequeless-hydra-mcp`?
2. Language: this spec picks Java 25 on `sequeless-build`, to match every other repository. TypeScript has the reference MCP SDK and a smaller runtime for hosts. Which one?
3. `api:target` against plain Hydra. Plain Hydra would put a `hydra:TemplatedLink` on the entry point per type and attach operations to the collection and member classes. That is closer to the draft, and the MCP client would need one more hop. Which one?
4. Property names. This spec adds `api:name` to each supported property. The server accepts a full IRI as a key too, so the MCP client could use the IRI instead. Short names cost fewer tokens and read better. Is the extension worth it?
5. Signals. `POST /objects/{type}/{id}/signals/{name}` exists. Should signals be operations too?
6. Should `discover_operations` also return the payload shape when the result holds one operation? It saves a call, but it mixes two tools.
