# sequeless-mcp: a thin MCP server over the Sequeless Hydra API

- Status: proposed
- New repository: `sequeless/sequeless-mcp`.
- Published as: the npm package `@sequeless/mcp`, in the `@sequeless` npm organization.
- Language: TypeScript on Node.js.
- Serves: hosts that speak the Model Context Protocol (MCP), such as Claude Code.
- Depends on: [Hydra Operations in sequeless-prototype](prototype-hydra-operations.md). It is implemented in [pull request 368](https://github.com/sequeless/sequeless-prototype/pull/368), merged to `main` on 2026-12-29 (UTC).
- Repository setup: [sequeless-mcp repository setup](sequeless-mcp-repository-setup.md).

## Goal

A language model can find, understand and call every operation of a Sequeless API through three MCP tools. The package holds no Sequeless knowledge of its own. It reads the Hydra discovery surface at run time. A new type, property or transition in the Ontology therefore shows up without a release.

The three tools are:

1. `discover_operations`: list the operations the API offers.
2. `describe_operation`: give the input shape of one operation.
3. `call_operation`: run one operation and return its result.

The package also has one command line command, `init`, that adds the server to a `.mcp.json` file. It is not a tool.

## Terms

The terms follow `GLOSSARY.md` in `sequeless-home`. This spec adds three.

**MCP server**: the program this repository builds. An MCP host calls its tools. Toward the Sequeless API it acts as an HTTP client. Earlier drafts called it the MCP client.

**Operation**: one `hydra:Operation` that the ApiDocumentation lists, with its `api:name`.

**Input shape**: the JSON Schema of the input of one operation. The MCP server derives it from the ApiDocumentation.

## Two rules

### Thin

- The MCP server knows HTTP, JSON-LD 1.1, Hydra Core, RFC 6570 URI templates, RFC 9457 problem details and MCP. It knows nothing else.
- It holds no Sequeless path, type name, request record or status rule in code. All of these come from the discovery surface.
- It does no business validation. The server validates and answers with a problem document.
- It keeps no state between calls, except a cached operation catalogue.

### Nothing leaks through the tools

A model sees operations, input shapes and results. It does not see how the MCP server reaches them.

- Tool input and output hold no URL, path, template, HTTP method, header, status code or Hydra term.
- An operation is named by its `api:name`, such as `Project.edit`, never by an IRI.
- An operation input is one flat object. The MCP server decides which values go into the address and which go into the body.
- A result keeps the data of the response body. The MCP server removes every key that starts with `@`, because those keys are JSON-LD plumbing.
- An error keeps the `title`, the `detail` and the extension members of a problem document. The MCP server removes `type`, `status` and `instance`.
- The tool descriptions name no transport. They say what the tool does for the model.

The rule binds the MCP server, not the API. The data in a result can still hold an object id, because the model needs it for the next call.

## Start-up and discovery

1. The host starts the MCP server over stdio. Configuration comes from environment variables.
2. On the first tool call, the MCP server sends `GET` to the configured entry point URL.
3. It reads the `Link` header with rel `http://www.w3.org/ns/hydra/core#apiDocumentation`. If the header is absent, it reads `hydra:apiDocumentation` from the body.
4. It fetches the ApiDocumentation.
5. It expands both documents with a JSON-LD 1.1 processor, so it reads expanded IRIs only. The document loader refuses every remote fetch: both documents carry their context inline.
6. It resolves every relative IRI and template against the URL of the document that holds it (RFC 3986).
7. It builds the operation catalogue. For each supported property of the entry point class whose `hydra:property` is a `hydra:TemplatedLink`, it reads the template from the entry point document. Each `hydra:supportedOperation` of that link becomes one catalogue entry.

A catalogue entry holds the name, title, description, method, template, template mappings, expected class and returned class. The entry point already has to be fetched to find the ApiDocumentation, so discovery costs two requests in all.

The prerequisite spec forbids a template variable and a body key with the same name. An operation that breaks this rule is left out of the catalogue. The MCP server logs a warning.

The catalogue is cached. It is built again when its time to live ends, or when a tool names an operation the catalogue does not hold. A second miss is an error. A catalogue built from a response with `Cache-Control: no-store` is not cached, because the API sends that header when a fault left the operations out. The Ontology can change while the MCP server runs, so the cache must not live for the whole process.

## Tool 1: `discover_operations`

Description for the model: "List the operations available in this Sequeless workspace. Filter by words or by whether an operation changes data. Call describe_operation to learn the input of an operation before you call it."

Input:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `text` | string | no | Keep operations whose name, title or description contains the text, ignoring case. |
| `readOnly` | boolean | no | `true` keeps operations that change no data. `false` keeps the others. |
| `cursor` | string | no | The `nextCursor` of an earlier call. |

Output (`structuredContent`, and the same JSON as text content):

```json
{
  "operations": [
    {
      "name": "Project.edit",
      "title": "Edit a Project",
      "description": "Replaces the properties of a Project. Send the version you read.",
      "readOnly": false,
      "destructive": false
    }
  ],
  "nextCursor": null
}
```

- `readOnly` is `true` for a GET. `destructive` is `true` for a DELETE. The model sees the flags, not the methods.
- A page holds at most 50 operations. Order follows the ApiDocumentation.
- Tool annotations: `readOnlyHint: true`, `openWorldHint: true`.

## Tool 2: `describe_operation`

Description for the model: "Give the input of one operation as JSON Schema, and what it returns. Build the input of call_operation from it."

Input: `name` (string, required).

Output:

```json
{
  "name": "Project.edit",
  "title": "Edit a Project",
  "description": "Replaces the properties of a Project. Send the version you read.",
  "readOnly": false,
  "destructive": false,
  "input": {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "additionalProperties": false,
    "required": ["id", "version", "properties"],
    "properties": {
      "id": { "type": "string", "description": "The id of the Project." },
      "version": { "type": "integer" },
      "properties": {
        "type": "object",
        "additionalProperties": false,
        "required": ["title"],
        "properties": {
          "title": { "type": "string", "description": "Title" },
          "owner": { "type": "string", "description": "The id of a Person." }
        }
      }
    }
  },
  "returns": "Project",
  "outcomes": [
    "The updated object",
    "A structural/SHACL validation failure, or a body/If-Match version mismatch",
    "No such type, or no such object",
    "The stored object is not at the expected version",
    "Neither a body version nor an If-Match header was supplied"
  ]
}
```

Rules for `input`:

- The template mappings come first. Each becomes a property named by `hydra:variable`, typed `string`, described by `rdfs:comment`. `hydra:required: true` makes it required.
- The supported properties of the `hydra:expects` class follow. Only properties with `hydra:writable: true` appear. Each is named by its `api:name` and described by its `hydra:title`. `hydra:required: true` makes it required.
- A range in the `xsd` namespace maps as in the table below.
- A `rdf:Property` whose range is a class in the document becomes a nested object, built by the same rules.
- A `hydra:Link` becomes `{"type": "string"}` described as "The id of a <class title>."
- Any other range gives `{}` with the description "A value of type <class title>."
- A class that is already on the path is not expanded again. It becomes `{}` with a description. This stops a cycle.
- An operation with no variables and no body gets an empty object schema.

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

The table covers the datatypes that the prototype's context documents map today.

`returns` is the title of the `hydra:returns` class, or `null`. `outcomes` lists the `hydra:title` of each `hydra:possibleStatus` entry, without its code. It includes the successes. The text is for the model to read. It can change, so no code may depend on it.

Tool annotations: `readOnlyHint: true`, `openWorldHint: true`.

## Tool 3: `call_operation`

Description for the model: "Run one operation with an input that matches its describe_operation schema. Operations that are not read-only change data."

Input:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes | A name from `discover_operations`. |
| `input` | object | no | The input, shaped as `describe_operation` gives it. |

Steps:

1. Look up the operation. On a miss, build the catalogue again once.
2. Split `input`. Keys that are template variables fill the template. The other keys form the body.
3. Return an error that names the key when a required variable is missing. Do the same for a key that is neither a variable nor a property of the expected class. Do no other validation.
4. Expand the template (RFC 6570 level 4) and send the request with the operation's method. Send `Accept: application/ld+json, application/json;q=0.9`, and `Content-Type: application/json` when there is a body. Send `Authorization` when a token is configured and the request goes to the origin of the configured entry point. Never send it to another origin.
5. Shape the result.

Output for a success:

```json
{
  "ok": true,
  "result": {
    "id": "3f6b2c1e-5a47-4e0b-9c52-8d1f0e7a6b11",
    "type": "Project",
    "version": 4,
    "state": "Active",
    "properties": { "title": "Alpha" }
  }
}
```

Output for a failure, with `isError: true`:

```json
{
  "ok": false,
  "error": {
    "title": "Stale object version",
    "detail": "Stale version for ObjectId[value=3f6b2c1e-5a47-4e0b-9c52-8d1f0e7a6b11]: expected 4",
    "expectedVersion": 4
  }
}
```

- `result` is the response body without `@` keys, at any depth. It is `null` when the response has no body.
- A body over the size limit is cut, and the output gains `"truncated": true`.
- A network error or a timeout gives an `error` with a one-line `title` and no `detail`.
- Tool annotations: `readOnlyHint: false`, `destructiveHint: true`, `idempotentHint: false`, `openWorldHint: true`. One tool serves every operation, so the annotations cover the most dangerous case. The host decides whether to ask the user before a call.

## Configuration

| Variable | Required | Default | Meaning |
|---|---|---|---|
| `SEQUELESS_API_ENTRYPOINT` | yes | none | The entry point URL, for example `http://localhost:8080/api/entrypoint`. |
| `SEQUELESS_API_TOKEN` | no | none | Sent as `Authorization: Bearer <token>`, only to the origin of the entry point. The prototype serves anonymous requests today. |
| `SEQUELESS_MCP_CATALOGUE_TTL` | no | `300` | Seconds before the catalogue is built again. |
| `SEQUELESS_MCP_TIMEOUT` | no | `30` | Seconds before one HTTP request times out. |
| `SEQUELESS_MCP_MAX_RESULT_BYTES` | no | `262144` | The largest result passed to the model. |

The MCP server writes logs to standard error only. Standard output carries the MCP protocol.

## Install and `.mcp.json`

### What runs the server

The package has one `bin`, `sequeless-mcp`. With no arguments it starts the MCP server over stdio. A host can start it without a prior install:

```json
{
  "mcpServers": {
    "sequeless": {
      "command": "npx",
      "args": ["-y", "@sequeless/mcp"],
      "env": {
        "SEQUELESS_API_ENTRYPOINT": "http://localhost:8080/api/entrypoint",
        "SEQUELESS_API_TOKEN": "${SEQUELESS_API_TOKEN}"
      }
    }
  }
}
```

Claude Code expands `${VAR}` in a project `.mcp.json`, so the token stays out of the file.

### The `init` command

`npx @sequeless/mcp init` writes that entry into a `.mcp.json` file.

| Option | Default | Meaning |
|---|---|---|
| `--entrypoint <url>` | `http://localhost:8080/api/entrypoint` | The value of `SEQUELESS_API_ENTRYPOINT`. |
| `--name <name>` | `sequeless` | The key under `mcpServers`. |
| `--file <path>` | `./.mcp.json` | The file to create or change. |
| `--force` | off | Replace an entry that already has the name. |

Rules:

- If the file does not exist, `init` creates it with the one entry.
- If the file exists, `init` adds the entry and keeps every other key and value as written. It never expands a `${VAR}` placeholder.
- If an entry with the name exists, `init` stops with a message, unless `--force` is set.
- If the file is not valid JSON, `init` stops and changes nothing.
- `init` writes to a temporary file and renames it, so a failed write leaves the old file whole.
- `init` prints what it did and reminds the user to set `SEQUELESS_API_TOKEN` when the API needs one.

### Why not on install

An npm `postinstall` script could write the entry on `npm install`. This spec does not do that, for four reasons:

- pnpm 10 and later skip the install scripts of dependencies by default. The entry would appear for some users and not for others.
- `npx` and a global install have no project, so there is no right `.mcp.json` to change.
- A package that writes into the project on install is a supply chain red flag. Security scanners report it, and many teams install with `--ignore-scripts`.
- A file that appears without a command is hard to explain in a code review.

`init` gives the same result with one explicit command. The README shows it first.

## Package layout

The package follows `docs/agents/design-preferences.md`. TypeScript has no Maven modules, so the layers are folders, and a dependency-cruiser rule set does the work of `BoundaryRulesTest`.

| Folder | Purpose | May import |
|---|---|---|
| `src/core/api` | The types callers use: `Operation`, `InputShape`, `CallOutcome`, and the `Operations` facade with `discover`, `describe` and `call`. | `src/core/spi` |
| `src/core/spi` | The port `HttpPort`, one method that sends a request and returns status, headers and body. | nothing |
| `src/core/internal` | The catalogue builder, the input shape builder, template expansion and result shaping. | `src/core/api`, `src/core/spi`, the JSON-LD processor, the URI template library |
| `src/adapters/http` | `HttpPort` on the global `fetch` of Node.js, with a timeout. | `src/core/spi` |
| `src/adapters/mcp` | The three tools on the MCP TypeScript SDK and the stdio transport. | `src/core/api`, the MCP SDK |
| `src/install` | `init`: a pure merge function and a small file writer. | Node.js `fs` |
| `src/cli.ts` | The `bin`: reads configuration, wires the adapters, dispatches `init`. | everything above |

Rules that dependency-cruiser enforces:

- `src/core` imports no adapter, no `src/install`, no MCP SDK and no `node:` module.
- `src/core/api` and `src/core/spi` do not import `src/core/internal`.
- Only `src/adapters/mcp` imports the MCP SDK.
- No folder imports `src/cli.ts`.

A second transport, such as streamable HTTP, is a new folder under `src/adapters`, with no change to `src/core`.

## Tests

- `src/core`: unit tests against fixture documents. The fixtures are real `/api/entrypoint` and `/api/doc` output from the prototype, refreshed by a script. Cases: each `xsd` range, a nested class, a `hydra:Link`, a cycle, a name clash, a missing variable, an unknown key, an unknown operation, a relative and an absolute base, `@` key removal at depth, and problem shaping.
- `src/adapters/http`: tests against a local `node:http` server. Cases: a token that is not sent to another origin, the `Link` header, the body fallback, a problem document, a timeout and a body over the limit.
- `src/adapters/mcp`: an in-memory MCP client lists the three tools and calls each one against a stub API. A test checks that no tool output holds a URL, a method name or a Hydra term.
- `src/install`: a new file, a merge that keeps `${VAR}` text, a name clash with and without `--force`, and invalid JSON.
- An end-to-end test against a running prototype is a later step. The prerequisite it needs is on `main`.

## Delivery order

1. `sequeless-prototype`: [Hydra Operations](prototype-hydra-operations.md). Done in [pull request 368](https://github.com/sequeless/sequeless-prototype/pull/368).
2. Create `sequeless-mcp` by the [repository setup](sequeless-mcp-repository-setup.md), with an empty `src/core` and a green build.
3. `src/core`: the catalogue and the input shape builder, with fixture tests.
4. `src/adapters/http`.
5. `src/adapters/mcp` with `discover_operations` and `describe_operation`. These are read-only, so they ship first, as `0.1.0`.
6. `call_operation`.
7. `init`.
8. Add `sequeless-mcp` to `AGENTS.md` in this repository.

## Out of scope

- MCP resources and prompts. Three tools only.
- Sign-in flows. The MCP server sends a configured token and nothing more.
- Turtle. The MCP server asks for JSON-LD and JSON.
- Local validation of a body against its schema.
- A confirmation step inside the MCP server. The host owns confirmation.
- `init` for hosts other than Claude Code. Other hosts use other files, and each can be a later option.

## Open questions

1. Should `discover_operations` return the input shape when its result holds one operation? It saves a call, but it mixes two tools.
2. Should `init` default to the project `.mcp.json`, as here, or ask which file to use when the shell is interactive?
