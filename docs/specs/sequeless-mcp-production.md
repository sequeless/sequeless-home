# sequeless-mcp: the production repository

- Status: draft, for review
- New repository: `sequeless/sequeless-mcp`, published as `@sequeless/mcp`.
- Builds on: the proposal [sequeless-mcp](sequeless-mcp.md) and the proposed [repository setup](sequeless-mcp-repository-setup.md). Both are proposed, not accepted. This page does not replace them. It records what a plain JavaScript prototype taught, as decisions on top of them. Where it differs from the proposal, this page wins and the table in "Changes to the proposal" says so.
- Depends on: the production Hydra operations, recorded in ADR 0004 (`docs/adr/0004-hydra-operations-production-decisions.md`) in sequeless-prototype [pull request 368](https://github.com/sequeless/sequeless-prototype/pull/368), merged to `main` on 2026-12-29 (UTC). The ADR is on `main`, and its own status is still "proposed". This page does not restate them. The prerequisite for the prototype is [Hydra Operations in sequeless-prototype](prototype-hydra-operations.md).
- Prototype: `sequeless-mcp/` on `main` of `sequeless-prototype`. It came in through pull request 368, which contains the commits of pull request 349, rebased, and later fixes. Pull request 349 is still an open draft. Plain JavaScript, three tools, no `init`. It is read, not reused: the production package is a rewrite.

## Goal

Ship `@sequeless/mcp` with the three tools of the proposal: `discover_operations`, `describe_operation` and `call_operation`. Fix, before any code, the eleven points on which the prototype showed that the proposal was silent or wrong. Each point below is a decision with its reason, or an open question.

## Decisions

### 1. SDK and zod

- **Pin.** `@modelcontextprotocol/server` at exactly `2.4.0`, with no range. Renovate may open a pull request for a newer version. It never merges one by itself, because the 2.x line is young and its API moved between minors. The organization preset automerges patch and minor updates, so this repository's `renovate.json` needs an override that sets automerge to false for this package. The [repository setup](sequeless-mcp-repository-setup.md) lists it.
- **Low-level server.** The adapter builds a `Server` and registers `tools/list` and `tools/call` with `setRequestHandler`. `serveStdio(factory, { transport })` starts it over stdio, with the transport of decision 7. The higher-level tool registration helpers are not used.
- **Raw JSON Schema.** A tool's `inputSchema` is a plain JSON Schema object written in the adapter. This is what the proposal needs anyway: `describe_operation` derives schemas at run time, so no schema can be declared in code.
- **Rule about zod.** `zod` (^4.2.0) is a dependency of the SDK, not of this package.
  - `package.json` does not list `zod`.
  - No file in this repository imports `zod`. A dependency-cruiser rule and an ESLint `no-restricted-imports` rule both forbid it.
  - Nothing outside `src/adapters/mcp` imports the SDK, as the proposal already says.
  - The repository setup page says the runtime dependencies include "its schema library". That line is wrong for this package and is struck by this decision.
- **Reason.** One source of truth for shapes: the Hydra surface. A second, hand-written schema layer would drift from it. It would also tie our release to a zod major that the SDK controls.

### 2. JSON-LD

- **Pin.** `jsonld` on the 8 line, written `~8.x.y` at the exact minor the lockfile holds on the day of setup. Version 9 is out and is not adopted. Renovate is told not to propose the major: `renovate.json` needs a second override, which disables major updates of `jsonld`. The [repository setup](sequeless-mcp-repository-setup.md) lists it too. Moving to 9 is its own issue and pull request, started by reading the 9 changelog against the two tests below.
- **Reason.** The prototype expands its discovery fixtures with 8.x. Those fixtures are written by hand. Its test on captured documents is skipped, because the captures are not in the repository. A major bump is a change of the one parser the whole package depends on, so it needs its own evidence.
- **Test that proves JSON-LD 1.1 expansion.** A fixture context uses features that exist only in 1.1: `"@version": 1.1`, a type-scoped context, a property-scoped context and `@protected`. The test expands the fixture and compares the output with the expected expanded document. A 1.0 processor either rejects the fixture or yields different output, so a downgrade fails the test. The processing mode is set to `json-ld-1.1` explicitly in the call and the test asserts that too.
- **Test that proves remote context loading is refused.** The document loader passed to `expand` always rejects. Two cases:
  - A document with `"@context": "https://example.invalid/context.jsonld"` makes expansion fail. The test asserts the failure and asserts that the stub `fetch` and the stub `node:http` server saw zero requests.
  - A document with an inline context expands, and the loader was never called.
- The rule is stated once more here because it is easy to lose: the loader is injected by the code that calls `expand`, never left as the library default.

### 3. URI templates

- **Three forms only.** The package supports `{x}`, `{x,y}` and `{?x,y}`. This narrows the proposal's "RFC 6570 level 4". Every template the prerequisite spec emits fits these three forms.
- **Any other form** (`{+x}`, `{#x}`, `{/x}`, `{;x}`, `{.x}`, modifiers `*` and `:n`) puts its operation out of the catalogue with a warning on standard error, as a variable and body key clash already does.
- **No template library.** Three forms take about forty lines and a test table. The proposal's "RFC 6570 library" runtime dependency is dropped. That is one dependency fewer to pin and audit.
- **Resolution.** `new URL(template, documentUrl)` percent-encodes the braces and the comma, and the template is spoiled. So the code:
  1. Cuts the template at the first `{`. The part before it is the prefix.
  2. Resolves the prefix against the URL of the document that holds it (RFC 3986).
  3. Expands the rest by hand, and appends it to the resolved prefix as a string.
  A template with no brace is resolved whole. A brace may not appear in the prefix of a form the package does not support, so a `{` is always the start of an expression.
- **Encoding.** Every character except the RFC 3986 unreserved set (`A-Z a-z 0-9 - . _ ~`) is percent-encoded, as UTF-8. `encodeURIComponent` leaves `! ' ( ) *` alone, so those five are encoded by hand.
- **Expansion rules.**
  - `{x}` and `{x,y}`: a missing variable is skipped, with its comma. A required variable that is missing was already an error before expansion.
  - `{?x,y}`: each present variable gives `name=value`, joined by `&`, behind one `?`. When none is present, nothing is appended, not even the `?`.
  - A value is a string, a number or a boolean, turned into text. An object or an array is an error that names the key. An empty string is present: it gives `x=`.
- **Dot segments.** A template variable whose value is `.` or `..` is an error that names the key. A URL parser removes such a segment, encoded or not, so the request would reach another address.
- **Test.** A table test with these rows at least: the three forms; the values `.` and `..`; a missing variable; a space, `/`, `?`, `#`, `&`, `%`, a non-ASCII letter and each of `! ' ( ) *` in a value; a relative prefix with a base path; an absolute prefix; and the proof that the braces of the template are never percent-encoded.

### 4. Expanded JSON-LD: read through helpers

- Expansion wraps every scalar as `[{"@value": …}]`, every IRI as `[{"@id": …}]`, and every key is a full IRI. Code that reads the output by hand gets this wrong in small ways.
- **Decision.** `src/core/internal/jsonld.ts` is the only file that knows these shapes. It exports small functions: `nodes(node, iri)`, `one(node, iri)`, `string`, `integer`, `boolean`, `id`, `types`. A missing value gives `undefined`, never an exception.
- **Rule.** No other file contains the text `@value`, `@id` or `@type`. ESLint's `no-restricted-syntax` forbids those string literals outside `jsonld.ts` and its test.
- **Reason.** The format has one wrapper rule. Keeping it in one file means a change of processor, or of the way lists are expanded, touches one place.

### 5. Value schemas: the form that `api:multiple` gives

- **The problem.** The server takes a list for a property that allows more than one value and a bare scalar for one that does not. It refuses the other form.
- **Decision.** Each property of `api:T.Properties` carries `api:multiple`. Inside the `properties` object of an input, `true` gives `{"type": "array", "items": <scalar schema>}` and `false` gives `<scalar schema>`. A `format` goes in the scalar schema.
- **No marker.** When a property carries no `api:multiple`, its schema is `{"anyOf": [<scalar schema>, {"type": "array", "items": <scalar schema>}]}`, because the package cannot tell.
- **Envelope keys keep plain schemas.** The template variables (`id` and the query variables) and the envelope keys of the expected class (`version`, `expectedVersion`) sit at the top of the input and keep `{"type": "string"}` or `{"type": "integer"}`, as in the proposal. The server knows their cardinality.
- **Values pass through unchanged.** The package does not wrap a scalar in an array, unwrap an array, or coerce a type. It sends what the model sent. The server validates, as the proposal says.
- **Reason.** The schema then shows the one form the server accepts, so a model does not spend a call to find out.
- **Test.** One property with `api:multiple: true`, one with `false` and one without the marker.

### 6. No HTTP in tool input

- **Rule.** No tool input schema exposes `method`, `url`, `path`, `template`, `header`, `headers` or `status` as a property name. This holds for the three tools and for every schema `describe_operation` builds.
- **Scope.** The check covers the keys the package writes itself: the tool inputs, the output envelope of `describe_operation`, and the top-level keys of a built input (template variables and expected class envelope keys). It does not cover the names of Ontology properties under `properties`: those are data, and an Ontology may legitimately have a property called `status`. See open question 3.
- **Variables.** An operation whose template variable or envelope key is on the list is left out of the catalogue with a warning, like a name clash. The API does not promise to avoid these names, so the package makes the check itself.
- **Tool output may contain small leaks.** The proposal's test that no output holds a URL, method or Hydra term is relaxed to: no tool *input schema* and no tool *description* holds one. Outputs are shaped as the proposal says (the `@` keys, and `type`, `status` and `instance` of a problem, are removed) but are not scanned. Data values may hold anything the user stored, including text that looks like a URL.
- **Test.** The in-memory client lists the tools and walks each `inputSchema`, and walks the `input` of `describe_operation` for every operation of the fixture, and fails on a denied key at the scoped levels. A second test builds an operation with a variable called `url` and asserts it is absent from the catalogue.

### 7. Stdio: finish pending requests before exit

- **The prototype's bug.** When stdin closes, the SDK closes its transport, even while a `call_operation` is waiting on the API. The API call still finishes, but its answer is dropped, and the process exits with code 0. The host gets no answer to a request it sent before closing. It follows that a write could take effect without the host knowing.
- **Decision.** On stdin close the server stops accepting requests and waits for every request already accepted, then closes and exits with code 0.
- **How.** The adapter keeps the id of every request it has read and not yet answered. The id goes in when the transport reads the request, and comes out when the answer is written to stdout or the host cancels the request. Shutdown waits until no id is left. Waiting for the handlers alone is not enough, for two reasons. The SDK's stdio transport closes itself when its input ends, and the SDK then drops the results of the requests in flight. The SDK also queues requests before a handler runs, so a queued request would be missed.
- **Route.** The SDK must not read `process.stdin` directly, which is its default. The adapter copies stdin into a pass-through stream and calls `serveStdio(factory, { transport })`. The transport wraps a `StdioServerTransport` that reads that stream, and it keeps the ids. On shutdown the adapter stops the copy, lets the transport read what is left in the stream, waits for the ids, and only then ends the stream. A trial of this route on the prototype with SDK 2.4.0 answered every request it had accepted.
- **Exit.** Before the bound, the process never calls `process.exit` while a request is open. It lets the event loop drain and exits with code 0. At the bound it calls `process.exit(1)`.
- **Bound.** One tool call makes at most five HTTP requests in turn: two to build the catalogue, two to build it again after a miss, and the call itself. The wait is therefore bounded by five times `SEQUELESS_MCP_TIMEOUT` plus five seconds. Each HTTP request has its own timeout, so the bound is reached only when a handler never settles. The process then exits with code 1 and a line on standard error. No new setting is needed.
- **Signals.** `SIGTERM` and `SIGINT` follow the same path. Stdin is still open then, so stopping the copy is what keeps new requests out. A request that arrives later is not run.
- **Test.** Start the built `bin` as a child process against a stub API whose answer is delayed by 300 ms. Send a `tools/call`, close stdin at once, and assert that the response arrives on stdout and that the exit code is 0. A second case delays the stub beyond the HTTP timeout and asserts a timeout error on stdout and exit code 0. A third case sends `SIGTERM` during a call and then another request, and asserts that the first is answered and the second never reaches the stub. A fourth uses a factory that resolves late and closes stdin at once, and asserts that every request is answered. A unit test of `drain.ts` gives it a request that is never answered and a short bound, and asserts that it reports the failure that leads to exit code 1.

### 8. The cursor

- **Form.** A decimal offset into the filtered, ordered operation list, as a string: `0`, `50`, `100`. It matches `^(0|[1-9][0-9]*)$`. The first page has no cursor.
- **Page.** At most 50 operations. `nextCursor` is the offset after the page, or `null` when the page reaches the end of the list.
- **Offset equal to the count** returns an empty `operations` list and `nextCursor: null`. It is the natural end of a walk.
- **Offset above the count** is an error: title "Invalid cursor", detail "The cursor is past the end of the list."
- **A string that does not match** the form is the same error with the detail "The cursor is not one this server gave."
- **Reason.** A number is the smallest cursor that works, and it needs no state. An opaque token would add encoding and no benefit.
- **Known cost.** The catalogue can be rebuilt between two pages, and then offsets can shift. The package accepts that. The cursor is an offset, not a snapshot.
- **Test.** Offsets 0, 50, count, count + 1, `-1`, `1.5`, `abc`, `05` and the empty string.

### 9. Errors keep their extensions

- **Shape.** `error` is `{title, detail?, ...extensions}`. `title` and `detail` come from the problem document. Every other member of the problem document stays, at the same level, except `type`, `status` and `instance`, which are removed. `@` keys are removed at any depth, as for results.
- **Example.** A stale write gives
  ```json
  { "ok": false, "error": { "title": "Stale object version", "detail": "Stale version for ObjectId[value=<id>]: expected 4", "expectedVersion": 4 } }
  ```
  `expectedVersion` is the version the caller sent, not the current one. To retry, the model reads the object again and takes its version. The API sends `currentVersion` only for a conflict on an ontology import. The prototype already keeps extensions, and its tests cover that. The `ObjectId[value=…]` text is a defect in the message: see [sequeless-store issue 28](https://github.com/sequeless/sequeless-store/issues/28).
- **A member named `title` or `detail`** in the extensions cannot exist, since they are the problem's own members.
- **A response that is not a problem document** (empty, or not JSON) gives a `title` that is the HTTP reason phrase, such as "Not Found", and no `detail`. The number stays out, per rule 6.
- **A network error or a timeout** gives a one-line `title` and no `detail`, as the proposal says.
- **Errors raised by the package itself** (unknown operation, missing variable, unknown key, bad cursor) use the same shape, and add one extension where it helps: `key` for a missing or unknown key, `name` for an unknown operation.
- **All errors** come back as a tool result with `isError: true`, not as a protocol error. A protocol error is for a malformed MCP request only.
- **Test.** A fixture problem document with extensions of each JSON type, including a nested object that holds an `@id`.

### 10. Results: structured and text

- **Decision.** Every tool result, success or failure, carries `structuredContent` and exactly one `content` item of type `text`. The text is `JSON.stringify` of the same object that is `structuredContent`, with no indentation. Hosts that read only text and hosts that read only structured data see the same thing.
- **No `outputSchema`.** The tools declare none. The shapes vary by operation, and a declared schema would make the SDK reject our own results. Revisit in open question 5.
- **Size limit.** The proposal cuts a body "over the limit". A cut string would make the text invalid JSON and different from `structuredContent`. So the cut is made on the data, before serialising: the longest array in `result` loses items from its end until the serialised output fits `SEQUELESS_MCP_MAX_RESULT_BYTES`, and the output gains `"truncated": true`. If `result` holds no array, or the arrays are exhausted and the output still does not fit, the call is an error: title "The result is too large", with the size as an extension. See open question 4.
- **Test.** For every tool and every outcome: `JSON.parse(content[0].text)` deep-equals `structuredContent`, and `content.length === 1`. A property test over random JSON checks the truncation never produces text longer than the limit.

### 11. Packaging: TypeScript stays

- **Decision.** The production package is TypeScript on Node.js, as the proposal and the repository setup say. The prototype's plain JavaScript is not carried over.
- **Reasons.**
  - `npx @sequeless/mcp` is the install path, and consumers get `.d.ts` files if they ever embed the core.
  - The hexagonal layout of the proposal (`api`, `spi`, `internal`, enforced by dependency-cruiser) needs types to say what a port is. In JavaScript the `spi` folder would be a comment.
  - The organization's Angular UI already uses TypeScript 6, ESLint, Prettier and Vitest.
  - The part of the code that went wrong in the prototype is the shape of expanded JSON-LD and of Hydra documents. Types, with the helpers of decision 4, make that class of error a compile error.
- **What it costs.**
  - A build step. The `bin` runs `dist/cli.js`, not source. Node's built-in type stripping does not work for files under `node_modules`, so `dist/` is always shipped.
  - A larger toolchain than the prototype's: `tsconfig` files, type-checked ESLint, `publint`, a pack check. The repository setup already budgets for it, but it is more to keep current than a bare `package.json`.
  - Friction at the JSON-LD edge. The parser returns `unknown`-shaped data. Every read goes through a helper with a narrowing step, and `exactOptionalPropertyTypes` makes the helpers stricter than a JavaScript author would write.
  - A rewrite, not a port. The prototype's code cannot be copied over without typing it. The prototype's tests can be, and are the best fixtures.
  - Slower start for a contributor who knows JavaScript but not strict TypeScript.
- **Rejected alternative.** JavaScript with JSDoc types checked by `tsc --checkJs`. It would drop the build step but keep most of the typing cost, and it would fight the declared layer rules and the SDK's types. It is not chosen.

## Kept from the proposal

Two rules of the proposal are easy to lose in a rewrite. Each needs a test.

- **Token.** `Authorization` goes only to the origin of the configured entry point. A template can point at another origin when `sequeless.api.base-iri` is set.
- **Degraded discovery.** A catalogue built from a response with `Cache-Control: no-store` is not cached. The prototype does not do this yet, so one fault can hide every operation until the catalogue expires.

## Changes to the proposal

| Place | Proposal or setup says | This page |
|---|---|---|
| Template expansion | RFC 6570 level 4, an RFC 6570 library | Three forms, hand-written, no library (3) |
| Runtime dependencies | MCP SDK, its schema library, JSON-LD processor, RFC 6570 library | `@modelcontextprotocol/server` 2.4.0 and `jsonld` 8.x only (1, 2, 3) |
| Input shape for a value | `{"type": "string"}` and the like | A list or a scalar inside `properties`, as `api:multiple` says, plain at the envelope (5) |
| MCP adapter | "The three tools on the MCP TypeScript SDK" | The low-level `Server`, raw JSON Schema, no zod (1) |
| Tests of the MCP adapter | No output holds a URL, a method or a Hydra term | Input schemas and descriptions only (6) |
| Error output | `title`, `detail` and extensions | The same, with extensions pinned as a rule and tested (9) |
| Result text | "The same JSON as text content" | Pinned: one text item, the same serialisation, cut on the data (10) |
| Shutdown | not stated | Drain, then exit (7) |
| Paging | `nextCursor`, 50 per page | The cursor is a decimal offset, with edge rules (8) |

## Layout additions

These add to the layout of the proposal and keep its dependency rules.

| File | Purpose |
|---|---|
| `src/core/internal/jsonld.ts` | The helpers of decision 4. The only reader of `@value`, `@id` and `@type`. |
| `src/core/internal/template.ts` | Parse, resolve and expand the three forms (3). |
| `src/core/internal/cursor.ts` | Parse and print the cursor (8). |
| `src/core/internal/problem.ts` | Shape a problem document into an error (9). |
| `src/adapters/mcp/drain.ts` | The transport wrapper, the open request ids and the shutdown wait (7). |
| `src/adapters/mcp/result.ts` | `structuredContent` and text, and the cut (10). |

## Delivery order

The order of the proposal holds. Two steps change.

1. Done: the production Hydra operations are merged in `sequeless-prototype` (pull request 368). This is the same prerequisite, now recorded in ADR 0004.
2. Create `sequeless-mcp` by the repository setup, with `@modelcontextprotocol/server` pinned to 2.4.0 and no `zod`.
3. `src/core`, with the helpers and the template code first, and their table tests.
4. `src/adapters/http`.
5. `src/adapters/mcp` with `discover_operations` and `describe_operation`, the drain, and the stdio test of decision 7. Release `0.1.0`.
6. `call_operation`, with the error and result rules.
7. `init`.
8. Add `sequeless-mcp` to `AGENTS.md` in this repository.

## Done when

- Every test named in decisions 1 to 10 exists and is green on `make verify`.
- The package installs and answers `tools/list` through `npx`, on the lowest and highest Node.js version that `engines` allows.
- `zod` is absent from `package.json`, and a repository search finds no import of it.
- A first run against the production prototype lists, describes and calls one read-only and one writing operation.

## Open questions

1. Settled: `jsonld` stays on the 8 line, as decision 2 says. A major bump changes the one parser the whole package depends on, so there is no schedule for it. Revisit when a security advisory names the 8 line, or when the package needs a feature that only 9 has. The move is then its own issue and pull request, and the two tests of decision 2 must pass unchanged.
2. Settled: `discover_operations` does not return the input shape when its result holds one operation. Tools stay single-purpose, and the shape of a result does not change with the count. `init` stays non-interactive and flag-driven, with `--entrypoint`, `--name`, `--file` and `--force`. It never asks which file to use, even in an interactive shell, so it behaves the same in a terminal and in a script.
3. Settled: the check of decision 6 covers the envelope the package writes: tool inputs, the output envelope of `describe_operation`, and the top-level keys of a built input. `describe_operation` does not warn about property names. Names under `properties` are data, so an Ontology may have a property called `status`.
4. Settled: a result that is too large and has no array to cut, or whose arrays are all cut to empty and still too large, is an error, with the title "The result is too large" and the size as an extension. The package does not cut strings, since a cut string is invalid JSON and differs from `structuredContent`. It does not return a count for the model to filter either. The text still equals `structuredContent`. Revisit when a real operation returns a large body with no array in it.
5. Settled: tools declare no `outputSchema`. Result shapes vary by operation, so a declared schema would either reject the package's own results or teach hosts nothing. Revisit when the result shapes are stable. Adding the schema later is additive, so nothing here blocks it.
6. Settled: the shutdown bound of decision 7 stays derived: five times `SEQUELESS_MCP_TIMEOUT` plus five seconds. No grace setting is added. Each HTTP request already has its own timeout, so the bound is reached only when a handler never settles. Revisit if a real run reaches the bound, since that means a handler failed to settle, which is a defect to fix before any setting is considered.
7. Settled: this package stops a template with an unsupported form, by skipping the operation. ADR 0004 does not forbid such forms, and the templates it describes need only the three supported ones.
8. Settled: `engines` stays at `>=22`. `@modelcontextprotocol/server` 2.4.0 states `node >=20`, which is below it.
9. Settled: a delete must carry a version. Its template becomes `/objects/T/{id}{?version}`, with `version` required, and `If-Match` still works in its place. No version gives 428, as for edit. An old version gives 409 and deletes nothing. The model then reads the object again and decides whether to delete it. It does not retry by itself with the new version. This package needs no change, because it already supports the template form. The API does not do this yet: see [sequeless-prototype issue 375](https://github.com/sequeless/sequeless-prototype/issues/375). Until then a delete runs without a version check.
10. Settled: the SDK pin stays at 2.4.0, the version that the prototype and the trial of decision 7 used. At setup, read the changelogs up to the latest version (2.6.0 on 2026-12-29). Move the pin only for a security fix or a protocol feature that a host needs.
11. Settled: the API does not return the current version on a stale object write. The model reads the object again, so it sees what changed. The field can be added later without a change here, because this package keeps extensions.
